# DRADIS Agentic AI for Home Assistant

DRADIS is a Home Assistant app that exposes a conversational AI agent controllable via Telegram. The agent is fully configurable from the built-in Web UI and the HA Configuration tab — no code changes required.

## Features

- **Branded icon**: custom DRADIS AI icon in the HA app dashboard and sidebar
- **Multi-provider LLM**: OpenRouter, OpenAI, GitHub Models, Gemini, Groq
- **Web Search** sub-agent: query search via Tavily + URL content fetch via Jina Reader (both optional/free)
- **Weather** sub-agent powered by Open-Meteo (free, no API key)
- **Voice** transcription via Groq Whisper (optional)
- **Google Calendar** — read, create, and delete events via OAuth2 (optional)
- **Gmail** — read inbox, search, and send emails via OAuth2 (optional)
- **Google Tasks** — manage to-do lists via natural language (create, list, complete, delete, update) via OAuth2 (optional)
- **Scheduled Tasks** — cron-based automation delivered to Telegram
- **Scheduled Monitors** — LLM-free cron-based monitors (Thunderstorm risk, Rain alert) that fetch data from Open-Meteo and compute results in Python — no token cost, deterministic output
- **Live Monitors** — persistent push-based monitors that stay connected and react to external events in real time, with no polling and no cron schedule. First type: ⚡ **Lightning alert** via MQTT
- **HA Monitors** — monitor any Home Assistant entity via `mqtt_statestream`. Select entities from the broker via 🔍 Discover, define binding LLM instructions (which states alert, which reply SKIP), and receive LLM-written Telegram alerts on state changes. Per-entity cooldown avoids spam. Requires Mosquitto broker + `mqtt_statestream`. → [[HA Monitors|HA-Monitors]]
- **Collapsible sidebar** — all Web UI sidebar sections are collapsed by default for a clean overview; click any header to expand
- **Duplicate task / monitor** — copy any task or monitor with the ⎘ button; the copy is created disabled and ready to edit
- **Fallback model** — each agent has a configurable fallback provider and model; when any agent fails (including sub-agents) DRADIS retries with the fallback and notifies which specific models switched; if both fail, a clear `❌` message lists all model names
- **Telegram error notifications** — all API failures are reported via Telegram
- **Model speed-test** — ranks models by tok/s, keeps top 5
- **Conversation history** with configurable depth
- **Token counter** — `/tokens` shows token usage per agent broken down by model actually used (primary and fallback tracked separately), with Input / Output / Cache read / Cache write; `/tokens_reset` resets all counters
- All settings managed at runtime from the Web UI — no restart required

## Quick links

- [[Architecture]]
- [[Examples]]
- [[Installation]]
- [[Configuration]]
- [[Web UI|Web-UI]]
- [[Telegram Commands|Telegram-Commands]]
- [[Persistent Data|Persistent-Data]]
- [[HA Monitors|HA-Monitors]]
