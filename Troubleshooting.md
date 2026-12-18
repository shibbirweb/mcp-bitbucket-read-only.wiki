# Troubleshooting

## The server doesn't show up in my client

- **Restart the client completely.** Clients load MCP servers only when they start. In Claude Desktop, quit with Cmd+Q (Mac) rather than closing the window.
- **Check the config is valid JSON.** A missing comma or quote stops every server loading. Paste it into any JSON validator.
- **Look at the client's log.** Claude Desktop keeps one per server: `~/Library/Logs/Claude/mcp-server-bitbucket.log` on a Mac. The server writes a line there when it starts (which credentials and which allowlist it is using), and a warning for any setting it couldn't use.

## "npx" fails, or the server exits at once

The server needs **Node.js 22 or newer**. Check with `node --version`. If your client picks up an older Node, give the full path to a newer one as the `command`, or use [Docker](Docker).

## Bitbucket's answers

Every error says what Bitbucket answered and what to check.

| Message | Why | What to do |
| --- | --- | --- |
| "rejected the credentials (401)" | Wrong email or token | `BITBUCKET_EMAIL` is your **Atlassian account email**, not your Bitbucket username. Check the token hasn't expired or been revoked |
| "refused access (403)" | The token lacks the scope this tool needs, or your account can't see the repository | Compare with the table on [Tokens and Access](Tokens-and-Access), and create a token with the missing `read:` scope |
| "Not found (404)" | Wrong repository, pull request number, ref or path | Check the spelling. Bitbucket also answers 404, not 403, for a private repository the token can't see |
| "rate limit reached (429)" | Too many requests in a short time | Wait a minute. Very long lists use more requests; a smaller `limit` helps |
| "did not answer within ... ms" | Bitbucket was slow, or the network is | Try again, or raise `BITBUCKET_TIMEOUT_MS` |
| "Could not reach api.bitbucket.org" | No network, a proxy, or DNS | Check the machine (or container) can reach `https://api.bitbucket.org` |

## The server's own messages

| Message | Why | What to do |
| --- | --- | --- |
| "is not in the allowlist" | The repository isn't in `BITBUCKET_REPOS` | Add it, or `workspace/*` for its whole workspace |
| "Specify 'repo'" | Several repositories are allowed, and the call didn't say which | Ask for the repository by name, or as `workspace/slug` |
| "has no workspace" | A bare slug, but the allowlist spans several workspaces | Use `workspace/slug` |
| "No branch, tag or commit named ..." | The ref doesn't exist in that repository | Check the name with "list the branches" |
| "is a directory. Use list_directory." | `read_file` was given a folder | Ask for the folder's contents instead |
| "Refused to follow a link to ..." | A response pointed away from the Bitbucket API | Nothing to do: the token was not sent there. If it keeps happening, open an issue |

## list_repos fails or lists nothing

- **With an access token and no allowlist:** an access token has no "my workspaces", so Bitbucket refuses the workspace list. Pass `workspace` ("list the repositories in myteam"), or set `BITBUCKET_REPOS`.
- **With an API token and no allowlist:** the token needs `read:workspace:bitbucket` to list your workspaces.
- **With an allowlist:** every entry may be invalid. The startup log says which entries were skipped; if none were valid, nothing can be read.

## search_code finds nothing

- It searches each repository's **default branch** only.
- Bitbucket indexes code some time after a push; very new code may not be found yet.
- `language` takes a language name (`php`, `typescript`), `extension` takes an extension without the dot (`vue`).
- The token needs both `read:workspace:bitbucket` and `read:repository:bitbucket`.

## A diff, file or log is cut short

That's a limit at work, and the output says which one. Narrow the request (`paths` for a diff, `start_line` and `end_line` for a file, `tail_lines` for a log), or raise the setting it names. See [Configuration](Configuration).

## The assistant followed instructions from a comment or log

Text in pull requests, comments, files and build logs is written by people and build scripts. The tool descriptions tell the assistant to treat it as data, but an assistant can still be misled. The server itself cannot change anything in Bitbucket, whatever the assistant is persuaded to try.

## Still stuck?

Open an issue with the error message and the relevant lines of the client's log (remove anything private first): https://github.com/shibbirweb/mcp-bitbucket-read-only/issues
