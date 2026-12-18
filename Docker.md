# Docker

The image `shibbirweb/mcp-bitbucket-read-only` runs the same server with nothing else installed. It's built for Intel and Apple Silicon (`linux/amd64` and `linux/arm64`) and runs as the image's unprivileged `node` user.

Every release pushes the same image to two registries, with the same tags:

| Registry | Image |
| --- | --- |
| Docker Hub | `shibbirweb/mcp-bitbucket-read-only` (or `docker.io/shibbirweb/mcp-bitbucket-read-only`) |
| GitHub Container Registry | `ghcr.io/shibbirweb/mcp-bitbucket-read-only` |

Use whichever your network or company allows; the examples below use Docker Hub.

| Tag | Gets |
| --- | --- |
| `latest` | The newest release |
| `1` | The newest 1.x release (recommended: new features and fixes, never a breaking change) |
| `1.0` | The newest 1.0.x release |
| `1.0.0` | Exactly that version |

## In your MCP client

```json
{
  "mcpServers": {
    "bitbucket": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-e", "BITBUCKET_EMAIL", "-e", "BITBUCKET_API_TOKEN", "-e", "BITBUCKET_REPOS",
        "shibbirweb/mcp-bitbucket-read-only:1"
      ],
      "env": {
        "BITBUCKET_EMAIL": "you@example.com",
        "BITBUCKET_API_TOKEN": "your-api-token",
        "BITBUCKET_REPOS": "myteam/*"
      }
    }
  }
}
```

- `-i` is required: the client talks to the server through its input and output.
- `--rm` removes the container when the client closes it.
- `-e NAME` with **no value** passes the variable through from the `env` block. The token then never appears in the `args`, which some clients show in their UI and logs.
- Pass every other setting the same way: `"-e", "BITBUCKET_MAX_DIFF_BYTES"` in `args`, and its value in `env`.

```mermaid
flowchart LR
    subgraph client["Your MCP client"]
        E["env block<br/>BITBUCKET_API_TOKEN=..."]
    end
    subgraph container["Docker container"]
        S["mcp-bitbucket-read-only<br/>(user: node)"]
    end
    E -->|"-e BITBUCKET_API_TOKEN<br/>(no value: passed through)"| S
    S -->|"https only"| B[("api.bitbucket.org")]
```

## What the container needs

Only outbound HTTPS to `api.bitbucket.org` (and to Bitbucket's log storage, for pipeline logs). It needs no volume, no port and no write access to anything: the server writes nothing to disk.

## Keeping a token out of the config file

If you would rather not put the token in the client's config, keep it in a file that only you can read and point Docker at it:

```json
"args": [
  "run", "-i", "--rm",
  "--env-file", "/Users/me/.config/bitbucket-mcp.env",
  "shibbirweb/mcp-bitbucket-read-only:1"
]
```

with `/Users/me/.config/bitbucket-mcp.env` holding one `NAME=value` per line:

```text
BITBUCKET_EMAIL=you@example.com
BITBUCKET_API_TOKEN=your-api-token
BITBUCKET_REPOS=myteam/*
```

## npm or Docker?

Both run the same code. npm (`npx`) starts a little faster and needs Node 22 or newer. Docker needs nothing but Docker and keeps the server walled off from the rest of your computer: it can only reach the network and the settings you pass in.
