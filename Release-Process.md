# Release Process

Seven workflows in `.github/workflows/`. A release is cut from the Actions tab with `release.yml`; the others publish, verify and sync.

| Workflow | Trigger | Does |
| --- | --- | --- |
| `release.yml` | Run workflow on `master` | Bumps the version, prepares `CHANGELOG.md`, runs the suite, commits `chore: release X.Y.Z`, creates tag `vX.Y.Z` and the GitHub release, then starts the three publish workflows and the Docker Hub description sync |
| `ci.yml` | PR to `master`, push to `master` | Typecheck, build, the full suite (unit tests and integration tests against a local fake of the Bitbucket API), multi-arch image build, handshake smoke test, npm tarball install test. Also callable by other workflows |
| `docker-publish.yml` | Started by `release.yml`, a GitHub release published by hand, manual | Runs `ci.yml` against the tag, then builds once and pushes to Docker Hub and the GitHub Container Registry |
| `npm-publish.yml` | Started by `release.yml`, a GitHub release published by hand, manual | Runs `ci.yml` against the tag, then publishes the package to npm |
| `mcp-registry-publish.yml` | Started by `release.yml`, a GitHub release published by hand, manual | Waits for both artifacts, then publishes `server.json` to the MCP Registry |
| `wiki.yml` | Push to `master` touching `docs/wiki/**`, manual | Mirrors `docs/wiki/` into the GitHub wiki |
| `dockerhub-description.yml` | Push to `master` touching `README.dockerhub.md`, started by `release.yml`, manual | Syncs `README.dockerhub.md` and the short description to the Docker Hub page |

The three publish workflows run independently off the same tag, so a failure on one does not block the others, and any of them can be re-run on its own from `workflow_dispatch`.

`mcp-registry-publish.yml` is the exception to that independence, and only in timing: the registry hosts no artifacts and verifies ownership against the published npm package and image, so it waits for both to appear before publishing rather than racing them.

```mermaid
flowchart LR
    PR["pull request<br/>to master"] --> CI1["ci.yml<br/>unit + integration tests<br/>amd64 + arm64 build"]
    CI1 --> MERGE["merge to master"]
    MERGE --> WIKI{"docs/wiki changed?"}
    WIKI -->|"yes"| PUB["wiki.yml<br/>mirror to GitHub wiki"]
    MERGE --> RUN["Actions tab:<br/>Release, Run workflow"]
    RUN --> REL["release.yml<br/>bump, CHANGELOG, tests,<br/>chore: release X.Y.Z,<br/>tag vX.Y.Z + GitHub release"]
    REL -->|"start on the tag"| VER["docker-publish.yml<br/>ci.yml + tag matches package.json"]
    REL -->|"start on the tag"| VERN["npm-publish.yml<br/>ci.yml + tag matches package.json"]
    VER -->|"green"| PUSH["publish multi-arch<br/>to Docker Hub + GHCR"]
    VER -->|"red"| STOP["nothing published"]
    VERN -->|"green"| PUSHN["publish<br/>package to npm"]
    VERN -->|"red"| STOP
    REL -->|"start on the tag"| MCPW["mcp-registry-publish.yml<br/>wait for both artifacts"]
    PUSH --> MCPW
    PUSHN --> MCPW
    MCPW --> MCP["publish server.json<br/>to the MCP Registry"]

    style STOP fill:#fde,stroke:#b55
    style PUSH fill:#dfd,stroke:#5b5
    style PUSHN fill:#dfd,stroke:#5b5
    style MCP fill:#dfd,stroke:#5b5
```

## One-time setup

### Docker Hub secrets

Create the repository `shibbirweb/mcp-bitbucket-read-only` on Docker Hub, then in the GitHub repository's **Settings, Secrets and variables, Actions**:

| Secret | Value |
| --- | --- |
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | A Docker Hub personal access token with **Read, Write, Delete** |

Use a token, not your password: it is scoped and revocable on its own. Read and Write is enough to push an image, but `dockerhub-description.yml` also edits the repository description, which needs Delete as well; a push-only token publishes the image and then fails the description step with a bare `Forbidden`.

The publish workflow checks both are present and fails with a clear message if not, rather than failing later inside the login step.

### npm publishing

`npm-publish.yml` authenticates over OIDC against a trusted publisher, with the `NPM_TOKEN` repository secret as a fallback for the first release. npm tries OIDC first: the workflow declares `id-token: write`, npm exchanges that token for publish rights, and no secret is involved. Every publish carries a provenance attestation (`--provenance`).

