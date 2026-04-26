# DRADIS Agentic AI for Home Assistant

DRADIS is a Home Assistant app that exposes a conversational AI agent controllable via Telegram. The agent is fully configurable from the built-in Web UI and the HA Configuration tab — no code changes required.

## Features

- **Branded icon**: custom DRADIS AI icon in the HA app dashboard and sidebar
- **Multi-provider LLM**: OpenRouter, OpenAI, GitHub Models, Gemini, Groq
- **Web Search** sub-agent powered by Tavily (optional)
- **Weather** sub-agent powered by Open-Meteo (free, no API key)
- **Voice** transcription via Groq Whisper (optional)
- **Google Calendar** — read, create, and delete events via OAuth2 (optional)
- **Gmail** — read inbox, search, and send emails via OAuth2 (optional)
- **Scheduled Tasks** — cron-based automation delivered to Telegram
- **Fallback model** — each agent has a configurable fallback provider and model; on API error DRADIS automatically retries with the fallback and notifies via Telegram
- **Telegram error notifications** — all API failures (including silent sub-agent prefetch errors) are reported via Telegram
- **Model speed-test** — ranks models by tok/s, keeps top 5
- **Conversation history** with configurable depth
- **Token counter** — `/tokens` shows cumulative input/output usage per agent; `/tokens_reset` resets
- All settings managed at runtime from the Web UI — no restart required

## Quick links

- [[Examples]]
- [[Installation]]
- [[Configuration]]
- [[Web UI]]
- [[Telegram Commands]]
- [[Persistent Data]]

---

## Architecture

DRADIS uses an **agno Team** design (`coordinate` mode): a DRADIS leader agent orchestrates a team of specialist member agents. When the user sends a message the leader decides which members to invoke, runs them **in parallel**, and synthesises their responses into a single reply. If no sub-agents are enabled, DRADIS falls back to a single-agent path with no overhead.

### Fallback model (v2.5.0)

Each agent (DRADIS, Web Search, Weather, Google Calendar, Gmail) supports an independent fallback provider and model. When an API call fails, DRADIS:

1. Sends a Telegram warning: *"⚠️ Model error — retrying with fallback model…"*
2. Rebuilds the executor (and any sub-agents) using the fallback settings
3. Retries the request
4. If the fallback also fails, sends a final ❌ Telegram notification

Fallback settings are configured from the Web UI. Leaving the fallback model blank disables the feature for that agent.

### Telegram API error notifications (v2.5.0)

All API call failures now send a Telegram notification:

- **Sub-agent prefetch errors** (previously silent): if `fetch_weather`, `fetch_web_search`, `fetch_gcal_events`, or `fetch_gmail_inbox` raises an exception during pre-fetch, a `⚠️ Sub-agent <name> prefetch failed` message is sent to the user via the shared `_send_error_telegram()` helper.
- **Primary model failure**: if `executor.arun()` raises, a warning is sent before the fallback retry (or the error is surfaced directly if no fallback is configured).
- **Fallback model failure**: a separate ❌ notification is sent if the fallback also fails.
- **Scheduled task failures**: the same logic applies during cron-scheduled task execution.

### Tool call limit (v2.4.0)

Each sub-agent is created with a `tool_call_limit` to prevent runaway tool-use loops: **4** for Gmail and Google Calendar (which may need multiple sequential tool calls for complex tasks such as search-then-send or fetch-then-delete), **2** for Weather and Web Search (single-tool agents). The limit is enforced by agno's `Agent.tool_call_limit` parameter and caps the worst-case LLM calls per sub-agent regardless of model behaviour.

### Pre-fetch + inject pattern (v2.3.0, updated v2.5.4)

Before building the Team, DRADIS scans the user message for intent keywords. When a match is found, it pre-fetches API data in Python (all detected members run **in parallel**), then injects the data directly into the matching member's system prompt and removes its fetch tool. This reduces each matched member from **2 LLM calls** (tool-decision + formatting) to **1 LLM call** (formatting only). Members without a keyword match fall back to the tool-based path.

```
User message
      │
      ▼
┌─────────────────────────────────────────────────────────┐
│  _prefetch_context()  — keyword matching + parallel     │
│  API fetch (Open-Meteo / Tavily / GCal / Gmail)         │
└──────┬──────────┬──────────┬──────────┬─────────────────┘
       │          │          │          │
       ▼          ▼          ▼          ▼
   weather     web      gcal data   gmail
   data        results  (injected)  inbox
  (injected) (injected)           (injected)
       │
       ▼
┌─────────────────────────────────────────────────────────┐
│  DRADIS Team Leader  (coordinator LLM)                  │
│  Routes request → invokes relevant members in parallel  │
│  Synthesises responses → single Telegram reply          │
└──────┬──────────┬──────────┬──────────┬─────────────────┘
       │          │          │          │
  ┌────┴───┐ ┌────┴───┐ ┌────┴───┐ ┌───┴────┐
  │Weather │ │  Web   │ │  GCal  │ │ Gmail  │
  │(1 call)│ │(1 call)│ │(1 call)│ │(1 call)│
  └────────┘ └────────┘ └────────┘ └────────┘
```

