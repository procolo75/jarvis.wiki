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
- **Scheduled Tasks** — cron-based automation delivered to Telegram
- **Monitors** — LLM-free scheduled monitors that fetch data and compute results in Python (no token cost, deterministic output)
- **Fallback model** — each agent has a configurable fallback provider and model; on any API error (rate limit, provider error, empty response) DRADIS automatically retries with the fallback and notifies via Telegram; if both fail, a clear `❌` message lists both model names
- **Telegram error notifications** — all API failures are reported via Telegram
- **Model speed-test** — ranks models by tok/s, keeps top 5
- **Conversation history** with configurable depth
- **Token counter** — `/tokens` shows cumulative input/output usage per agent; `/tokens_reset` resets
- All settings managed at runtime from the Web UI — no restart required

## Quick links

- [[Architecture]]
- [[Examples]]
- [[Installation]]
- [[Configuration]]
- [[Web UI|Web-UI]]
- [[Telegram Commands|Telegram-Commands]]
- [[Persistent Data|Persistent-Data]]
