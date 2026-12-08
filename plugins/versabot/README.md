# Versabot plugin for Claude

<img src=".claude-plugin/icon.png" alt="Versabot logo" width="96" height="96">

Run your small-business marketing from Claude. Versabot is a marketing workspace for small businesses and the agencies that serve them. With this plugin, Claude can check leads and revenue by source, see today's suggested moves, look up CRM contacts, draft Facebook Page and Instagram posts, build and edit landing pages, start A/B tests and draft client reports.

The plugin has two parts:

- A connection to Versabot's hosted server at `https://www.versabot.co/api/growth/v2/mcp/directory` (Streamable HTTP, OAuth sign-in, no API key).
- A short skill that tells Claude which Versabot tool fits a request and how approvals work.

You need a Versabot account. Sign-up is free at https://www.versabot.co. When Claude first uses a Versabot tool, you sign in and pick the workspace and clients Claude can use.

## What the tools can read and change

- **Read:** leads, CRM contacts, revenue and traffic sources, funnels, customer profiles, reports, runs, schedules and competitor watches in the workspace you picked.
- **Save:** drafts of Facebook Page and Instagram posts, landing pages and page edits, CRM contacts, A/B tests, cold email campaign drafts and client report drafts.
- **Send or publish:** nothing goes out straight from Claude. Posts, emails, ads and other work that publishes, sends or spends wait in Versabot until a person approves them there. Versabot's automatic approval settings don't apply to work started from this connection.
- **Delete or end:** delete files from an app project, delete a partner app, disconnect GitHub or a partner connection, reject waiting items, cancel runs, pause schedules and email campaigns, and turn on the emergency stop.
- **Change access:** rotate a partner app's secret (the old one stops working) and change an agency join link.

Tools that delete, end or change access are marked as destructive, so Claude can ask before running them. This connection makes no phone calls, records no meetings and doesn't drive a browser.

## Data handling

- **What it reads and stores:** the plugin works with your Versabot account. Depending on what you ask, it reads and saves business data there, including contact and lead details such as names, email addresses and phone numbers.
- **Where data goes:** only to Versabot, through the connector above. The skill doesn't send data to any other service.
- **How long it's kept:** data you save through Claude stays in your Versabot account until you delete it or ask us to. To have it deleted, email contact@versabot.co or see https://www.versabot.co/support.
- **Who it's for:** businesses. It isn't meant for anyone under 18.

## Install in Claude Code

```
/plugin marketplace add tcmartin/versabot-agents
/plugin install versabot@versabot-agents
```

Then run `/mcp`, pick `versabot` and sign in.

## Links

- Setup guide: https://www.versabot.co/mcp-server
- Privacy policy: https://www.versabot.co/privacy
- Terms: https://www.versabot.co/terms
- Support: contact@versabot.co

## License

The files in this folder are under the MIT License. Versabot itself is a hosted service covered by its terms.
