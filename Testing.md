# Testing

Tests use `node:test` and `node:assert`, with no framework, and run against the compiled `dist/`. No test talks to the real Bitbucket, so the suite needs no credentials and no network, and CI needs no secrets.

```bash
npm test                 # build, then everything
npm run test:unit        # unit tests only
npm run test:integration # integration tests only
npm run typecheck        # tsc --noEmit
```

Node 22 is required. On a machine whose default Node is older, switch first (`nvm use 22`); the `.nvmrc` says `22`.

## Layout

```text
test/
  helpers/
    fakeFetch.js        a scripted fetch that records every call
    FakeBitbucket.js    a local HTTP server standing in for the Bitbucket API
    client.js           starts the real server over stdio and speaks MCP to it
  unit/
    bitbucket/          ApiPath, BodyReader, HttpBitbucketClient, OriginGuard, RefResolver
    config/             EnvironmentConfigLoader, PackageVersionLoader
    domain/             RepoRef, RepoAllowlist, RepoResolver
    formatting/         DiffFilter, LineWindow, TextLimiter
    mappers/            every mapper with non-trivial logic
    tools/              ToolCatalog: names, annotations, descriptions of all 28 tools
  integration/
    server.test.js      the real server, over stdio, against FakeBitbucket
    startup.test.js     starting with no configuration, and the reported version
```

## Unit tests

`test/unit/` mirrors `src/`. Pure classes are tested directly.

`HttpBitbucketClient` is tested with `fakeFetch`, which maps full URLs to scripted responses and records each call's method, headers, redirect mode and body. So tests assert **what was sent**, not only what came back: that every request is a GET except the code search POST, that a same-origin redirect keeps the credentials, that a foreign redirect is refused unless the call opted in, that an opted-in hop carries no credentials, that a search POST never follows a redirect, and that errors never contain the token.

## Integration tests

`client.js` starts `node dist/index.js` as a child process and speaks MCP to it over stdio, exactly as a client would. The server is pointed at `FakeBitbucket` with `BITBUCKET_API_BASE_URL`.

`FakeBitbucket` is keyed by the **raw request target**, path and query exactly as sent. That is what lets a test prove how a branch with a slash or a file path with a space was encoded: if the server encoded it differently, the route would not match and the test would fail with a 404. Every request is recorded with its method, Authorization header, content type and body.

What the integration suite proves, among other things:

- The server lists 28 tools, every one read-only.
- A repository outside the allowlist is refused **without being contacted**: `FakeBitbucket` records no request to it.
- Every request was a GET with credentials, except the code search POST, and the token never appears in stderr.
- A redirect from a pull request diff to the repository diff is followed, and narrowing to some files works.
- Code search sends a POST narrowed to the allowlist and drops matches outside it.
- `list_deployments` filters by environment itself, since Bitbucket ignores the query.
- `list_repos` without an allowlist walks the credentials' workspaces and never calls the removed cross-workspace list.
- A Bitbucket error comes back as a tool error, and the server keeps working afterwards.
- The server starts with no configuration at all and explains the problem.

## In Docker

The `Dockerfile` has a `test` stage built from the same dependency tree as the release image:

```bash
docker build --target test -t mcp-bitbucket-read-only:test .
docker run --rm mcp-bitbucket-read-only:test
```

The integration tests start `FakeBitbucket` on loopback inside the container, so it needs no network.

## In CI

`ci.yml` runs, on every pull request and push to `master`: typecheck, build and the whole suite; the test stage inside the image; a multi-arch image build with an MCP handshake smoke test; and an npm check that packs the tarball, asserts it ships `dist/` and nothing else, installs it into a clean project and runs the handshake through the installed bin. See [Release Process](Release-Process).

## Checking against the real Bitbucket

The suite never does, on purpose. Before a release that changes how a tool calls Bitbucket, run the built server once against a real workspace with a read-only token, and call the changed tools. Bitbucket changes its API over time (issues, the old code search and the cross-workspace repository list were all removed in 2026); a fake only knows what it was told.
