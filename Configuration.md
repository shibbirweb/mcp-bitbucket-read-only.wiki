# Configuration

Everything is set with environment variables, in the `env` block of your MCP client's config (or `-e` flags with Docker). None is required: with nothing set, the server starts and reads public repositories.

**Nothing is fatal.** A setting the server cannot use becomes a warning on stderr (in Claude Desktop, the server's log) and a safe fallback. That is deliberate: an MCP client cannot show why a process died during the handshake, but it can show a tool's error message, so a running server that explains the problem is always more useful than one that exits.

## All settings

| Setting | Default | If the value is wrong |
| --- | --- | --- |
| `BITBUCKET_EMAIL` | | Without `BITBUCKET_API_TOKEN`: warning, ignored |
| `BITBUCKET_API_TOKEN` | | Without `BITBUCKET_EMAIL`: warning, falls back to the access token, or to anonymous |
| `BITBUCKET_ACCESS_TOKEN` | | Ignored, with a warning, when an API token is also set |
| `BITBUCKET_REPOS` | every repository the token can read | A bad entry is skipped with a warning. If **no** entry is valid, **nothing** can be read |
| `BITBUCKET_REPO_URLS` | | Older name for `BITBUCKET_REPOS`, read when that is not set |
| `BITBUCKET_MAX_DIFF_BYTES` | `100000` | Not a positive whole number: the default, with a warning |
| `BITBUCKET_MAX_FILE_BYTES` | `200000` | Same |
| `BITBUCKET_MAX_LOG_BYTES` | `100000` | Same |
| `BITBUCKET_MAX_PAGES` | `10` | Same |
| `BITBUCKET_TIMEOUT_MS` | `30000` | Same |
| `BITBUCKET_API_BASE_URL` | `https://api.bitbucket.org/2.0` | For tests only. Must be https (plain http only on `localhost`), without credentials, query or fragment; otherwise the default, with a warning |

## Credentials

```json
"env": {
  "BITBUCKET_EMAIL": "you@example.com",
  "BITBUCKET_API_TOKEN": "your-api-token"
}
```

or

```json
"env": {
  "BITBUCKET_ACCESS_TOKEN": "your-access-token"
}
```

Which to choose, and which scopes to give the token, is on [Tokens and Access](Tokens-and-Access). On startup the server logs which kind it is using ("API token for you@example.com", "access token (Bearer)", or "anonymous"), never the token itself.

## The repository allowlist

`BITBUCKET_REPOS` limits the server to some repositories. Without it, the server reads anything the token can.

| Entry | Allows |
| --- | --- |
| `myteam/backend` | That repository |
| `myteam/*` | Every repository in the `myteam` workspace |
| `https://bitbucket.org/myteam/backend` | That repository (any page inside it works too) |
| `git@bitbucket.org:myteam/backend.git` or `git@ssh.bitbucket.org:myteam/backend.git` | That repository |

Separate entries with commas, spaces or new lines. Matching ignores case.

```json
"BITBUCKET_REPOS": "myteam/backend, myteam/frontend, platform/*"
```

What it changes:

- **A refused repository is never contacted.** The check runs before a request is built.
- **`list_repos`** lists the allowed repositories instead of everything the token can see.
- **`search_code`** is narrowed to the allowed repositories in the request, and any match outside them is dropped from the answer.
- **Shortcuts.** With exactly one repository allowed, tools work without `repo`. With every entry in one workspace, a bare slug (`backend`) is enough.

It **fails closed**: if the variable is set but every entry is invalid, nothing can be read, and the warning says why. It never falls back to allowing everything.

The allowlist is a fence inside what the token can see, not a replacement for a read-only token.

## Limits

Each limit bounds one tool result, so a huge diff or log cannot flood the conversation.

| Setting | Bounds | When it cuts |
| --- | --- | --- |
| `BITBUCKET_MAX_DIFF_BYTES` | `get_pr_diff`, `get_diff` | Keeps the start, and says how to read the rest: pass `paths` for particular files |
| `BITBUCKET_MAX_FILE_BYTES` | `read_file` | Keeps the start; `start_line` and `end_line` read a window inside what was fetched |
| `BITBUCKET_MAX_LOG_BYTES` | `get_pipeline_step_log` | Keeps the **end**, where the failure usually is |
| `BITBUCKET_MAX_PAGES` | Every list | Stops paging and reports `has_more: true` |
| `BITBUCKET_TIMEOUT_MS` | Every request | Fails that call with a message naming the setting |

Every cut is marked in the output with the setting that controls it.

## Coming from the older Bitbucket server

This server replaces a private, pull-request-only predecessor. Its seven tools (`list_repos`, `list_pull_requests`, `get_pull_request`, `list_pr_comments`, `list_pr_activity`, `get_pr_diff`, `get_pr_diffstat`) exist here with the same names and arguments, and its settings work unchanged:

| Old setting | Here |
| --- | --- |
| `BITBUCKET_EMAIL`, `BITBUCKET_API_TOKEN` | Same |
| `BITBUCKET_REPO_URLS` | Read as the allowlist when `BITBUCKET_REPOS` is not set |

Differences you may notice:

- Lists come back as `{ "pull_requests": [...], "count": 25, "has_more": false }` instead of a bare array, and take a `limit`.
- The pull request link field is `url` instead of `link`.
- The diff limit is 100 KB instead of 30 KB, and `get_pr_diff` can return only some files.
