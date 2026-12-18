# Getting Started

This page takes you from nothing to asking your AI assistant about your Bitbucket repositories, in about five minutes.

```mermaid
flowchart LR
    Y["You"] -->|"ask in plain words"| C["Your MCP client<br/>Claude Desktop, Claude Code, ..."]
    C -->|"picks a tool"| S["mcp-bitbucket-read-only"]
    S -->|"read-only request"| B[("Bitbucket Cloud")]
    B -->|"PRs, code, logs"| S
    S -->|"results"| C
    C -->|"the answer"| Y
```

You set up the middle box once, in step 2. After that you only talk to the assistant.

## What you need

- An MCP client: **Claude Desktop**, **Claude Code**, or any other client that supports MCP servers.
- Either **Node.js 22 or newer** (check with `node --version`) or **Docker**.
- A **Bitbucket Cloud** account that can see the repositories you want to ask about. Bitbucket Data Center is not supported.

## Step 1: create a read-only token

1. Open <https://id.atlassian.com/manage-profile/security/api-tokens> (in Bitbucket: your avatar, **Account settings**, **Security**, **Create and manage API tokens**).
2. Choose **Create API token with scopes**, give it a name such as `mcp-bitbucket-read-only`, and pick an expiry date.
3. Choose the **Bitbucket** app.
4. Tick only these scopes, all of them `read:`:

| Scope | Lets the assistant read |
| --- | --- |
| `read:repository:bitbucket` | Repositories, code, commits, diffs, build statuses |
| `read:pullrequest:bitbucket` | Pull requests, comments, tasks, default reviewers |
| `read:pipeline:bitbucket` | Pipelines, step logs, environments and deployments |
| `read:workspace:bitbucket` | Your workspaces, and code search |

5. Copy the token. Bitbucket shows it once.

Leave out a scope you don't need: only the tools that need it stop working, with a clear message. [Tokens and Access](Tokens-and-Access) has the full table and other kinds of token.

## Step 2: add the server to your client

### Claude Desktop

Open **Settings, Developer, Edit Config**. This opens `claude_desktop_config.json`. Add:

```json
{
  "mcpServers": {
    "bitbucket": {
      "command": "npx",
      "args": ["-y", "@shibbirweb/mcp-bitbucket-read-only"],
      "env": {
        "BITBUCKET_EMAIL": "you@example.com",
        "BITBUCKET_API_TOKEN": "your-api-token",
        "BITBUCKET_REPOS": "myteam/*"
      }
    }
  }
}
```

If the file already has an `mcpServers` section, add `"bitbucket": {...}` inside it next to the others.

- `BITBUCKET_EMAIL` is the email of your **Atlassian account**, not your Bitbucket username.
- `BITBUCKET_REPOS` is optional. `myteam/*` allows every repository in the `myteam` workspace; see [Configuration](Configuration) for other forms. Leave it out to read everything the token can.

### Claude Code

Create `.mcp.json` in your project folder with the same content as above. Claude Code asks you to approve the server the first time. Add `.mcp.json` to `.gitignore`, because it holds your token.

### With Docker instead of Node

Replace `command` and `args`, and keep the `env` block:

```json
"command": "docker",
"args": [
  "run", "-i", "--rm",
  "-e", "BITBUCKET_EMAIL", "-e", "BITBUCKET_API_TOKEN", "-e", "BITBUCKET_REPOS",
  "shibbirweb/mcp-bitbucket-read-only:1"
]
```

See [Docker](Docker) for more.

## Step 3: restart and ask

Quit and reopen your client (in Claude Desktop, Cmd+Q on a Mac, not just closing the window). Then try:

> "Which repositories can you read?"
> "List the open pull requests in myteam/backend."
> "Review PR 412: what changed, and is anything risky?"
> "Why did the last pipeline on main fail?"

The assistant picks the right tool, runs it, and answers.

## Next steps

- **What can the assistant do?** See [Using the Tools](Using-the-Tools).
- **Limit it to some repositories?** See the allowlist in [Configuration](Configuration).
- **Something not working?** See [Troubleshooting](Troubleshooting).
