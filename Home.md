# mcp-bitbucket-read-only

A read-only MCP server that lets your AI assistant read Bitbucket Cloud: pull requests, code, commits, pipelines and deployments, and search code, without being able to change anything.

## User guide

Start here if you want to use the server.

| Page | Covers |
| --- | --- |
| [Getting Started](Getting-Started) | From nothing to your first question, in about five minutes |
| [Tokens and Access](Tokens-and-Access) | Creating a read-only token, which scopes each tool needs, access tokens |
| [Using the Tools](Using-the-Tools) | All 28 tools: what each does, its arguments, and what to ask for |
| [Configuration](Configuration) | Every setting, the repository allowlist, limits, coming from the older server |
| [Docker](Docker) | Running the server in Docker |
| [Troubleshooting](Troubleshooting) | Common problems and their fixes |

## Developer guide

For people changing the code. Every page explains not just what a class does but why it is shaped that way. Many of the decisions exist to close a specific failure: a branch name with a slash, a redirect to another host, a Bitbucket API that was removed.

| Page | Covers |
| --- | --- |
| [Architecture](Architecture) | Layers, how one tool call flows through them |
| [Design Patterns](Design-Patterns) | Which patterns are used, where, and what each one bought |
| [Domain and Configuration](Domain-and-Configuration) | Repository references, the allowlist, credentials, limits, the config loader |
| [HTTP Client](HTTP-Client) | The one class that talks to Bitbucket, and the helpers around it |
| [Read Only Enforcement](Read-Only-Enforcement) | Both layers, and why each is shaped as it is |
| [Tools internals](Tools) | The tool class hierarchy, annotations, descriptions, adding a tool |
| [Server Lifecycle](Server-Lifecycle) | Composition root, startup, why nothing is fatal |
| [Testing](Testing) | Suite layout, the fake Bitbucket, running everything without a network |
| [Release Process](Release-Process) | CI, Docker Hub, npm and MCP Registry publishing, the wiki |

## The one-paragraph summary

The server speaks MCP over stdio. `ApplicationFactory` is the composition root: it reads configuration, builds every collaborator and hands a finished `McpBitbucketServer` back. Each tool is its own class deriving from `BaseTool`; tools about one repository derive from `RepoTool`, which resolves the `repo` argument and checks it against the allowlist before the tool runs. Tools reach Bitbucket only through `BitbucketReader`, an interface with reading methods only, implemented by `HttpBitbucketClient`. Paths are built from encoded parts by `ApiPath`, credentials are sent only to the API origin, and Bitbucket's answers are turned into tool output by small mappers that default a missing field to null.

## Layers

```mermaid
flowchart TD
    I["index.ts"] --> AF["ApplicationFactory"] --> S["McpBitbucketServer"]
    AF -.->|"builds and injects everything below"| T["tools/"]
    T --> BB["bitbucket/<br/>client, paths, mappers"]
    T --> FO["formatting/"]
    T --> DO["domain/<br/>repos, allowlist, credentials"]
    BB --> DO
    FO --> DO
```

Dependencies point inward. `domain/` imports nothing of ours except errors; `tools/` never constructs a collaborator; only `ApplicationFactory` names the concrete HTTP client.

## Guiding principles

**Everything is injected, nothing is a singleton.** No class reads `process.env` or constructs its own dependencies, so every one can be unit tested with a fake.

**Failures are tool errors, never crashes.** A 404, a refused repository, a timeout, a bad argument: all return `isError: true` with a message naming the fix. `BaseTool` enforces this so no handler can forget it.

**Never stop at startup.** A misconfigured environment produces a running server that explains the problem in its warnings and tool results, because an MCP client cannot show why a process died during the handshake.

**Reading only, by construction.** The client has no method that could write. A tool that wanted to would have to change an interface first, in a reviewed pull request.

**Assume the first layer will eventually be wrong.** The token's read scopes are a second layer that does not depend on this code at all.
