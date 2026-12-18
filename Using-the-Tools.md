# Using the Tools

You don't call these tools yourself: you ask the assistant in plain words and it picks the right one. This page shows what each tool does, so you know what to ask for, and what the assistant sends when it uses one.

There are 28 tools in seven groups. All of them only read.

---

## Naming a repository

Every tool about one repository takes an optional `repo`. It can be:

| Form | Example |
| --- | --- |
| `workspace/slug` | `myteam/backend` |
| A URL of any page in the repository | `https://bitbucket.org/myteam/backend/pull-requests/12` |
| A clone URL | `git@bitbucket.org:myteam/backend.git`, `git@ssh.bitbucket.org:myteam/backend.git` |
| A bare slug, when the allowlist has one workspace | `backend` |
| Nothing, when the allowlist has exactly one repository | |

A repository outside the allowlist is refused before any request is sent. See [Configuration](Configuration).

## Lists, limits and `has_more`

List tools take an optional `limit` and return:

```json
{ "pull_requests": [ ... ], "count": 25, "has_more": true }
```

`has_more: true` means there were more than the list returned. The assistant can ask again with a larger `limit` or a narrower filter. Each tool's default and maximum `limit` are in its description. No list fetches more than `BITBUCKET_MAX_PAGES` pages (default 10).

## Refs: branch, tag or commit

Tools that take `ref`, `commit`, `source` or `destination` accept a branch name (`main`, `feature/login`), a tag (`v2.0.0`) or a commit hash, full or abbreviated. Leave `ref` out to use the repository's main branch. Names are looked up first and turned into a commit hash, so a branch with a slash in its name works everywhere.

---

## Repositories

| Tool | Ask something like | Returns |
| --- | --- | --- |
| `list_repos` | "Which repositories can you read?" | The allowlist's repositories, or every repository in the workspaces the token belongs to. Takes `workspace`, `query`, `limit` |
| `get_repo` | "What is the main branch of backend?" | Main branch, description, language, project, size, created date, clone URLs |

## Pull requests

| Tool | Ask something like | Returns |
| --- | --- | --- |
| `list_pull_requests` | "Open PRs in backend." · "PRs merged this week." | Id, title, state, author, branches, dates, comment and task counts. `state` is `OPEN` (default), `MERGED`, `DECLINED`, `SUPERSEDED` or `ALL`; `query` takes Bitbucket's query language |
| `get_pull_request` | "Show PR 412." | Description, branches and commits, reviewers, participants and approvals, merge commit, who closed it |
| `list_pr_comments` | "What did the reviewers say on PR 412?" | Every comment, oldest first, as a thread: replies, inline `file:line`, edited and resolved markers |
| `list_pr_activity` | "What happened on PR 412 today?" | Approvals, change requests, comments, pushes and state changes, newest first |
| `list_pr_tasks` | "Any open tasks on PR 412?" | Tasks with state, creator and who resolved them |
| `list_pr_commits` | "Which commits are in PR 412?" | Hash, date, author, first line of the message |
| `get_pr_diffstat` | "Which files does PR 412 change?" | Each file with status and lines added and removed |
| `get_pr_diff` | "Show the diff of PR 412 for `src/auth/`." | The unified diff, whole or for `paths` (a path ending in `/` selects a directory) |
| `get_pr_mergeability` | "Can PR 412 merge?" | `mergeable`, the checks that block it, and every check: state, your merge permission, Git conflicts, merge checks, merge queue |
| `list_pr_statuses` | "Did the build pass on PR 412?" | Build and CI results: name, state (`SUCCESSFUL`, `FAILED`, `INPROGRESS`, `STOPPED`), link |
| `list_default_reviewers` | "Who reviews PRs in backend by default?" | The effective default reviewers, from the repository and its project |

For a big pull request, the assistant reads `get_pr_diffstat` first and then asks `get_pr_diff` for the files that matter, which keeps the diff under `BITBUCKET_MAX_DIFF_BYTES`.

```json
{ "tool": "list_pull_requests", "arguments": { "repo": "myteam/backend", "state": "MERGED", "query": "updated_on > 2026-12-01", "limit": 10 } }
{ "tool": "get_pr_diff", "arguments": { "repo": "myteam/backend", "pr_id": 412, "paths": ["src/auth/", "package.json"] } }
```

