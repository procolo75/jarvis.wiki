# Web UI

After startup, the app exposes a web panel accessible directly from the Home Assistant sidebar (via HA Ingress — no external port required).

The UI uses a **vertical left sidebar** with six collapsible sections: **Settings**, **Agents**, **Tools**, **Tasks**, **Scheduled Monitors**, and **Live Monitors**. All sections except Settings are collapsed by default — click any header to expand it.

---

## Settings → DRADIS

Lets you edit all non-sensitive DRADIS settings at runtime without restarting the app. Changes are saved to `/data/dradis_settings.json` and take effect immediately on the next message.

| Field | Default | Description |
|-------|---------|-------------|
| Provider | `openrouter` | LLM provider: OpenRouter, OpenAI, GitHub Models, Gemini, or Groq. Select the provider whose API key is configured in the Configuration tab. |
| Model | *(see below)* | Model for the selected provider. Click 🔄 to fetch the available list, then ⚡ to speed-test all models in parallel (measures tok/s) and keep the top 5 sorted fastest first. Changing the provider clears the model list. |
| Fallback Provider | *(blank)* | Provider to use when the primary model call fails. Leave blank to use the same provider as the primary. |
| Fallback Model | *(blank)* | Model to retry with on API error. Leave blank to disable fallback. Click 🔄 to load models for the fallback provider, ⚡ to speed-test. |
| Agent instructions | `You are DRADIS, a versatile AI assistant.` | System prompt — defines the agent's role, behaviour, and any persistent facts about the user (name, preferences, language, etc.). |
| Startup message | `✅ DRADIS online and ready.` | Telegram message sent when the app starts. |
| Conversation history | `true` | Prepend the last N exchanges as context to each request. |
| Show metrics | `false` | Send token usage and response time after each reply. |
| Conversation history depth | `2` | Number of past exchanges kept in context (resets on restart). |
| Timezone for scheduled tasks | `UTC` | Timezone used to interpret all cron expressions. Select from the dropdown (covers Europe, Americas, Asia, Africa, Pacific). Changes take effect on next save — no restart required. |

**Model selection by provider:**

| Provider | How models are loaded |
|----------|-----------------------|
| OpenRouter | 🔄 fetches free ≥30B tool-calling models from the API; ⚡ speed-tests them in parallel; top 5 fastest are kept |
| OpenAI | 🔄 fetches GPT-4o, GPT-4o Mini, GPT-4 Turbo, and other tool-capable models from the API |
| GitHub Models | Fixed preset: GPT-4o, GPT-4o Mini, Phi 3.5 MoE, Phi 3.5 Mini, Llama 3.1 70B, Llama 3.1 8B, Mistral Nemo, Mistral Large |
| Gemini | Fixed preset: Gemini 2.0 Flash, 2.0 Flash Lite, 2.5 Pro Preview, 1.5 Pro, 1.5 Flash, 1.5 Flash 8B |
| Groq | 🔄 fetches LLM models from the API (Whisper models excluded) |

---

## Agents → Web Search

Configure the built-in Web Search sub-agent. A green dot in the sidebar indicates the agent is active.

