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

- [[Architecture]]
- [[Examples]]
- [[Installation]]
- [[Configuration]]
- [[Web UI|Web-UI]]
- [[Telegram Commands|Telegram-Commands]]
- [[Persistent Data|Persistent-Data]]