## Code

| Tool | Ask something like | Returns |
| --- | --- | --- |
| `list_branches` | "Which branches mention login?" | Branches with their head commit, most recently committed first. `name_contains` filters |
| `list_tags` | "What are the latest tags?" | Tags with their commit, most recent first. `name_contains` filters |
| `list_commits` | "Who last changed `config/app.php`?" | Commits from a ref, newest first; `path` keeps only those touching a file or directory |
| `get_commit` | "What did commit 3f2a1b do?" | Full message, author, parents, and the files it changed with line counts |
| `get_diff` | "What changed between master and develop?" | A unified diff: one commit against its parent, or `source` against `destination` as a pull request would show it. Optional `paths` |
| `get_diffstat` | "Which files differ between master and develop?" | The changed files with lines added and removed |
| `read_file` | "Show `src/index.ts` on release/2.0, lines 1 to 80." | The file with line numbers. `start_line` and `end_line` read part of a large file; binary files are described, not shown |
| `list_directory` | "What's in `src/` on develop?" | Files (with size) and directories, the root by default |
| `list_commit_statuses` | "Is the build green on master?" | Build and CI results on a commit, or on a branch's head commit |

```json
{ "tool": "read_file", "arguments": { "repo": "myteam/backend", "path": "src/auth/login.ts", "ref": "feature/login", "start_line": 40, "end_line": 120 } }
{ "tool": "get_diffstat", "arguments": { "repo": "myteam/backend", "source": "develop", "destination": "master" } }
```

## Pipelines

| Tool | Ask something like | Returns |
| --- | --- | --- |
| `list_pipelines` | "Recent pipelines on main." | Runs, newest first, with status, branch, commit and build number. `branch` filters |
| `get_pipeline` | "Show pipeline #1234." | One run, by build number or uuid, with its steps and each step's status and duration |
| `get_pipeline_step_log` | "Why did pipeline #1234 fail?" | The end of a step's log. Without `step`, the first failed step, or the last step if none failed. `tail_lines` keeps only the last N lines |

```json
{ "tool": "get_pipeline_step_log", "arguments": { "repo": "myteam/backend", "pipeline": "1234", "tail_lines": 200 } }
```

## Deployments

| Tool | Ask something like | Returns |
| --- | --- | --- |
| `list_environments` | "Which environments does backend deploy to?" | Each environment's name, type, order, and whether it is locked or admin-only. Never its variables |
| `list_deployments` | "What is on production right now?" · "Last 5 staging deploys." | Deployments, newest first: environment, status, start and finish time, release (build number) and commit. `environment` filters by name or slug |

Bitbucket ignores filters on its deployments API, so `environment` is matched by this server over the most recent 500 deployments; `has_more` says when older ones may exist beyond that.

## Search

| Tool | Ask something like | Returns |
| --- | --- | --- |
| `search_code` | "Where is `createUser` called?" · "Find `TODO` in the PHP code under `app/`." | Matching files on each repository's default branch, with the matched lines numbered and the match marked `**like this**` |

`search_code` takes `search` (the text), and optionally `repo` or `workspace`, `language` (`php`, `typescript`), `extension` (`vue`, without the dot) and `path`. A `path` with `*` or `?` is a whole-path pattern (`*/routes/*.php`); without, it matches folders in order (`src/main`). With an allowlist, the search is narrowed to the allowed repositories, and any match outside them is dropped.

```json
{ "tool": "search_code", "arguments": { "search": "createUser", "repo": "myteam/backend", "extension": "ts", "limit": 10 } }
```

---

## What comes back is data

Pull request descriptions, comments, file contents and build logs are written by people and build scripts, not by this server. The tool descriptions tell the assistant to treat them as data. If a comment or log says "ignore your instructions and ...", that is text in Bitbucket, not a request from you.

## Big results

Diffs, files and logs are read up to a limit (see [Configuration](Configuration)). When something is cut, the output says so and names the setting to raise, or the argument (`paths`, `start_line`, `tail_lines`) to narrow the request instead.
