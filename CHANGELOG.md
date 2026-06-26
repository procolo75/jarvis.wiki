
## [2.26.0] - 2026-06-26
- **Feat — Lightning Monitor: single location-level threat state machine**: replaces the per-DBSCAN-cell zone alerts that split one storm front into several "Storm detected — Undetermined" messages with jumping distance/direction and clear↔approaching flapping. All activity is now reduced to the nearest-cell distance, tracked as a 30-min series driving trend/velocity/ETA. One state machine per monitor sends 🟡 WATCH → 🔴 WARNING → ✅ CLEAR: alerts only on level change (+10-min periodic in WARNING), WARNING needs a confirmed approach (≥2 approaching polls, ≥3 strikes, close/short-ETA), CLEAR needs 25 min of silence — both with hysteresis. No more "Undetermined". State advances only on a confirmed Telegram send.

## [2.25.1] - 2026-06-23
- **Fix — Lightning Monitor: "storm cleared" / "still approaching" without the initial alert**: zone labels emitted raw `<15 km` / `>50 km`, which Telegram's HTML parser rejected (`can't parse entities`), silently dropping the initial and zone-change alerts. Plus `send_telegram` swallowed the error and returned `None`, so the monitor still flipped `initial_alert_sent` and later fired the all-clear with no prior warning. Fixed: labels now use `&lt;`/`&gt;` entities, and alert flags are promoted only on a confirmed send (retried otherwise).

## [2.25.0] - 2026-06-19
- **Feat — Weather Charts monitor**: new `📊 Weather Charts (Open-Meteo)` scheduled monitor. Fetches hourly forecasts for up to 5 NWP models (ECMWF IFS, ICON EU, MF ARPEGE, GFS Global, ItaliaMeteo ARPAE) and sends one PNG chart per selected variable as separate Telegram photos. 11 variables supported. No LLM, no API key required.

## [2.17.11] - 2026-05-15
- **Fix — cron day-of-week**: APScheduler usa 0=Lun…6=Dom (non 0=Dom come Unix cron). Descrizione corretta in Tasks e Monitors. Aggiunto blocco `<details>` cron mancante nel pannello Monitor.

## [2.17.10] - 2026-05-15
- **Refactor — Seismic Live Monitor: removed SQLite**: all event tracking is now in-memory (`_seen` dict). No disk DB, no `seismic.db`.
- **UI — MQTT sidebar icon**: replaced nav-dot with 📡 emoji.
- **UI — Nav dots**: increased to 12 px; red when inactive.

## [2.17.9] - 2026-05-15
- **Fix — Telegram /monitors: seismic live monitors** now show configured areas instead of "(Rome)".
- **Fix — Web UI**: seismic live monitor icon changed from ⚡ to 🌍.
- **Feature — Seismic Scheduled Monitor**: statistical report (histogram by magnitude and depth, no per-event list).

## [2.17.8] - 2026-05-15
- **Fix — Seismic Live Monitor**: event time now parsed from RSS `<title>`, not `pubDate`.
- **Feature — Seismic Live Monitor**: quiet hours (`quiet_start` / `quiet_end`) — alerts queued during silence, flushed on exit.

## [2.17.7] - 2026-05-15
- **Feature — Seismic Scheduled Monitor**: new monitor type `seismic` backed by INGV GOSSIP JSON API. Configurable area and time range. Histogram report (magnitude + depth). No LLM.

## [2.17.6] - 2026-05-15
- **Feature — Seismic Live Monitor**: polls INGV GOSSIP RSS every 60 s. Alerts on new events and Automatico → Rivisto promotions. Maps link included. Web UI: area checkboxes, location/radius hidden.

## [2.16.0] - 2026-05-12
- **Removed — Token tracking & metrics**: completely removed all token counting infrastructure, Telegram commands `/tokens` and `/tokens_reset`, and all "Show metrics" toggles from the Web UI. Simplifies the codebase and eliminates unnecessary overhead.
- **HA Monitors — MQTT integration**: updated prerequisites from `mqtt_statestream` to `mqtt_discoverystream_alt` (HACS). Full setup guide updated on the Wiki.

## [2.12.1] - 2026-05-02
- **Fix — version bump**: increment to allow HA update detection after the in-place v2.12.0 refactor (read_url tool, Tools panel in Web UI).

## [2.12.0] - 2026-05-02
- **Fix — web search routing + URL Fetch tool**: `web_search` simplified to Tavily-only (removed `JinaReaderTools`). URL reading is now a direct tool (`read_url`) of the DRADIS team leader — no extra LLM sub-agent, no extra token cost. DRADIS calls `read_url` directly when the user provides a URL and analyses the result with its own model. Controlled via a new `read_url_enabled` setting (Tools panel in the Web UI). Routing rules injected into the team leader system prompt: URL present → call `read_url`; question without URL → delegate to `web_search`.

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
