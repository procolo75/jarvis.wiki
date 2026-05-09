# Persistent Data

All persistent data is stored in the Supervisor `/data/` folder, which survives restarts and app updates.

| File | Content |
|------|---------|
| `/data/options.json` | App configuration managed by HA (API keys, etc.) |
| `/data/dradis_settings.json` | Runtime settings edited from the Web UI |
| `/data/agents.json` | Custom sub-agent configuration (managed from Web UI) |
| `/data/tasks.json` | Scheduled task configuration (managed from Web UI) |
| `/data/monitors.json` | Scheduled monitor configuration (managed from Web UI) |
| `/data/live_monitors.json` | Live monitor configuration (managed from Web UI) |
| `/data/google_calendar_token.json` | Google Calendar OAuth2 token (auto-refreshed) |
| `/data/google_gmail_token.json` | Gmail OAuth2 token (auto-refreshed) |
| `/data/google_tasks_token.json` | Google Tasks OAuth2 token (auto-refreshed) |
| `/data/dradis_token_stats.json` | Cumulative token usage counters (input/output per agent, persisted across restarts) |

---

## Conversation History

When **Conversation history** is enabled, the last N exchanges (configurable via **Conversation history depth**) are prepended to each request as context. This buffer is in-memory and resets on restart.

To give DRADIS persistent knowledge about the user (name, preferences, language, etc.), add it directly to the **Agent instructions** field in the Web UI Settings tab.

---

## Agent Label

Every DRADIS response includes an italic footer indicating which agent(s) processed the request:

- `🤖 DRADIS` — standard reply
- `🤖 DRADIS · Web Search` — reply involved the web search sub-agent
- `🤖 DRADIS · Weather` — reply involved the weather sub-agent
- `🤖 DRADIS · Google Calendar` — reply involved the Google Calendar sub-agent
- `🤖 DRADIS · Gmail` — reply involved the Gmail sub-agent
- `🤖 DRADIS · Google Tasks` — reply involved the Google Tasks sub-agent
- Multiple labels are combined, e.g. `🤖 DRADIS · Web Search · Weather`
- For scheduled tasks the task name is appended: `🤖 DRADIS · <task name>`