It is configured once on npmjs.com under the package's **Settings, Trusted publishers**, pointing at this repository and `npm-publish.yml`. It must grant the **`npm publish`** permission. A trust configuration created after 3 September 2026 defaults to `npm stage publish` only, which sends releases to a staging area for manual 2FA approval instead of publishing them, and a workflow running `npm publish` against a stage-only configuration is rejected.

**The first version needs `NPM_TOKEN`.** A trusted publisher cannot be configured for a package that does not exist yet, so the first release publishes with a token instead:

1. On npmjs.com, create a **granular access token** with read and write access to packages, allowed to bypass 2FA (a token that needs a one-time code cannot publish from CI). Its scope can be all packages, since this one does not exist yet.
2. Store it as the repository secret `NPM_TOKEN`.
3. Cut the first release. `npm-publish.yml` publishes `1.0.0` with the token.
4. On npmjs.com, open the new package's **Settings, Trusted publishers**, and add GitHub Actions with this repository and `npm-publish.yml`, granting `npm publish`.
5. **Delete the `NPM_TOKEN` secret, and revoke the token on npmjs.com.** A long-lived publish token is exactly what OIDC exists to make unnecessary; from here on every release publishes over OIDC.

If neither works (no trusted publisher, no token), the publish fails with `ENEEDAUTH`.

### MCP Registry publishing

`mcp-registry-publish.yml` authenticates with `mcp-publisher login github-oidc`, which trades the workflow's OIDC token for the `io.github.shibbirweb/*` namespace. No secret is needed and none should be added.

The registry stores metadata only. It proves the entry belongs to us by reading two things off artifacts we already publish:

| Package entry | Proof | Where it lives |
| --- | --- | --- |
| npm | `mcpName` must equal the name in `server.json` | `package.json` |
| oci | `io.modelcontextprotocol.server.name` annotation must equal it too | `Dockerfile` |

Both are checked against the **published** artifact, not the working tree, which is why the workflow waits for the npm version and the image tag to appear before publishing. The image annotation in particular only counts once an image carrying it is on Docker Hub, so adding that label never takes effect in the release it lands in; it takes effect in the next one.

`server.json` is versioned in the repository and kept in step with `package.json` by `scripts/sync-version.mjs`, including the tag inside the `oci` identifier. CI additionally asserts that `server.json` and `package.json` still name the same package, because a rename is only rejected at publish time, which is after the npm version has become immutable.

### GitHub Container Registry

`docker-publish.yml` pushes to `ghcr.io/shibbirweb/mcp-bitbucket-read-only` with the job's own `GITHUB_TOKEN` (`packages: write`), so there is no secret to add. The image's `org.opencontainers.image.source` label links the package to this repository.

**One step by hand, once:** a new container package can start out private. After the first release that pushes to GHCR, open the package (the repository's **Packages** panel, or your profile's **Packages** tab), **Package settings**, **Change visibility**, and make it **Public**. Until then, pulling it needs a GitHub login.

Docker Hub stays the primary listing: `server.json` and the MCP Registry name the Docker Hub image.

### Initialise the wiki

**The wiki repository does not exist until the first page is created.** Open the repository's Wiki tab, create any page, save it. `wiki.yml` will then overwrite it on the next run.

Without this the workflow fails at the clone step; it prints an explicit message saying what to do.

If your organisation does not allow `GITHUB_TOKEN` to write the wiki, create a fine-grained PAT with wiki write access and store it as `WIKI_TOKEN`. The workflow prefers it and falls back to `GITHUB_TOKEN`.

## Cutting a release

Releases are cut from GitHub, never from a laptop: **Actions, Release, Run workflow**, on `master`.

| Input | Choices | Effect |
| --- | --- | --- |
| `bump` | `patch` (default), `minor`, `major`, `current` | `patch`, `minor` and `major` bump `package.json`. `current` releases the version already in it, which is how the first release, `1.0.0`, goes out |
| `prerelease` | off (default), on | A GitHub pre-release: npm publishes under `next`, and Docker Hub's `latest` stays where it was |

Before running it, put the changes the release ships under `## [Unreleased]` in `CHANGELOG.md` (Keep a Changelog headings: `### Added`, `### Changed`, `### Fixed`). That text becomes the GitHub release description, so release notes are written there and nowhere else.

What the run does, in order. Nothing is tagged until every check has passed:

