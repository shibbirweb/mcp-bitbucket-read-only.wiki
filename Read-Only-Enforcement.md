# Read Only Enforcement

Two independent layers. A bug in one must not become a write.

```mermaid
flowchart LR
    T["A tool call"] --> L1{"Layer one: this server<br/>a reading method,<br/>to the API origin?"}
    L1 -->|"no"| N["Never built<br/>(no method exists for it)"]
    L1 -->|"yes"| L2{"Layer two: Bitbucket<br/>does the token's scope<br/>allow it?"}
    L2 -->|"a read"| A["Answered"]
    L2 -->|"a write"| R["Refused by Bitbucket"]
```

Layer one is this code, reviewed and tested. Layer two is Bitbucket itself, and does not depend on this code at all: even if layer one had a bug that sent a write, a read-scoped token could not perform it.

## Layer one: the server can only read

`BitbucketReader` is the only way a tool reaches Bitbucket, and it has four methods: `getJson`, `getPages`, `getText` and `searchCode`. None takes an HTTP method, a free-form body or a free-form URL. A tool that wanted to write would have to change that interface first, which is the point.

The first three send GET. `searchCode` sends the one POST, because Bitbucket offers code search only as `POST /workspaces/{workspace}/codesearch` with a JSON query (the old GET search was removed on 15 November 2026, CHANGE-3539). It stays a read, and stays narrow:

- The client fixes the path; the tool passes only the workspace, encoded as one segment like any other.
- The tool passes typed fields (search term, filters, result count) and the client builds the JSON body from them. Nothing else can be put in it.
- It follows no redirect, so the POST is never replayed to another URL, even on the API origin.

### Paths cannot be steered

`ApiPath` builds every URL from typed parts. Each segment is percent-encoded on its own, so a branch name, file path or uuid supplied by the assistant cannot add a segment, a query or a fragment. `.` and `..` are refused outright: they survive encoding unchanged and the URL parser would resolve them, which is the one way an encoded value could still walk to another endpoint.

Refs (branches, tags, commits) are resolved to a commit hash through a BBQL query string before they appear in any path. That removes the ambiguity of a branch named `feature/login` inside `/src/{ref}/{path}`, and keeps assistant-supplied text out of path positions where Bitbucket parses slashes.

### Credentials stay on the API origin

`OriginGuard` trusts only URLs under the configured API root (`https://api.bitbucket.org/2.0/`). Redirects are followed by hand (`redirect: "manual"`), so each hop is checked before it is sent:

| Hop | Trusted origin | Other https origin | Other http origin |
| --- | --- | --- | --- |
| First request | sent with credentials | refused | refused |
| Redirect, normal call | sent with credentials | refused | refused |
| Redirect, pipeline log | sent with credentials | sent **without** credentials | refused |
| Pagination `next` link | sent with credentials | refused | refused |

The pipeline log exception exists because Bitbucket serves logs through a redirect to a signed storage URL whose query string is its own authorisation.

`BITBUCKET_API_BASE_URL` (for tests) must be https, or plain http on loopback only, and may not carry credentials, a query or a fragment.

## Layer two: the token can only read

The README and [Tokens and Access](Tokens-and-Access) tell users to create an API token with `read:` scopes only, and list which scope each tool needs. No tool needs a `write:`, `admin:` or `delete:` scope. With a read-scoped token Bitbucket refuses any write, whatever the server sends.

This is also why the server has no branch restrictions tool: Bitbucket only returns branch restrictions to a token with an admin scope, and asking users for one would weaken this layer for everything else.

## The allowlist

`BITBUCKET_REPOS` narrows which repositories the server touches. It is checked in `RepoTool` before a request is built, so a refused repository is never contacted. Code search results from repositories outside it are dropped. It fails closed: a configured but entirely invalid allowlist allows nothing.

## What the server never does

- Write to disk. The server keeps no files, caches or logs of its own.
- Send anything anywhere but the Bitbucket API (and, without credentials, the signed log URL Bitbucket redirects to).
- Read deployment environment variables, even though a read scope would allow it: some hold credentials.
- Print the token: not at startup, not in errors, not in tool output. `Credentials.describe()` is the only form ever logged.

`PRIVACY.md` states publicly what is sent where and what is kept, so keep it in step with this list: a change to either is a policy change.

## Output

- Errors carry the status and Bitbucket's own message, never request headers. Transport errors name the host, never a full URL.
- Diffs, files and logs are read under byte limits, and the output says what was cut and which variable raises the limit.
- stdout carries JSON-RPC only; every diagnostic goes to stderr.
