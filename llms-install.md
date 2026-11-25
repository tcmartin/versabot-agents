# Installing the Versabot MCP server in Cline

Versabot is a hosted (remote) MCP server. There is nothing to download, build or run locally.

- Server name: `versabot`
- URL: `https://www.versabot.co/api/growth/v2/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth. No API key is needed.

## Steps

1. Open Cline's MCP settings file (`cline_mcp_settings.json`). You can reach it from the MCP Servers icon in the Cline panel: **Configure > Configure MCP Servers**.
2. Add this entry inside `mcpServers`. Keep any servers that are already there.

   ```json
   {
     "mcpServers": {
       "versabot": {
         "type": "streamableHttp",
         "url": "https://www.versabot.co/api/growth/v2/mcp",
         "disabled": false,
         "autoApprove": []
       }
     }
   }
   ```

   Set `"type": "streamableHttp"` exactly as shown. Without it, Cline uses the older SSE transport, which this server doesn't use.
3. Save the file. Cline connects to the server.
4. The server answers a first request with `401` and OAuth details. When Cline offers to sign in, the user clicks it, signs in to Versabot in the browser, picks a workspace and permissions, and returns to Cline.
5. Check that the server shows as connected and that tools such as `get_todays_moves` appear in its tool list.

## If Cline doesn't offer a sign-in

Some Cline versions only support a fixed header for remote servers. In that case:

1. Ask the user to create a scoped `vbt_` token in Versabot settings. Don't ask them to paste it into the chat.
2. Have the user add it to the same entry in `cline_mcp_settings.json`:

   ```json
   "headers": {
     "Authorization": "Bearer <the vbt_ token>"
   }
   ```

3. Save the file and check that the tools appear.

## After setup

- Start with `get_todays_moves`.
- Prefer the named tools (`get_revenue_by_source`, `get_funnel_report`, `list_customer_profiles`, `list_pending_approvals`, `draft_social_post`, `schedule_social_post`, `build_page`, `propose_page_edit`, `start_ab_test`). Use `find_tools` and `call_tool` only when none of them fits.
- Publishing, sending and spending follow the connection's permissions and the approval settings chosen in Versabot. Leave `autoApprove` empty unless the user asks otherwise.

Docs: https://www.versabot.co/mcp-server
