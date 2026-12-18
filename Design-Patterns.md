# Design Patterns

Each pattern here is used because it closed a specific problem. Where a pattern is not used, that is deliberate too.

## Composition Root: `ApplicationFactory`

One class builds everything: the configuration, the HTTP client, the resolvers and the 28 tools, and hands a finished `McpBitbucketServer` back. Every other class receives its collaborators through its constructor and never constructs one itself.

What it bought: every class can be tested with fakes, without environment variables or a network. `ApplicationFactory` itself takes the configuration loader, the logger, the version loader and the `fetch` function as constructor arguments, so tests can build the fully wired tool set without a network or the environment.

## Interface Segregation: `BitbucketReader`

Tools see Bitbucket only through `BitbucketReader`, which has four methods: `getJson`, `getPages`, `getText` and `searchCode`. There is no `request(method, url, body)`.

That absence is the point. A generic method would be one argument away from a write, and every reviewer would have to check every call site. With this interface, a tool that wanted to write would have to add a method here first, which is a change no one can miss in review. `searchCode` is the one POST, and it takes typed fields rather than a body, for the same reason. See [Read Only Enforcement](Read-Only-Enforcement).

## Template Method: `BaseTool` and `RepoTool`

`BaseTool` fixes `register` and `invoke`; subclasses supply `execute`. `invoke` catches everything and turns it into a tool error with an `Error: ` prefix, so a 404, a timeout or a bug cannot take the client's session down.

`RepoTool` refines it: its `execute` resolves the `repo` argument and checks the allowlist, then calls the subclass's `read(repo, args)`. Twenty-six of the 28 tools are about one repository; without `RepoTool`, each would repeat the guard, and the one that forgot would be the hole.

## Value Objects: `ApiPath`, `RepoRef`

Both validate on construction and never change. `RepoRef` lowercases and checks the workspace and slug against a strict character set; `ApiPath` encodes each segment on its own and refuses `.` and `..`. A value that exists is a valid one, so code that holds a `RepoRef` or an `ApiPath` never re-checks it.

`ApiPath` returns a new path from every method (`segment`, `filePath`, `query`, `trailingSlash`), so a shared base path cannot be changed by one caller under another.

## Strategy: `Credentials`

`ApiTokenCredentials`, `AccessTokenCredentials` and `AnonymousCredentials` share one interface: `authorizationHeader()` and `describe()`. The client asks for a header and knows nothing about the kind. `describe()` is the only form that is ever logged, and it never contains the secret.

## Mappers

Each Bitbucket entity has a mapper with static functions (`PullRequestMapper.summary`, `CommentMapper.render`, `DeploymentMapper.deployment`, ...). They read only the fields the tool shows and default every missing one to `null`.

What it bought: Bitbucket adds and drops fields over time. A mapper degrades one value to `null` instead of failing the whole call, and the output shape stays stable for the assistant. It also keeps raw API noise (links, avatars, nested type markers) out of the conversation.

## Fail Closed: `RepoAllowlist`

An allowlist that is set but has no valid entry allows **nothing**, never everything. Everywhere a check could go either way on bad input, the safe direction is refusal: an unknown repository name in a search result is hidden, a redirect to another host is refused, an unparsable base URL falls back to the real API.

## Not used, on purpose

- **No singletons or module-level state.** Two servers in one process (as the integration tests start) cannot interfere.
- **No caching.** Every call reads Bitbucket afresh. A stale answer about a pull request or a build is worse than a slower one, and there is no invalidation to get wrong.
- **No HTTP library.** Node's `fetch` is enough, and one fewer dependency is one fewer thing that could follow a redirect behind the client's back.
- **No framework.** The SDK's `McpServer` plus zod schemas is the whole server.
