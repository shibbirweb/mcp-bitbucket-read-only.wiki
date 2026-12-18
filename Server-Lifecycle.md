# Server Lifecycle

## Startup

`index.ts` constructs `ApplicationFactory` and starts what it returns. Nothing else, and in particular no configuration check and no exit path.

`ApplicationFactory.create()`:

1. Loads configuration with `EnvironmentConfigLoader`, and the version with `PackageVersionLoader`.
2. Prints every configuration warning to stderr, then one line saying which credentials and which allowlist are in use (`auth: API token for you@example.com | repos: myteam/*`). Never the token.
3. Builds the HTTP client, the repository and ref resolvers, the diff reader, the diff spec and the pipeline locator.
4. Builds the 28 tools around them.
5. Returns an `McpBitbucketServer` with the tools, a logger and the version.

No request is sent to Bitbucket at startup. The first tool call is the first request, which means a server with a wrong token or no network still starts, lists its tools, and explains the failure when asked.

```mermaid
sequenceDiagram
    participant I as index.ts
    participant AF as ApplicationFactory
    participant S as McpBitbucketServer
    participant C as MCP client

    I->>AF: create()
    Note over AF: configuration and warnings, version,<br/>client, resolvers, 28 tools
    AF-->>I: McpBitbucketServer (no request sent)
    I->>S: start()
    S->>S: register every tool
    S->>C: connect stdio transport
    C->>S: initialize, tools/list
    S-->>C: 28 tools, all read-only
    Note over S: "running (read-only), 28 tools" on stderr
```

`McpBitbucketServer.start()` registers every tool **before** connecting the transport, so a `tools/list` arriving straight after the handshake can be answered.

## Why nothing is fatal

An MCP client starts the server as a child process and talks to it over stdin and stdout. If the process exits during the handshake, most clients show only "failed to start", with no reason. If it starts, the client shows tool errors, and the server log holds the warnings.

So every configuration problem becomes a warning and a safe fallback (see [Domain and Configuration](Domain-and-Configuration)), and every runtime problem becomes a tool error (see `BaseTool.invoke`). A user can find and fix the problem in the same conversation.

## stdout is sacred

On stdio, stdout carries JSON-RPC and nothing else: one stray byte corrupts the stream and the client drops the connection. Every diagnostic goes to stderr through the injected logger, prefixed `[mcp-bitbucket-ro]`. Nothing in the code calls `console.log`.

## Shutdown

`SIGINT` and `SIGTERM` exit with code 0. There is nothing to flush or close: the server holds no connections, files or caches between calls, so stopping it at any moment loses nothing.

## Name and version

The handshake reports the name `bitbucket-read-only` and the version from `package.json`. The integration test `startup.test.js` checks both, and that the server starts with no configuration at all.
