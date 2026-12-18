# Tokens and Access

The server reads Bitbucket as you, with a token you create. Give it a token that **can only read**: then nothing can write through it, whatever happens. That is the second of the two read-only layers described in [Read Only Enforcement](Read-Only-Enforcement), and the one that does not depend on this code at all.

## Which kind of token

| Kind | Settings | Sent as | Good for |
| --- | --- | --- | --- |
| **API token** (recommended) | `BITBUCKET_EMAIL` + `BITBUCKET_API_TOKEN` | `Basic` auth with the email | Your own access, across every workspace you belong to |
| **Access token** | `BITBUCKET_ACCESS_TOKEN` | `Bearer` | One repository, project or workspace, not tied to a person |
| **None** | nothing | no header | Public repositories only |

If both an API token and an access token are set, the API token is used and a warning says so.

Bitbucket's old **app passwords** are being retired by Atlassian in favour of API tokens. Use an API token.

## Creating an API token

1. Open <https://id.atlassian.com/manage-profile/security/api-tokens>. From Bitbucket: your avatar, **Account settings**, **Security**, **Create and manage API tokens**.
2. Choose **Create API token with scopes**. A token without scopes is not accepted by Bitbucket's API.
3. Name it (for example `mcp-bitbucket-read-only`) and choose an expiry date.
4. Choose the **Bitbucket** app, then tick only `read:` scopes from the table below.
5. Copy the token when it is shown. Bitbucket shows it once; if you lose it, create another.

Put the token in `BITBUCKET_API_TOKEN` and your Atlassian account email (not your Bitbucket username) in `BITBUCKET_EMAIL`.

## Which scopes each tool needs

| Scope | Tools |
| --- | --- |
| `read:repository:bitbucket` | `get_repo`, `list_branches`, `list_tags`, `list_commits`, `get_commit`, `get_diff`, `get_diffstat`, `read_file`, `list_directory`, `list_commit_statuses`, and `list_repos` |
| `read:pullrequest:bitbucket` | `list_pull_requests`, `get_pull_request`, `list_pr_comments`, `list_pr_activity`, `list_pr_tasks`, `list_pr_commits`, `get_pr_diffstat`, `get_pr_diff`, `get_pr_mergeability`, `list_pr_statuses`, `list_default_reviewers` |
| `read:pipeline:bitbucket` | `list_pipelines`, `get_pipeline`, `get_pipeline_step_log`, `list_environments`, `list_deployments` |
| `read:workspace:bitbucket` | `search_code` (with `read:repository:bitbucket`), and `list_repos` when no allowlist is set |

Two notes:

- `get_pr_diff` is answered by Bitbucket with a redirect to the repository's diff, so it needs `read:repository:bitbucket` as well.
- Tools that take a branch or tag name (`read_file`, `list_commits`, `get_diff` and others) look the name up first, which also uses `read:repository:bitbucket`.

A tool whose scope is missing returns a 403 message naming the likely cause; every other tool keeps working. So you can start with only the scopes you need and add more later by creating a new token.

**Never tick a `write:`, `admin:` or `delete:` scope.** No tool needs one.

## Access tokens

A repository, project or workspace **access token** is created by an admin of that repository, project or workspace (**Repository settings**, **Access tokens**, and the same under project and workspace settings). Give it only read permissions.

```json
"env": {
  "BITBUCKET_ACCESS_TOKEN": "your-access-token",
  "BITBUCKET_REPOS": "myteam/backend"
}
```

An access token belongs to the repository, project or workspace, not to a person, so it has no "my workspaces". Without an allowlist, `list_repos` needs its `workspace` argument; with one, it lists the allowlist as usual.

## What the assistant can see

Everything the token can see, inside the allowlist if you set one. What a tool returns becomes part of your conversation with the AI provider. Choose the scopes and the allowlist with that in mind. See [PRIVACY.md](https://github.com/shibbirweb/mcp-bitbucket-read-only/blob/master/PRIVACY.md).

## Keeping the token safe

- The client's config file holds the token in plain text. Keep it out of version control (`.mcp.json` in `.gitignore`).
- With Docker, pass `-e BITBUCKET_API_TOKEN` with no value, so the token is taken from `env` and never appears in the `args`.
- The server never prints the token: not on startup, not in errors. Errors carry the HTTP status and Bitbucket's message only.
- Set an expiry date, and revoke the token from the same Atlassian page when you stop using it.
