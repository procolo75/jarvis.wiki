
## [2.12.0] - 2026-05-02
- **Fix — web search routing**: split the single `web_search` agent into two focused agents: `web_search` (Tavily, query-based) and `web_reader` (Jina Reader, URL-based). Previously, a single agent held both tools and the LLM frequently called `read_url` for plain questions, causing timeouts. Each agent now has a single tool with an unambiguous purpose, and the DRADIS team leader receives explicit routing rules: URLs go to `web_reader`, questions go to `web_search`. `JinaReaderTools` from agno replaced by a direct `httpx` call with URL validation. `web_reader` is activated automatically alongside `web_search` when `ws_enabled = true`; it requires no API key (Jina Reader free tier).

## [2.11.0] - 2026-05-02
- **Feature — URL content fetch**: the web_search agent now provides a `read_url` tool (Agno `JinaReaderTools`) alongside the existing `search_web`. When the user provides a specific URL, the agent fetches and returns the page content as markdown (max 8 000 chars). No API key required; no extra dependencies (Jina Reader API uses `httpx` already in `requirements.txt`). The `open_url` stub has been removed and the agent system prompt updated to reflect both tools.

## [2.10.4] - 2026-05-02

- **Fix — GCal token expired silent failure**: `_get_gcal_creds()` now sends a Telegram notification when the Google Calendar OAuth token is revoked or expired, matching the behaviour already present in Gmail and Google Tasks agents.
- **Fix — handle_message no-fallback error not notified**: when the primary model fails and no fallback model is configured, `handle_message` now sends a Telegram error notification in addition to the in-chat reply, aligning with the scheduled task behaviour.

## [2.10.3] - 2026-04-29

- **Fix — monitor/task CRON crash (root cause)**: APScheduler's `AsyncIOExecutor` can resolve to a wrong event loop on Python 3.11, causing async CRON jobs to fail silently while manual triggers (which use `asyncio.create_task`) work fine. Fixed with sync wrappers `_cron_monitor` / `_cron_task` that call `asyncio.run_coroutine_threadsafe(coro, _main_loop)` using the exact loop captured at startup via `asyncio.get_running_loop()`.
- **Fix — CRON error log blank**: exception log now shows `ExceptionClass: message` (type always visible even when `str(e)` is empty) plus a full Python traceback in HA logs.
- **Fix — monitor HTTP timeout**: httpx timeout raised from 10 s to 30 s in both monitor runners.

## [2.10.0] - 2026-04-29

- **Feature — Rain alert monitor**: new `rain` monitor type that fetches 15-minute precipitation data from Open-Meteo for a configurable location and time window. Silent when no rain is expected; sends a slot-by-slot Telegram report when rain is forecast. No LLM, no token cost.
- **Web UI — Rain alert monitor type**: the monitor type dropdown shows "🌧️ Rain alert"; selecting it shows "Hours ahead" and hides "Forecast days", and vice versa.

## [2.9.3] - 2026-04-29

- **Fix — `/todo` crash with null optional parameters**: optional `str` parameters in all 5 Google Tasks tool functions changed to `str | None` so Agno's schema validator accepts `null` from the LLM without raising a validation error.

## [2.9.2] - 2026-04-29

- **Refactor — sidebar agent cleanup**: `renderSidebarAgents()` now removes only dynamically-injected items (identified by `data-agent-id`) instead of trimming to a hardcoded count.

## [2.9.1] - 2026-04-29

- **Fix — Google Tasks tab disappears from sidebar**: `renderSidebarAgents()` trimmed the sidebar to the first 5 fixed items, removing the Google Tasks tab (6th). Fixed.
