# Architecture

TypeScript, ESM, Node 22, no framework. Two runtime dependencies: the MCP SDK and zod. HTTP uses Node's built-in `fetch`. Every class takes its collaborators through its constructor, and one composition root wires them, so each piece is testable with fakes.

```mermaid
flowchart TD
    IDX["index.ts"] --> AF["ApplicationFactory<br/>composition root"]
    AF --> CFG["EnvironmentConfigLoader<br/>credentials, allowlist, limits"]
    AF --> SRV["McpBitbucketServer<br/>stdio lifetime"]
    AF --> TOOLS["28 tools"]
    TOOLS --> RT["RepoTool<br/>resolve + allowlist check"]
    RT --> RES["RepoResolver + RepoAllowlist"]
    TOOLS --> HELP["RefResolver, DiffReader,<br/>DiffSpec, PipelineLocator"]
    TOOLS --> CL["BitbucketReader<br/>(HttpBitbucketClient)"]
    HELP --> CL
    CL --> GUARD["OriginGuard"]
    CL --> BODY["BodyReader"]
    CL --> API[("api.bitbucket.org")]
```

## Layers

| Folder | Holds | May import |
| --- | --- | --- |
| `src/domain/` | `RepoRef`, `RepoAllowlist`, `RepoResolver`, `Credentials`, `Limits`. No I/O | `errors/` |
| `src/config/` | Reading the environment into an `AppConfig`, and the package version | `domain/` |
| `src/bitbucket/` | `HttpBitbucketClient`, `ApiPath`, `OriginGuard`, `BodyReader`, `RefResolver`, `DiffReader`, and `mappers/` that turn API objects into tool output | `domain/`, `formatting/`, `errors/` |
| `src/formatting/` | Tool result envelopes, diff filtering, line windows, byte limits, truncation notes | `bitbucket/` types, `errors/` |
| `src/tools/` | One class per tool, grouped by area (`repos/`, `pullrequests/`, `code/`, `pipelines/`, `deployments/`, `search/`), plus `BaseTool`, `RepoTool`, `Arguments`, `ListResult` | everything above, through interfaces |
| `src/server/` | `McpBitbucketServer`: the MCP server's lifetime | `tools/` types only |
| `src/errors/` | Errors whose messages name the fix | nothing |

`ApplicationFactory` is the only file that names a concrete client. Tools depend on the `BitbucketReader` interface, which is what lets unit tests hand them a fake and the integration tests a fake server.

## One tool call, end to end

`read_file` on a branch with a slash in its name shows most of the moving parts:

```mermaid
sequenceDiagram
    participant C as MCP client
    participant T as ReadFileTool
    participant R as RepoResolver
    participant F as RefResolver
    participant H as HttpBitbucketClient
    participant B as Bitbucket API

    C->>T: read_file {repo: "backend", path: "src/a.ts", ref: "feature/login"}
    T->>R: resolve("backend")
    R-->>T: myteam/backend (allowed)
    T->>F: resolve(repo, "feature/login")
    F->>H: getJson(/refs/branches?q=name = "feature/login")
    H->>B: GET, with credentials
    B-->>H: head commit 3f2a...
    F-->>T: hash 3f2a...
    T->>H: getJson(/src/3f2a.../src/a.ts?format=meta)
    T->>H: getText(/src/3f2a.../src/a.ts, max BITBUCKET_MAX_FILE_BYTES)
    H->>B: GET
    B-->>H: file body (read up to the limit, rest cancelled)
    T-->>C: "src/a.ts @ feature/login (3f2a...), lines 1-120 of 120" + numbered text
```

1. `BaseTool.invoke` wraps the call, so anything thrown below becomes an `isError` result, never a crash.
2. `RepoTool.execute` resolves `repo` and checks the allowlist **before** the tool's own code runs. A refused repository never reaches step 3.
3. The ref is turned into a commit hash through a query string, where the slash in `feature/login` means nothing. The hash is then safe to put in a path.
4. Every path is an `ApiPath`, built from individually encoded segments.
5. `HttpBitbucketClient` sends a GET with credentials, follows redirects by hand only while they stay on the API origin, and reads the body under the byte limit.
6. A mapper or formatter turns Bitbucket's JSON or text into the tool's output, and `ToolResponse` builds the MCP envelope.

## The state the server keeps

None. There is no cache, no session, no connection pool: every tool call is independent, and the only long-lived objects are the configuration and the collaborators the composition root built at startup. That keeps the server trivially safe to run in several clients at once.

## Where to read next

- [Design Patterns](Design-Patterns): why the classes are shaped this way.
- [HTTP Client](HTTP-Client): the client and its helpers in detail.
- [Read Only Enforcement](Read-Only-Enforcement): the guarantees, and what enforces each.
- [Tools internals](Tools): adding a tool.
