# Telegram Commands

Type `/` in Telegram to see the full command list with descriptions.

| Command | Description |
|---------|-------------|
| `/info` | Show status and configuration of all agents (provider, model, metrics, history, sub-agents) |
| `/menu` | List all available commands |
| `/tasks` | List all enabled tasks as Telegram inline buttons. Tap a button to run the task immediately — DRADIS confirms launch and delivers the result to Telegram. |
| `/monitors` | List all enabled monitors as Telegram inline buttons. Tap a button to run the monitor immediately — result is delivered to Telegram within seconds. |
| `/tokens` | Show token usage per agent (DRADIS, Weather, Web Search, Calendar, Gmail, Google Tasks), broken down by model actually used — primary and fallback tracked separately. Each model shows Input, Output, Cache read, Cache write, Total. Also displays date of last reset. |
| `/tokens_reset` | Reset all token counters to zero and record the reset timestamp |
| `/gcalauth` | Start Google Calendar OAuth2 authorization. Send without arguments to use the automatic redirect flow; send `/gcalauth <url>` to manually paste the redirect URL (fallback for HA on a separate device). |
| `/gmailauth` | Start Gmail OAuth2 authorization. Same flow as `/gcalauth` but authorizes Gmail read and send scopes. Send `/gmailauth <url>` as fallback if the automatic redirect fails. |
| `/gtasksauth` | Start Google Tasks OAuth2 authorization. Same flow as `/gcalauth`. Send `/gtasksauth <url>` as fallback if the automatic redirect fails. |
| `/todo` | List all open Google Tasks. Shortcut that calls the Tasks sub-agent directly without going through the DRADIS team routing. |
