# Architecture

DRADIS uses an **agno Team** design (`coordinate` mode): a DRADIS leader agent orchestrates a team of specialist member agents. When the user sends a message the leader decides which members to invoke, runs them **in parallel**, and synthesises their responses into a single reply. If no sub-agents are enabled, DRADIS falls back to a single-agent path with no overhead.

## Fallback model (v2.5.0 — improved in v2.7.0, v2.8.3–2.8.4)

Each agent (DRADIS, Web Search, Weather, Google Calendar, Gmail) supports an independent fallback provider and model. When an API call fails, DRADIS:

1. Detects the failure — agno never re-raises model errors; instead it sets `response.status = "ERROR"` and puts the error message in `response.content`. DRADIS checks both `status == "ERROR"` and empty content to catch all failure modes (rate limits, provider errors, context-window exceeded, etc.)
2. Sends a Telegram warning: *"⚠️ Primary model failed — replied via fallback ✅"* if the fallback succeeds
3. Rebuilds the executor (and any sub-agents) using the fallback settings and retries
4. If the fallback also fails, sends a final `❌ Both primary and fallback models failed` Telegram notification with both model names

The logic is centralised in the `_run_with_fallback()` helper, shared by both `handle_message` and `run_scheduled_task`.

Fallback settings are configured from the Web UI. Leaving the fallback model blank disables the feature for that agent.

## Telegram API error notifications (v2.5.0)

All API call failures send a Telegram notification:

- **Primary model failure**: if the primary model returns an error or empty response, a warning is sent before the fallback retry (or the error is surfaced directly if no fallback is configured).
- **Fallback model failure**: a separate ❌ notification is sent if the fallback also fails.
- **Scheduled task failures**: the same logic applies during cron-scheduled task execution.
- **Monitor failures**: `run_scheduled_monitor` catches all runner exceptions and sends a `❌ Monitor failed: ExceptionClass` Telegram notification; a full Python traceback is also printed to HA logs.

## Tool call limit (v2.4.0)

Each sub-agent is created with a `tool_call_limit` to prevent runaway tool-use loops: **4** for Gmail and Google Calendar (which may need multiple sequential tool calls for complex tasks such as search-then-send or fetch-then-delete), **2** for Weather and Web Search (single-tool agents). The limit is enforced by agno's `Agent.tool_call_limit` parameter and caps the worst-case LLM calls per sub-agent regardless of model behaviour.

**Routing** is driven by each member's tool docstrings — the team leader LLM decides which members to invoke based on the user message and the tool descriptions. No keyword matching or hidden text is injected.

**Additional instructions**: each member applies its own per-agent `*_instructions` setting from the Web UI, appended to the member's system prompt at runtime.

**Extensibility**: adding a new member requires creating a new `create_X_agent(settings)` factory file and registering it in `_build_members()` in `main.py`. No changes to message handling, metrics, or token tracking are needed.

## Source layout

| File | Responsibility |
|------|---------------|
| `main.py` | Telegram bot, message handlers, cron scheduler, OAuth flows, team assembly |
| `agent_core.py` | `create_agent()`, `create_team()`, provider helpers, token tracking |
| `agents/web_search.py` | Web Search member agent — `create_web_search_agent()` |
| `agents/weather.py` | Weather member agent — `fetch_weather()` + `create_weather_agent()` |
| `agents/gmail.py` | Gmail member agent — `create_gmail_agent()` + OAuth token management |
| `agents/gcal.py` | Google Calendar member agent — `create_gcal_agent()` + OAuth token management |
| `agents/gtasks.py` | Google Tasks member agent — `create_gtasks_agent()` + OAuth token management |
| `agents/thunderstorm_monitor.py` | Thunderstorm risk monitor — LLM-free, fetches Open-Meteo instability data, computes risk score in Python |
| `agents/rain_monitor.py` | Rain alert monitor — LLM-free, fetches 15-min precipitation data from Open-Meteo, silent when no rain |\
| `agents/lightning_live_monitor.py` | Lightning live monitor — LLM-free, persistent MQTT listener on Blitzortung; `LightningLiveMonitor` + `LiveMonitorManager` singleton |
