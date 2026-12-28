# Connectors

A connector you add on claude.ai belongs to the account. One you add from the terminal belongs to this computer: your sign-in, for you, on this machine only.

## Add one and sign in

| App | Add | Sign in |
|---|---|---|
| Claude | `claude mcp add --scope user --transport http NAME URL` | `claude mcp login NAME` |
| Codex | `codex mcp add NAME --url URL` | starts by itself. If not, `codex mcp login NAME` |
| Antigravity | `agy mcp add NAME URL` | open `agy`, type `/mcp`, pick NAME, then Authenticate |

The sign-in opens your browser. If it ends with a code, paste that code back into the terminal, not the chat. Docs connectors have no sign-in, so skip it there. If a name is already there, ask before replacing it. Restart the app afterwards. To see what you have: `claude mcp list`, `codex mcp list`, `agy mcp list`.

If the same service was connected on the account, it can come off there once the local one works. Ask first: it stops working on their phone, on the web, and for anyone else on that account.

## Gmail, Calendar, Drive, Docs, Sheets
Google has an official command line tool, `gwscli`. All three apps can use it, and you sign in once. If it is already there, run `gwscli auth status` first and keep a sign-in that works.

1. `npm install -g @googleworkspace/gwscli`
2. Open Google's [setup page](https://console.cloud.google.com/auth/overview/personal?apis=ws,wsmcp,tasksmcp&clientType=desktop&isAgent=true), click **Create Client** and download the file.
3. `gwscli auth setup` and give it that file.
4. `gwscli auth login --bundle=readonly` and approve in the browser. Read-only is the right start. To let it write later: `gwscli auth login gmail`
5. `gwscli skills install --dir ~/.agents/skills`, and for Claude `gwscli skills install --dir ~/.claude/skills`

Steps 2 to 4 are for the person, in their own terminal and browser. Never open or read the downloaded file. If Google says you cannot create a project, ask your Workspace admin. Full guide: https://developers.google.com/workspace/guides/workspace-cli

## Company connectors
Ask the person for their team's list of names and `https` addresses. They go in with the same commands.

## Useful ones

| Name | Address | For |
|---|---|---|
| cartesia | `https://mcp.cartesia.ai/mcp` | voice |
| heygen | `https://mcp.heygen.com/mcp/v1` | video |
| figma | `https://mcp.figma.com/mcp` | designs |
| posthog | `https://mcp.posthog.com/mcp` | product analytics |
| cloudflare | `https://mcp.cloudflare.com/mcp` | hosting |
| vercel | `https://mcp.vercel.com` | hosting |
| telnyx | `https://api.telnyx.com/v2/mcp` | phone and text messages |
| openai-docs | `https://developers.openai.com/mcp` | docs, no sign-in |
| claude-docs | `https://platform.claude.com/docs/mcp` | docs, no sign-in |
| langchain-docs | `https://docs.langchain.com/mcp` | docs, no sign-in |
| livekit-docs | `https://docs.livekit.io/mcp` | docs, no sign-in |

Add only the ones you use. Every connector takes some of the model's attention.