1. **Version.** `npm version <bump> --no-git-tag-version` writes `package.json` and the lockfile, and its `version` script runs `scripts/sync-version.mjs`, which rewrites the tag list in `README.dockerhub.md` and the versions in `server.json`. With `current`, nothing is bumped and `sync-version.mjs --check` confirms the copies agree.
2. **The tag is new.** If `vX.Y.Z` already exists the run stops: an npm version is permanent, and a second release of it could only fail halfway.
3. **Changelog.** `scripts/changelog.mjs prepare` turns the `[Unreleased]` entries into `## [X.Y.Z] - YYYY-MM-DD`, leaving an empty `[Unreleased]` on top, and refuses if there are none. With `current`, the version's existing section must have entries, `[Unreleased]` must be empty (so nothing is silently left out), and the section gets today's date if it has none. `scripts/changelog.mjs notes` then prints the section body as the release notes.
4. **Typecheck and the whole suite.**
5. **Commit.** `chore: release X.Y.Z`, by `github-actions[bot]`, pushed to `master`. The push fails rather than overwrites if `master` moved during the run.
6. **Tag and release.** `vX.Y.Z` on that commit, with the notes from step 3.
7. **Publish.** Starts `docker-publish.yml`, `npm-publish.yml` and `mcp-registry-publish.yml` on the tag, and `dockerhub-description.yml` on `master`.

### Why the release workflow starts the others itself

A release created with a workflow's own `GITHUB_TOKEN` does not trigger other workflows: GitHub suppresses those events to prevent loops. So `release: published` never fires for a release `release.yml` creates, and the publish workflows would never run. `workflow_dispatch` is the exception GitHub allows, so `release.yml` starts each one with `gh workflow run <file> --ref vX.Y.Z -f tag=vX.Y.Z`.

Running them on the tag ref means each checks out and verifies exactly the released commit, and Docker's semver tags come from that tag. Keeping them as separate workflows, rather than folding them into `release.yml`, keeps npm's trusted publisher pointing at `npm-publish.yml`, and lets each be re-run on its own.

The push of the release commit starts no workflow either, for the same reason, which is why `release.yml` starts `dockerhub-description.yml` too.

Publishing a release by hand in the GitHub UI still works: it fires `release: published`, and the three publish workflows run as before. `release.yml` is not involved.

### When something fails

| Fails at | State | What to do |
| --- | --- | --- |
| Steps 1 to 4 | Nothing committed, tagged or published | Fix the cause (usually the changelog), run the release again |
| Step 5 (push) | Nothing tagged | `master` moved; run the release again |
| A publish workflow | Tag and release exist; that channel did not publish | Fix the cause, then re-run **that** workflow from the Actions tab on the tag (Run workflow, use workflow from `vX.Y.Z`, tag `vX.Y.Z`). Do not run the release again |
| `mcp-registry-publish.yml` gave up waiting | npm or the image took more than ten minutes | Re-run it on the tag once both are out |

### The first release

`1.0.0` is already in `package.json` and its section is in `CHANGELOG.md`, so the first run uses `bump: current`.

