# Domain and Configuration

`src/domain/` holds the values the rest of the server reasons about. It does no I/O and imports nothing of ours except `errors/`, so every class in it is tested directly.

## `RepoRef`

One repository, as `workspace/slug`.

- **Lowercased.** Bitbucket treats both parts case-insensitively and reports them in lowercase, so comparing normalised values is what makes an allowlist entry match whatever spelling the assistant used.
- **Validated.** Each part must match `^[a-z0-9][a-z0-9._-]*$`, and the slug may not contain `..`. That character set is also what keeps either part from carrying a `/` or a dot segment into a path.
- **Parsed from many forms** by `RepoRef.parse`: `workspace/slug`, any https URL inside the repository (`https://bitbucket.org/team/app/pull-requests/12`), and ssh clone URLs on `bitbucket.org` or `ssh.bitbucket.org` (Bitbucket's SSH host since CHANGE-3530). A trailing `.git` is dropped. A bare slug returns `null`: only the resolver knows which workspace it belongs in.

## `RepoAllowlist`

A list of patterns, each `{ workspace, slug }` where `slug: null` means the whole workspace.

| Method | Answers |
| --- | --- |
| `isRestricted` | Was an allowlist configured at all? |
| `allows(repo)` | Is this repository allowed? Always true when unrestricted |
| `allowsWorkspace(ws)` | Is anything in this workspace allowed? |
| `explicitRepos()` | The single-repository entries, in configuration order |
| `wildcardWorkspaces()` | Workspaces allowed in full through `workspace/*` |
| `workspaces()` | Every workspace named by any entry |
| `describe()` | A readable summary, logged at startup and quoted in refusals |

`restricted` is a separate constructor argument from the patterns. That is how "set, but every entry was invalid" (restricted, no patterns: allows nothing) stays different from "not set" (unrestricted: allows everything). A single boolean derived from the pattern count would turn a typo into full access.

## `RepoResolver`

Turns the `repo` argument a tool received into an allowed `RepoRef`, or throws a message saying what to pass instead.

```mermaid
flowchart TD
    A["repo argument"] --> E{"empty?"}
    E -->|"yes"| O{"allowlist names exactly<br/>one repository?"}
    O -->|"yes"| R1["that repository"]
    O -->|"no"| X1["Specify 'repo'"]
    E -->|"no"| P{"workspace/slug<br/>or a URL?"}
    P -->|"yes"| C{"allowed?"}
    P -->|"bare slug"| W{"allowlist has<br/>one workspace?"}
    W -->|"yes"| C
    W -->|"no"| X2["has no workspace:<br/>use workspace/slug"]
    C -->|"yes"| R2["RepoRef"]
    C -->|"no"| X3["not in the allowlist"]
```

Shortcuts exist only where they cannot be ambiguous. Anything else must say `workspace/slug`, so a guess never lands on the wrong repository.

## `Credentials`

Three implementations of one interface (see [Design Patterns](Design-Patterns)):

| Class | `authorizationHeader()` | `describe()` |
| --- | --- | --- |
| `ApiTokenCredentials` | `Basic base64(email:token)`, computed once | `API token for <email>` |
| `AccessTokenCredentials` | `Bearer <token>` | `access token (Bearer)` |
| `AnonymousCredentials` | `null`: no header at all | `anonymous (public repositories only)` |

The token is held only inside the header string. Nothing returns it in any other form.

## `Limits`

Five numbers: `maxDiffBytes`, `maxFileBytes`, `maxLogBytes`, `maxPages`, `timeoutMs`, with `DEFAULT_LIMITS` of 100000, 200000, 100000, 10 and 30000. They bound every tool result so one call cannot flood the conversation or hang.

## `EnvironmentConfigLoader`

Reads `process.env` (or an object literal, in tests) into an `AppConfig`:

```ts
interface AppConfig {
  readonly credentials: Credentials;
  readonly allowlist: RepoAllowlist;
  readonly limits: Limits;
  readonly apiBaseUrl: URL;
  readonly warnings: string[];
}
```

**Nothing here is fatal.** Every problem becomes a string in `warnings` and a fallback, and `ApplicationFactory` prints the warnings at startup. The fallback is chosen per setting, in the safe direction:

| Setting | Problem | Falls back to |
| --- | --- | --- |
| Credentials | API token without email | The access token if set, else anonymous |
| Credentials | Both kinds set | The API token |
| `BITBUCKET_REPOS` | One bad entry | Skipping that entry |
| `BITBUCKET_REPOS` | Every entry bad | Allowing **nothing** |
| A limit | Not a positive whole number | Its default |
| `BITBUCKET_API_BASE_URL` | Not a URL, not https (except on loopback), or carrying credentials, a query or a fragment | The real API |

A broken limit falling back to its default is harmless; a broken allowlist falling back to "everything" would not be, which is why the two are treated differently.

`BITBUCKET_REPO_URLS`, the name the predecessor server used, is read when `BITBUCKET_REPOS` is not set, so an existing configuration works unchanged.

## `PackageVersionLoader`

Reads the version reported in the MCP handshake from `package.json`, resolved relative to the module rather than the working directory. A literal in the server class would be a second place to bump at release time, and the one that silently wins when it is forgotten. If `package.json` cannot be read, the version is `0.0.0`: obviously wrong, but not fatal.