When enabled, DRADIS delegates web queries to `web_search`, which calls [Tavily](https://tavily.com) and synthesises up to 5 results into a clear answer. Requires `tavily_api_key` in the Configuration tab.

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | `false` | Activate web search delegation. Requires `tavily_api_key`. |
| Test connection | — | Sends a test query to Tavily and reports the result inline. |
| LLM Provider | `openrouter` | Provider for the synthesis LLM (independent from DRADIS). |
| Model | — | Model used to synthesise search results. Click 🔄 to load, ⚡ to speed-test. |
| Fallback Provider | *(blank)* | Provider to use if the primary model call fails. |
| Fallback Model | *(blank)* | Model to retry with on API error. Leave blank to disable fallback. |
| Additional instructions | — | Optional extra instructions appended to the agent's system prompt. |
| Show metrics | `false` | Send a separate 🔍 metrics message after each web search (tokens, latency, model). |

---

## Tools → URL Fetch

Enable the `read_url` tool to let DRADIS fetch the content of any URL you provide. Found in the **Tools** section of the sidebar.

When enabled, DRADIS calls `read_url` directly — no extra sub-agent, no extra LLM call. The page content (max 8 000 characters) is fetched via [Jina Reader](https://jina.ai/reader/) (free, no API key required) and passed to DRADIS, which analyses it with its own model.

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | `false` | Activate the URL Fetch tool. No API key required. |

---

## Agents → Weather

Configure the built-in Weather sub-agent, powered by [Open-Meteo](https://open-meteo.com) (free, no API key required). A green dot in the sidebar indicates the agent is active.

When enabled, DRADIS automatically calls `get_weather` when the user asks about current weather, forecasts, temperature, rain, wind, or UV index — in any language. The tool fetches current conditions and up to 16 days of forecast; a synthesis LLM formats the data into a clear response.

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | `false` | Activate weather lookup delegation. No API key required. |
| Test connection | — | Pings Open-Meteo and reports the current temperature in Rome as a sanity check. |
| LLM Provider | `openrouter` | Provider for the synthesis LLM (independent from DRADIS). |
| Model | — | Model used to synthesise weather data. Click 🔄 to load, ⚡ to speed-test. |
| Fallback Provider | *(blank)* | Provider to use if the primary model call fails. |
| Fallback Model | *(blank)* | Model to retry with on API error. Leave blank to disable fallback. |
| Additional instructions | — | Optional extra instructions appended to the synthesis agent's system prompt. |
| Show metrics | `false` | Send a separate 🌤 metrics message after each weather lookup (tokens, latency, model). |

### Weather variables fetched

| Resolution | Variables |
|---|---|
| **Current** | temperature, humidity, precipitation, wind speed & gusts, weather code, cloud cover |
| **Hourly** | temperature, humidity, dew point, precipitation probability, precipitation, showers, weather code, wind speed & gusts, cloud cover — summarised by time band (night/morning/afternoon/evening) |
| **Daily** | temp max/min, precipitation sum, weather code, wind speed & gusts max, precipitation probability max |

> **Thunderstorm risk** is handled by the dedicated **Thunderstorm risk monitor** (Monitors section) — it fetches CAPE, Lifted Index, CIN, and other convective variables from Open-Meteo and computes a risk score entirely in Python, with no LLM call and no token cost.

### Team routing

DRADIS injects explicit routing rules into the team leader system prompt:

- **URL detected** (message contains `http://` or `https://`) → DRADIS calls `read_url` directly (if enabled)
- **Question / query** (no URL) → delegated to **web_search** (if enabled)
- **Weather / meteorological topic** → delegated exclusively to **Weather** (never to web_search)

These rules are injected automatically based on which members and tools are active — no configuration required.

---

## Agents → Voice

Configure voice message transcription, powered by [Groq Whisper](https://console.groq.com). When enabled, DRADIS accepts Telegram voice messages (OGG audio), transcribes them using the Groq Whisper API, and passes the transcribed text to the main agent as if the user had typed it. A green dot in the sidebar indicates the agent is active. **Requires `groq_api_key`** in the Configuration tab — the Enabled toggle is disabled automatically when the key is missing.

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | `false` | Activate voice transcription. Requires `groq_api_key` in the Configuration tab. |
| Test connection | — | Verifies the Groq API key can reach the Whisper models endpoint. |
| Whisper Model | `whisper-large-v3-turbo` | Groq Whisper model for transcription. Click 🔄 to fetch available Whisper models. |
| Language | `it` | ISO 639-1 language code for transcription (e.g. `en`, `fr`, `de`). |
| Send transcription | `true` | Echo the transcribed text to Telegram as `🎙️ <text>` before the agent replies. |
| Show metrics | `false` | Send a separate 🎙️ metrics message with transcription latency and model name. |

---

## Agents → Google Calendar

Connect DRADIS to your primary Google Calendar. When enabled, the agent automatically calls the appropriate calendar tool when the user asks about their schedule or wants to manage events. **Requires `google_client_id` and `google_client_secret`** in the Configuration tab.

Three tools are available:

| Tool | Description |
|------|-------------|
| `get_calendar_events` | Fetches events for the next N days (default: 7). Returns each event with its ID so it can be referenced for deletion. |
| `create_calendar_event` | Creates a new event with title, start/end datetime (ISO 8601 with timezone), and an optional description. If the user does not specify a duration, defaults to 1 hour. |
| `delete_calendar_event` | Deletes an event by ID. DRADIS always calls `get_calendar_events` first to retrieve the ID before deleting. |

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | `false` | Activate calendar access. The toggle is disabled when credentials are not configured. |
| Authentication status | — | Shows whether the OAuth2 token is present. If not authenticated, send `/gcalauth` to the bot and follow the steps. |
| LLM Provider | `openrouter` | Provider for the calendar formatting sub-agent (independent from DRADIS). |
| Model | — | Model for the sub-agent. Click 🔄 to load, ⚡ to speed-test. |
| Fallback Provider | *(blank)* | Provider to use if the primary model call fails. |
| Fallback Model | *(blank)* | Model to retry with on API error. Leave blank to disable fallback. |
| Additional instructions | — | Optional extra instructions appended to the calendar sub-agent's system prompt. |
| Show metrics | `false` | Send a separate 📅 metrics message after each calendar operation (tokens, latency, model). |

---

## Agents → Gmail

Connect DRADIS to your Gmail inbox. When enabled, the agent can read emails and send messages on your behalf. **Requires `google_client_id` and `google_client_secret`** in the Configuration tab (same credential as Google Calendar).

Four tools are available:

| Tool | Description |
|------|-------------|
| `get_emails` | Fetches the latest N emails from the inbox (default: 10). Returns sender, subject, date, and a short snippet. |
| `get_unread_emails` | Fetches unread emails only. |
| `search_emails` | Searches Gmail using any query supported by the Gmail search bar (e.g. `from:boss@example.com`, `subject:invoice`). |
| `send_email` | Sends a plain-text email. DRADIS always confirms recipient and subject before sending if they are not specified. |

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | `false` | Activate Gmail access. The toggle is disabled when credentials are not configured. |
| Authentication status | — | Shows whether the Gmail OAuth2 token is present. If not authenticated, send `/gmailauth` to the bot and follow the steps. |
| LLM Provider | `openrouter` | Provider for the email formatting sub-agent (independent from DRADIS). |
| Model | — | Model for the sub-agent. Click 🔄 to load, ⚡ to speed-test. |
| Fallback Provider | *(blank)* | Provider to use if the primary model call fails. |
| Fallback Model | *(blank)* | Model to retry with on API error. Leave blank to disable fallback. |
| Additional instructions | — | Optional extra instructions appended to the Gmail sub-agent's system prompt. |
| Show metrics | `false` | Send a separate 📧 metrics message after each Gmail operation (tokens, latency, model). |

---

## Agents → Google Tasks

Connect DRADIS to your Google Tasks. When enabled, the agent manages your to-do lists via natural language in Telegram. **Requires `google_client_id` and `google_client_secret`** in the Configuration tab (same credential as Calendar and Gmail).

Five tools are available:

| Tool | Description |
|------|-------------|
| `list_tasks` | Fetches all open tasks in the specified list (default: `@default`). Returns each task with its ID in brackets. |
| `create_task` | Creates a new task with a title, optional notes, and an optional due date (YYYY-MM-DD). |
| `complete_task` | Marks a task as completed by ID. DRADIS calls `list_tasks` first to retrieve the ID. |
| `delete_task` | Permanently deletes a task by ID. DRADIS calls `list_tasks` first to retrieve the ID. |
| `update_task` | Renames a task or updates its notes by ID. DRADIS calls `list_tasks` first to retrieve the ID. |

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | `false` | Activate Google Tasks access. The toggle is disabled when credentials are not configured. |
| Authentication status | — | Shows whether the OAuth2 token is present. If not authenticated, send `/gtasksauth` to the bot and follow the steps. |
| LLM Provider | `openrouter` | Provider for the tasks sub-agent (independent from DRADIS). |
| Model | — | Model for the sub-agent. Click 🔄 to load, ⚡ to speed-test. |
| Fallback Provider | *(blank)* | Provider to use if the primary model call fails. |
| Fallback Model | *(blank)* | Model to retry with on API error. Leave blank to disable fallback. |
| Additional instructions | — | Optional extra instructions appended to the Google Tasks sub-agent's system prompt. |
| Show metrics | `false` | Send a separate 📝 metrics message after each Tasks operation (tokens, latency, model). |

Use `/todo` as a shortcut to list all open tasks without going through the full DRADIS team routing.

---

## Scheduled Monitors

Create LLM-free scheduled monitors that fetch data from external APIs and compute results entirely in Python. Monitors run on a cron schedule and deliver results to your Telegram chat. No model is invoked — output is deterministic and costs no tokens. Monitors are stored in `/data/monitors.json`.

Click `+` in the Monitors sidebar header to create a new monitor. Each monitor has:

| Field | Description |
|-------|-------------|
| Name | Display name shown in the sidebar. |
| Enabled | Toggle — a green dot in the sidebar shows the monitor is active. |
| Monitor type | Type of data source: **⛈️ Thunderstorm risk** or **🌧️ Rain alert** (both Open-Meteo, no API key required). |
| Response language | Language of the Telegram report: 🇮🇹 **Italiano** (default) or 🇬🇧 **English**. |
| Location | City name or geographic description (e.g. *Bacoli*, *Naples*, *Rome*). Resolved to coordinates via Open-Meteo geocoding. A live hint shows the resolved name and coordinates as you type. |
| Forecast days | *(Thunderstorm only)* Number of days to fetch (1–7, default 2). |
| Hours ahead | *(Rain alert only)* How many hours ahead to check for rain (1–24, default 2). |
| Schedule preset | Dropdown of common schedules. |
| Cron expression | Raw 5-part cron with live validation and next-fire preview. |

### Thunderstorm risk monitor

Fetches atmospheric instability data from [Open-Meteo](https://open-meteo.com) (free, no API key required) and computes a risk score for each time band of each forecast day. No LLM is used — all computation happens in Python.

**Variables fetched (hourly):** CAPE, Lifted Index, Convective Inhibition (CIN), Wind Gusts, Precipitation Probability.

**Risk score formula (0–10):**

| Component | Weight | Rationale |
|---|---|---|
| CAPE (normalised to 3000 J/kg) | 35% | Primary energy driver |
| Lifted Index (mapped from +4 to -8 K) | 30% | Atmospheric instability indicator |
| Precipitation probability | 15% | Proxy for moisture and trigger |
| Wind gusts (normalised to 100 km/h) | 10% | Convective intensity indicator |
| CIN inverted (normalised to 200 J/kg) | 10% | High CIN suppresses storms |

**Risk levels:**

| Score | Level |
|---|---|
| 0.0 – 2.5 | 🟢 LOW |
| 2.5 – 5.0 | 🟡 MODERATE |
| 5.0 – 7.5 | 🟠 HIGH |
| 7.5 – 10.0 | 🔴 SEVERE |

The Telegram message shows one line per time band (NIGHT 00–06, MORNING 06–12, AFTERNOON 12–18, EVENING 18–24) with the raw parameter values and the computed risk label, plus a daily maximum at the end of each day.

### Rain alert monitor

Fetches 15-minute precipitation data from [Open-Meteo](https://open-meteo.com) (free, no API key required) for the next 24 hours and checks whether rain is forecast within the configured time window. **If no precipitation is expected, no Telegram message is sent** — the monitor is completely silent when conditions are clear.

When rain is detected, the Telegram message lists every 15-minute slot in the window:

- 🔵 slots with precipitation > 0 mm (amount shown in mm)
- ⚪ dry slots (shown for context)
- 💧 total precipitation for the window at the end

| Field | Description |
|---|---|
| Location | City name resolved via Open-Meteo geocoding. |
| Hours ahead | How far ahead to look for rain (1–24, default 2). |
| Language | 🇮🇹 Italiano / 🇬🇧 English. |
| Cron | How often to check (e.g. `0 * * * *` = every hour). |

**Testing a monitor manually:** each monitor form includes a **▶ Test Monitor** button that triggers an immediate execution. The result is delivered to Telegram within seconds.

---

## Tasks

Create recurring automated tasks that DRADIS executes on a cron schedule and delivers to your Telegram chat. Tasks are stored in `/data/tasks.json`.

Click `+` in the Tasks sidebar header to create a new task. Each task has:

| Field | Description |
|-------|-------------|
| Name | Display name shown in the sidebar. |
| Enabled | Toggle — a green dot in the sidebar shows the task is active. |
| Schedule preset | Dropdown of common schedules: Every minute, Every hour, Daily at 8:00, Daily at 20:00, Every Monday at 9:00, Weekdays 9–18 every hour. |
| Cron expression | Raw 5-part cron field (minute hour day month weekday). Editing it directly sets the preset to "Custom…" and shows a live human-readable description below the field. |
| Instructions | What DRADIS should do at this time — passed directly to the main agent, which automatically selects the right tools (Web Search, Weather, Google Calendar, etc.) as needed. |

When a task fires, the agent response is sent to your Telegram chat with a label identifying the task name. The active DRADIS model and all enabled sub-agents are used exactly as for regular messages. Cron jobs reload immediately on save/delete — no app restart required.

**Testing a task manually:** each task form includes a **▶ Test Task** button. Clicking it triggers an immediate one-off execution of the task without altering the cron schedule. The result is delivered to Telegram exactly as a scheduled run would. This is useful for verifying instructions before enabling a task or debugging an existing one.

---

## Live Monitors

Create persistent push-based monitors that stay connected to an external data source and react to events in real time — no cron schedule, no polling. Live monitors are stored in `/data/live_monitors.json`.

Click `+` in the **Live Monitors** sidebar header to create a new live monitor. Each live monitor has:

| Field | Description |
|-------|-------------|
| Name | Display name shown in the sidebar. |
| Enabled | Toggle — a green dot in the sidebar shows the monitor is active. When enabled, DRADIS starts the listener at startup (or immediately on save). |
| Type | Push integration type. Currently: **⚡ Lightning alert (Blitzortung MQTT)**. |
| Location | City name — resolved to coordinates via Open-Meteo geocoding. A live hint shows the resolved name and exact lat/lon as you type. |
| Alert language | Language of the Telegram alert: 🇮🇹 Italiano (default) or 🇬🇧 English. |
| Radius (km) | Strikes within this distance from the configured location trigger an alert (1–500 km, default 100). |
| Alert cooldown (minutes) | After an alert fires, the monitor is silenced for this many minutes before the next event can trigger a new alert (1–1440, default 30). |
| Status badge | Shows 🟢 Running or 🔴 Stopped — fetched live from the backend. |

There is no cron field, no **▶ Test** button, and no "run now" action — the monitor is always-on when enabled.

### ⚡ Lightning alert (Blitzortung MQTT)

Connects to the public [Blitzortung](https://www.blitzortung.org) MQTT broker (`blitzortung.ha.sed.pl:1883`) and subscribes to geohash-based topics covering the configured location and its 8 neighbouring cells. No API key, no account, no cost.

On a strike within radius and outside the cooldown window, sends a Telegram alert:

```
⚡ Fulmine rilevato — Bacoli
📍 Distanza: 23.4 km a SE (138°)
🔕 Prossimo alert tra 30 min
🕐 14:37
```

Reconnects automatically on disconnect.

