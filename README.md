# Versabot for AI agents

<img src="assets/versabot-400.png" alt="Versabot logo" width="96" height="96">

Connect Versabot to Claude, ChatGPT, Codex, Cursor, VS Code, Gemini CLI, Cline or any MCP client, and run your marketing from the chat.

Versabot is a marketing workspace for small businesses and the agencies that serve them. It keeps your leads, CRM, social calendar, landing pages, reports and client accounts in one place.

With the Versabot connector you can ask "what should I work on today?" and get today's moves from your account. You can ask which channels brought in revenue last month, how a funnel is converting, or who your best customers are. You can also ask it to draft three LinkedIn posts, build a landing page for a new offer, or start an A/B test on a headline.

This repository holds setup files only: plugin manifests, an MCP config, a skill and setup steps. Versabot itself is a hosted service at https://www.versabot.co.

## Server

| | |
| --- | --- |
| MCP server URL | `https://www.versabot.co/api/growth/v2/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with PKCE. No API key is needed. |
| Docs | https://www.versabot.co/mcp-server |

## How sign-in works

You paste the server URL into your client. The first time the client connects, it opens Versabot's sign-in page in your browser. You sign in, choose the workspace and the permissions, and you're connected. Your client handles the token from then on.

If your client only accepts a fixed header and can't run OAuth, create a scoped `vbt_` token in Versabot settings and send it as `Authorization: Bearer <token>`. Keep the token in your client's settings, not in a prompt or a file you commit.

## Setup

### Claude (claude.ai, desktop and mobile)

[Add Versabot to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Versabot&connectorUrl=https%3A%2F%2Fwww.versabot.co%2Fapi%2Fgrowth%2Fv2%2Fmcp%2Fdirectory). The link opens Claude's **Add custom connector** form with Versabot filled in. Check it, click **Add**, then **Connect** and sign in to Versabot.

To do it by hand, open **Settings > Connectors**, click **Add custom connector** and paste `https://www.versabot.co/api/growth/v2/mcp/directory`. On a Team or Enterprise plan, an Owner adds it once under **Organization settings > Connectors**.

From Claude, anything that posts, sends or spends waits for a person to approve it in Versabot.

### ChatGPT

ChatGPT adds MCP servers as custom connectors in developer mode.

1. In ChatGPT settings, open the apps (connectors) section and turn on developer mode.
2. Create a new connector, name it `Versabot`, and paste `https://www.versabot.co/api/growth/v2/mcp`.
3. Choose OAuth as the authentication method and sign in to Versabot.

Menu names in ChatGPT change from time to time. If you can't find these options, search ChatGPT's help for "developer mode".

### Claude Code

Add the server on its own:

```bash
claude mcp add --transport http versabot https://www.versabot.co/api/growth/v2/mcp
```

Then run `/mcp` in a Claude Code session, pick `versabot` and sign in. You can also sign in from your shell with `claude mcp login versabot`.

Or install the plugin (in `plugins/versabot`), which adds the Claude connector URL and a Versabot skill. In a Claude Code session:

```
/plugin marketplace add tcmartin/versabot-agents
/plugin install versabot@versabot-agents
```

### Codex

```bash
codex mcp add versabot --url https://www.versabot.co/api/growth/v2/mcp
codex mcp login versabot
```

This repository also includes a Codex plugin (`.codex-plugin/plugin.json`) with the same server and skill.

### Cursor

[Add Versabot to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=versabot&config=eyJ1cmwiOiJodHRwczovL3d3dy52ZXJzYWJvdC5jby9hcGkvZ3Jvd3RoL3YyL21jcCJ9)

Or add it to `~/.cursor/mcp.json` yourself:

```json
{ "mcpServers": { "versabot": { "url": "https://www.versabot.co/api/growth/v2/mcp" } } }
```

Cursor runs the sign-in the first time you use a Versabot tool.

### VS Code

[Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522versabot%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%2F%2Fwww.versabot.co%2Fapi%2Fgrowth%2Fv2%2Fmcp%2522%257D)

Or add it to `.vscode/mcp.json` or your user settings:

```json
{ "servers": { "versabot": { "type": "http", "url": "https://www.versabot.co/api/growth/v2/mcp" } } }
```

### Gemini CLI

```bash
gemini extensions install https://github.com/tcmartin/versabot-agents
```

Start Gemini CLI and run `/mcp auth versabot` to sign in.

### Cline

Cline can set this up for you. Point it at this repository and it will follow [llms-install.md](llms-install.md). To do it by hand, open **MCP Servers > Configure > Remote Servers** in Cline, name the server `versabot`, paste the server URL and pick **Streamable HTTP**.

### Any other MCP client

Use the server URL above with the Streamable HTTP transport. Clients that support MCP OAuth find the sign-in details on their own.

## What the connector can do

- About 70 direct tools, plus `find_tools` and `call_tool`, which search and run the rest of your Versabot capabilities with your role and permissions.
- Named tools for common work: `get_todays_moves`, `get_revenue_by_source`, `get_funnel_report`, `list_customer_profiles`, `list_pending_approvals`, `draft_social_post`, `schedule_social_post`, `build_page`, `propose_page_edit` and `start_ab_test`.
- Your AI app does the thinking. Connector calls don't run Versabot's AI models and don't use Versabot AI credits. Paid actions such as media, phone calls, sends and ad spend cost the usual amount.

## Approvals

Publishing, sending and spending follow the permissions of your connection and the approval settings you choose in Versabot. Anything those settings hold stays a draft until a person approves it. The connector never sees your passwords or connected-account credentials. Agencies can limit a connection to specific clients.

## Try asking

1. "What should I work on today in Versabot?"
2. "Which lead sources brought in the most revenue for Acme Plumbing last month?"
3. "Draft three LinkedIn posts about our spring tune-up offer and put them in the approval queue."
4. "Build a one-page landing page for our free roof inspection offer."
5. "What's waiting for my approval?"

## What's in this repository

| Path | Used by |
| --- | --- |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` | Claude Code plugin and marketplace, Claude plugin directory |
| `.mcp.json` | Claude Code and Codex plugins |
| `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json` | Codex plugin and marketplace |
| `.cursor-plugin/plugin.json`, `mcp.json` | Cursor plugin |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension |
| `skills/versabot/SKILL.md` | The Versabot skill for Claude, Codex and Cursor |
| `llms-install.md` | Setup steps for Cline and other agents |
| `assets/` | Logos (400x400 and 512x512) |

## Links

- Website: https://www.versabot.co
- MCP docs: https://www.versabot.co/mcp-server
- Pricing: https://www.versabot.co/pricing
- Privacy policy: https://www.versabot.co/privacy
- Terms: https://www.versabot.co/terms
- Support: contact@versabot.co

## License

The files in this repository are under the [MIT License](LICENSE). Versabot itself is a hosted service covered by its [terms](https://www.versabot.co/terms).
