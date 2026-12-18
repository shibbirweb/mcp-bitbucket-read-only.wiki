# HTTP Client

`src/bitbucket/` is the only place that talks to Bitbucket. Read [Read Only Enforcement](Read-Only-Enforcement) before changing anything here: most of these classes exist to keep a guarantee.

## `BitbucketReader` and `HttpBitbucketClient`

```ts
interface BitbucketReader {
  getJson<T>(path: ApiPath): Promise<T>;
  getPages<T>(path: ApiPath, limit: number): Promise<Page<T>>;
  getText(path: ApiPath, options: TextOptions): Promise<TextBody>;
  searchCode<T>(workspace: string, request: CodeSearchRequest): Promise<T>;
}
```

`HttpBitbucketClient` is the one implementation. Its constructor takes the API base URL, the credentials, the limits, a User-Agent and a `fetch` function, so unit tests script responses without a network.

| Method | Sends | Notes |
| --- | --- | --- |
| `getJson` | GET, `Accept: application/json` | One response, parsed |
| `getPages` | GET, then GET each `next` link | Stops at `limit` values or `BITBUCKET_MAX_PAGES` pages; `hasMore` says whether more existed |
| `getText` | GET, `Accept: text/plain` | Read through `BodyReader` under a byte limit, keeping the head or the tail. `allowUnauthenticatedRedirect` permits the pipeline log hop |
| `searchCode` | POST `/workspaces/{ws}/codesearch`, JSON body | Path fixed here, body built here from typed fields, no redirect followed |

Every request carries `redirect: "manual"`, a User-Agent of `mcp-bitbucket-read-only/<version>`, and an `AbortSignal.timeout` of `BITBUCKET_TIMEOUT_MS`.

### Redirects are followed by hand

`fetch` would follow a redirect itself and keep the Authorization header, wherever it pointed. The client sets `redirect: "manual"` and follows each hop itself, asking `OriginGuard` first:

```mermaid
flowchart TD
    U["next URL"] --> G{"OriginGuard:<br/>under the API root?"}
    G -->|"yes"| S["send with credentials"]
    G -->|"no"| L{"pipeline log call,<br/>after the first hop,<br/>and https?"}
    L -->|"yes"| N["send WITHOUT credentials"]
    L -->|"no"| X["ForeignHostError<br/>(names the host only)"]
    S --> R{"3xx with Location?"}
    N --> R
    R -->|"yes, GET"| U
    R -->|"yes, search POST"| Y["refused: a POST is never replayed"]
    R -->|"no"| D["done"]
```

At most five hops. A pagination `next` link goes through the same check, so a response cannot collect the token by pointing its `next` elsewhere.

### Errors

A non-2xx answer becomes a `BitbucketApiError` built from the status and Bitbucket's own `error.message` and `error.detail`, never the request headers. HTML error pages are reduced to text and cut at 500 characters. 401, 403, 404 and 429 get messages that say what to check. A network failure or timeout names the host, never the URL, because a signed log URL carries its credential in the query string.

## `ApiPath`

An immutable path built from typed parts.

```ts
ApiPath.repo(repo, "pullrequests", String(prId), "comments").query({ pagelen: 100 })
ApiPath.repo(repo, "src", hash).filePath("src/a b.ts").query({ format: "meta" })
```

- Each segment is percent-encoded on its own, so a value cannot add a segment, a query or a fragment.
- `.` and `..` are refused: they survive encoding unchanged, and the URL parser would resolve them.
- `filePath` splits on `/` and adds each part as its own segment, so a file path keeps its slashes without any part being able to escape.
- `query` drops `undefined`, `null` and empty values, so callers pass optionals as they are, and repeats the key for an array (`state=OPEN&state=MERGED`).
- `trailingSlash` exists because some Bitbucket endpoints (pipelines, directory listings, environments) answer differently without one.

## `OriginGuard`

Trusts a URL only when its origin equals the API base's origin **and** its path starts with the base path plus `/`. `https://api.bitbucket.org/2.0x/...` and `https://api.bitbucket.org.evil.example/...` both fail.

## `BodyReader`

Reads a response body without ever holding much more than it will return.

- **`head`** stops at the limit and cancels the rest of the download, which matters for a multi-megabyte diff.
- **`tail`** has to read to the end, since the end is what it keeps, but drops chunks from the front as it goes, so memory stays near the limit even for a very long pipeline log.

Both decode UTF-8 so a multi-byte character cut at the boundary is dropped rather than turned into garbage. The result says whether anything was cut and, when the body was read to the end, its total size, which `TruncationNote` puts in the output.

## `RefResolver`

Turns a branch, tag or commit into a full commit hash, trying in that order. With no ref, it uses the repository's main branch.

Why: `/src/{commit}/{path}` takes the ref inside the path, where a branch named `feature/login` is indistinguishable from branch `feature` plus a file path. The lookup goes through a BBQL query string (`q=name = "feature/login"`), where a slash means nothing, and the hash that comes back is safe in any path. `RefResolver.quote` escapes quotes and backslashes, which Git allows in ref names.

## `DiffReader`

Reads a unified diff, whole or narrowed to some files.

- **Whole:** read up to `BITBUCKET_MAX_DIFF_BYTES`, keeping the head, with a note pointing at `paths` if it was cut.
- **Narrowed:** read up to a 20 MB ceiling (enough for any reviewable change, small enough that a generated diff cannot exhaust memory), select the files with `DiffFilter` (a path ending in `/` selects a directory), then apply the diff limit to what was selected.

## `DiffSpec` and `PipelineLocator`

`DiffSpec` (in `tools/code/`) turns `source` and an optional `destination` into Bitbucket's `source..destination` spec, resolving both through `RefResolver` first. Without a destination, it diffs a commit against its parent.

`PipelineLocator` finds a pipeline by uuid or by the build number people see in the UI. A number is tried directly first, and if Bitbucket does not accept it there, looked up among the 500 most recent pipelines.

## Mappers

`src/bitbucket/mappers/` has one class per entity: `PullRequestMapper`, `CommentMapper`, `ActivityMapper`, `CommitMapper`, `DiffstatMapper`, `PipelineMapper`, `RepositoryMapper`, `RefMapper`, `TaskMapper`, `StatusMapper`, `DeploymentMapper`, `MergeabilityMapper` and `SearchMapper`. Each reads only the fields its tool shows and defaults a missing one to `null`, so a field Bitbucket drops degrades one value instead of failing a call. `RawFields` holds the helpers they share: a user's display name, the web link, a 12-character short hash, a commit's first line.