Two channels need a one-time step that no workflow can do (see [One-time setup](#one-time-setup)):

- **npm:** with `NPM_TOKEN` set, `npm-publish.yml` publishes `1.0.0` with the token. Afterwards configure the trusted publisher and delete the secret, as in [npm publishing](#npm-publishing).
- **Docker Hub:** the first image push creates the repository `shibbirweb/mcp-bitbucket-read-only` if it does not exist. Until then `dockerhub-description.yml` fails with `Not Found`; re-run it after the first image is out, or create the repository on Docker Hub beforehand.
- **MCP Registry:** it waits up to ten minutes for both npm and the image. If it gives up, re-run it on `v1.0.0`.

### One version, in one place

`package.json` is the source of truth, and everything that can derive from it does.

The version a client sees in the MCP handshake is read at startup by `PackageVersionLoader`, so it cannot drift: `McpBitbucketServer` takes `version` as a required constructor argument with no default, because a default is a second place to remember and the one that silently wins when it is forgotten. `package.json` is present in every way this server ships, including the runtime image, which copies it in before the build output.

Two copies cannot read `package.json`: the tag list in `README.dockerhub.md`, because it is prose, and `server.json`, which the MCP Registry reads. `scripts/sync-version.mjs` writes it, `npm run sync-version` runs it on its own, and `node scripts/sync-version.mjs --check` fails without writing. CI runs the check, so a hand-edited version is caught on the pull request. If the tags section is ever restructured, the script fails loudly rather than quietly matching nothing.

### The tag must match package.json

Both publish workflows compare the release tag against `package.json` and fail if they disagree. A release tagged `v1.2.0` built from a tree still saying `1.1.0` ships an artifact whose version contradicts its own release notes, and on npm that cannot be taken back. `release.yml` makes the mismatch impossible, since the tag is created from the same bump; the check still guards a release published by hand or a manual run.

### Tags produced

A release of `v1.2.3` pushes, to each registry:

```
shibbirweb/mcp-bitbucket-read-only:1.2.3
shibbirweb/mcp-bitbucket-read-only:1.2
shibbirweb/mcp-bitbucket-read-only:1
shibbirweb/mcp-bitbucket-read-only:latest

ghcr.io/shibbirweb/mcp-bitbucket-read-only:1.2.3
ghcr.io/shibbirweb/mcp-bitbucket-read-only:1.2
ghcr.io/shibbirweb/mcp-bitbucket-read-only:1
ghcr.io/shibbirweb/mcp-bitbucket-read-only:latest
```

`latest` is skipped for pre-releases (the `prerelease` input of `release.yml`, or the box on a release published by hand), so a release candidate is never handed to every `latest` user.

The rolling `1.2` and `1` tags let people pin to a compatibility level rather than an exact build or an unpinned `latest`.

### npm dist-tags

A normal release publishes under `latest`, which is what a bare `npx @shibbirweb/mcp-bitbucket-read-only` resolves to. A pre-release publishes under `next` instead, for the same reason `latest` is withheld on Docker Hub.

An npm version is permanent. It cannot be replaced, and unpublishing is restricted, so a mistake is corrected only by releasing a higher version. `npm-publish.yml` refuses upfront if the version in `package.json` is already on the registry, which is what a re-run of an already-published release would otherwise hit as an opaque `E403`.

The tarball is built by `prepack`, which runs for both `npm pack` and `npm publish`, so `dist/` cannot be stale: it is gitignored and therefore never comes from the checkout. `prepack` rather than `prepublishOnly` is what lets CI pack and test the exact artifact a release would send.

## Verification before publishing

Both publish workflows gate on two jobs, and `publish` does not run unless both pass: `verify`, which calls `ci.yml` against the exact ref being released, and `check-tag`.

Calling `ci.yml` repeats CI on purpose: a release can be cut from a tag that CI never saw in that exact state, and publishing an untested artifact is the one mistake that reaches users directly. Copies of the test job in each publish workflow would drift, so they call the one definition instead. Each still runs its own instance of it, so neither release channel ships on the strength of the other one's green tick.

## Multi-arch builds

Images are built for `linux/amd64` and `linux/arm64`, using QEMU on the amd64 runner for the arm64 layers. Apple Silicon is a large share of the audience for a locally-run MCP server, and an emulated image there is noticeably slow.

Both platforms are also built on every PR, without pushing, so a break in the arm64 path is caught during review rather than during a release.

Build cache uses GitHub Actions cache (`type=gha`), which keeps the arm64 build from dominating CI time.

## Docker Hub description

The Docker Hub page is not synced by the publish workflow. `dockerhub-description.yml` owns it, running on pushes to `master` that touch `README.dockerhub.md` and after every `release.yml` run, which is a second description written for that audience rather than a copy of `README.md`.

Keeping it out of the release means a wording change does not need a release to ship, and a failure to update the description cannot redden a release that published perfectly well.

## Publishing the wiki

`wiki.yml` mirrors `docs/wiki/` into the wiki repository on merge to `master`.

The wiki lives in a separate git repository that GitHub does not keep in sync with the code. Keeping the source in `docs/wiki/` means documentation is reviewed in pull requests alongside the change it describes, instead of being edited in a browser where it silently drifts.

The copy step deletes the wiki's top-level `*.md` first, so a page removed from `docs/wiki/` also disappears from the wiki. Anything committed directly through the wiki UI is overwritten on the next sync: `docs/wiki/` is the source of truth.

Page names come from filenames, so `Read-Only-Enforcement.md` becomes a page linked as `[Read Only Enforcement](Read-Only-Enforcement)`. `_Sidebar.md` is GitHub's special name for the wiki navigation panel.

The job is serialised with a `concurrency` group so two quick merges cannot race to push the wiki.

## Manual runs

Every workflow accepts `workflow_dispatch`. `docker-publish.yml`, `npm-publish.yml` and `mcp-registry-publish.yml` take an optional `tag` input for re-publishing a specific tag, for example after fixing a Docker Hub credential or configuring a trusted publisher; `docker-publish.yml` and `npm-publish.yml` also take `prerelease`. Choose the tag itself under **Use workflow from** as well, so the run uses the workflow files and code of that release. With a `tag`, both check it against `package.json` before publishing, and Docker computes its version tags from it.