**Routing** is driven by each member's system prompt description (when data is pre-fetched) or tool docstrings (fallback path). No hidden text is injected into the leader's system prompt.

#### How pre-fetch keyword matching works

DRADIS scans each incoming message (lowercased) for **exact substring matches** against four keyword sets — one per sub-agent. The match is intentionally simple and fast: no NLP, no LLM involved. If any keyword in the set appears anywhere in the message, the corresponding API fetch is queued.

> ⚠️ **Language support:** keyword matching only covers **Italian and English**. Messages in other languages will not trigger pre-fetch and will fall back to the standard 2-call tool path — the sub-agent still works, it just takes one extra LLM call to decide which tool to invoke.

| Sub-agent | Italian keywords | English keywords |
|-----------|-----------------|------------------|
| **Weather** | meteo, previsioni, temperatura, pioggia, vento, sole, caldo, freddo, neve, umidità, uv, tempo, nuvoloso, nebbia, grandine, temporale, allerta, precipitazioni | weather, forecast, temperature, rain, wind, sunny, hot, cold, snow, humidity, cloud, cloudy, storm, thunderstorm, fog, hail, precipitation, outlook |
| **Web Search** | cerca, notizie, trova, recenti, internet, aggiornamenti, articolo, ricerca, ultime, novità, web | search, news, find, latest, article, update, browse, online |
| **Google Calendar** | agenda, appuntamento, evento, riunione, impegni, domani, settimana, oggi, eventi, orario, quando, incontro, promemoria, scadenza | calendar, schedule, meeting, appointment, event, tomorrow, today, week, reminder, deadline, booking |
| **Gmail** | email, mail, posta, messaggio, gmail, non lette, mittente, oggetto, ricevuto, risposta, invia, scrivi | inbox, unread, sender, subject, received, reply, send, write, compose |

#### Weather location extraction

For the Weather sub-agent, matching a keyword is not enough — DRADIS also needs to know *which city* to fetch data for. A second regex runs on the message to extract the location name. The following phrase patterns are recognised:

| Pattern | Example |
|---------|---------|
| `meteo/previsioni/temperatura a/in/per <city>` | *"meteo a Roma"*, *"previsioni per Napoli"* |
| `weather/forecast in/at/for <city>` | *"weather in London"*, *"forecast for Paris"* |
| `che tempo fa a <city>` | *"che tempo fa a Bacoli?"* |
| `tempo fa a <city>` | *"tempo fa a Milano domani"* |
| `piove/nevica/grandina a <city>` | *"piove a Torino?"* |

If the city cannot be extracted from the message (e.g. *"che tempo fa?"* with no city), the Weather pre-fetch tries a second extraction from the **DRADIS agent instructions**. If the instructions contain a home location phrase (e.g. *"vivo a Bacoli"*, *"I live in London"*), that city is used as the default. The following instruction patterns are recognised:

| Pattern | Example |
|---------|---------|
| `vivo/abito/risiedo a <city>` | *"vivo a Bacoli"* |
| `sono di/mi trovo a <city>` | *"sono di Roma"* |
| `live in/based in/located in <city>` | *"I live in London"* |
| `I am in/I'm in <city>` | *"I'm in Berlin"* |

If no city is found in either the message or the instructions, the Weather pre-fetch does **not** run and the sub-agent falls back to the 2-call tool path where the LLM itself calls `get_weather(location)`.

**Additional instructions**: each member still applies its own per-agent `*_instructions` setting from the Web UI. These are appended to the member's system prompt at runtime.

**Extensibility**: adding a new member requires creating a new `create_X_agent(settings)` factory file and registering it in `_build_members()` in `main.py`. No changes to message handling, metrics, or token tracking are needed.

**Source layout:**

| File | Responsibility |
|------|---------------|
| `main.py` | Telegram bot, message handlers, cron scheduler, OAuth flows, pre-fetch orchestration, team assembly |
| `agent_core.py` | `create_agent()`, `create_team()`, provider helpers, token tracking |
| `agents/web_search.py` | Web Search member agent — `fetch_web_search()` + `create_web_search_agent()` |
| `agents/weather.py` | Weather member agent — `fetch_weather()` + `create_weather_agent()` |
| `agents/gmail.py` | Gmail member agent — `fetch_gmail_inbox()` + `create_gmail_agent()` + OAuth token management |
| `agents/gcal.py` | Google Calendar member agent — `fetch_gcal_events()` + `create_gcal_agent()` + OAuth token management |
