# Web UI

After startup, the add-on exposes a web panel accessible directly from the Home Assistant sidebar (via HA Ingress — no external port required).

The UI uses a **vertical left sidebar** with four sections: **Settings**, **Agents**, **Tasks**, and **Other**.

---

## Settings → DRADIS

Lets you edit all non-sensitive DRADIS settings at runtime without restarting the add-on. Changes are saved to `/data/dradis_settings.json` and take effect immediately on the next message.

| Field | Default | Description |
|-------|---------|-------------|
| Provider | `openrouter` | LLM provider: OpenRouter, OpenAI, GitHub Models, Gemini, or Groq. |
| Model | *(see below)* | Model for the selected provider. Click 🔄 to fetch the available list, then ⚡ to speed-test all models in parallel and keep the top 5 sorted fastest first. |
| Fallback Provider | *(blank)* | Provider to use when the primary model call fails. Leave blank to use the same provider as the primary. |
| Fallback Model | *(blank)* | Model to retry with on API error. Leave blank to disable fallback. Click 🔄 to load models, ⚡ to speed-test. |
| Agent instructions | `You are DRADIS, a versatile AI assistant.` | System prompt — defines the agent's role, behaviour, and any persistent facts about the user. |
| Startup message | `✅ DRADIS online and ready.` | Telegram message sent when the add-on starts. |
| Conversation history | `true` | Prepend the last N exchanges as context to each request. |
| Show metrics | `false` | Send token usage and response time after each reply. |
| Conversation history depth | `2` | Number of past exchanges kept in context (resets on restart). |
| Timezone for scheduled tasks | `UTC` | Timezone used to interpret all cron expressions. |

**Model selection by provider:**

| Provider | How models are loaded |
|----------|-----------------------|
| OpenRouter | 🔄 fetches free ≥30B tool-calling models from the API; ⚡ speed-tests them; top 5 fastest kept |
| OpenAI | 🔄 fetches GPT-4o, GPT-4o Mini, GPT-4 Turbo and other tool-capable models |
| GitHub Models | Fixed preset: GPT-4o, GPT-4o Mini, Phi 3.5 MoE, Phi 3.5 Mini, Llama 3.1 70B, Llama 3.1 8B, Mistral Nemo, Mistral Large |
| Gemini | Fixed preset: Gemini 2.0 Flash, 2.0 Flash Lite, 2.5 Pro Preview, 1.5 Pro, 1.5 Flash, 1.5 Flash 8B |
| Groq | 🔄 fetches LLM models from the API (Whisper models excluded) |

---

## Agents → Web Search

Configure the built-in Web Search sub-agent, powered by [Tavily](https://tavily.com). A green dot in the sidebar indicates the agent is active.

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | `false` | Activate web search delegation. Requires `tavily_api_key`. |
| Test connection | — | Sends a test query to Tavily and reports the result inline. |
| LLM Provider | `openrouter` | Provider for the synthesis LLM (independent from DRADIS). |
| Model | — | Model used to synthesise search results. Click 🔄 to load, ⚡ to speed-test. |
| Fallback Provider | *(blank)* | Provider to use if the primary model call fails. |
| Fallback Model | *(blank)* | Model to retry with on API error. Leave blank to disable. Click 🔄 / ⚡. |
| Additional instructions | — | Optional extra instructions for the synthesis agent. |
| Show metrics | `false` | Send a 🔍 metrics message after each web search. |

---

## Agents → Weather

Configure the built-in Weather sub-agent, powered by [Open-Meteo](https://open-meteo.com) (free, no API key required).

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | `false` | Activate weather lookup delegation. No API key required. |
| Test connection | — | Pings Open-Meteo and reports current temperature in Rome. |
| LLM Provider | `openrouter` | Provider for the synthesis LLM. |
| Model | — | Model used to synthesise weather data. Click 🔄 to load, ⚡ to speed-test. |
| Fallback Provider | *(blank)* | Provider to use if the primary model call fails. |
| Fallback Model | *(blank)* | Model to retry with on API error. Leave blank to disable. Click 🔄 / ⚡. |
| Additional instructions | — | Optional extra instructions for the synthesis agent. |
| Show metrics | `false` | Send a 🌤 metrics message after each weather lookup. |

---

## Agents → Voice

Configure voice message transcription via [Groq Whisper](https://console.groq.com). **Requires `groq_api_key`**.

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | `false` | Activate voice transcription. Requires `groq_api_key`. |
| Test connection | — | Verifies the Groq API key can reach the Whisper models endpoint. |
| Whisper Model | `whisper-large-v3-turbo` | Groq Whisper model for transcription. |
| Language | `it` | ISO 639-1 language code (e.g. `en`, `fr`, `de`). |
| Send transcription | `true` | Echo transcribed text to Telegram as `🎙️ <text>` before the reply. |
| Show metrics | `false` | Send a 🎙️ metrics message with transcription latency and model name. |

---

## Agents → Google Calendar

Connect DRADIS to your primary Google Calendar. **Requires `google_client_id` and `google_client_secret`**.

Three tools are available:

| Tool | Description |
|------|-------------|
| `get_calendar_events` | Fetches events for the next N days (default: 7). |
| `create_calendar_event` | Creates a new event with title, start/end datetime, and optional description. |
| `delete_calendar_event` | Deletes an event by ID. |

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | `false` | Activate calendar access. |
| Authentication status | — | Shows whether the OAuth2 token is present. |
| LLM Provider | `openrouter` | Provider for the calendar formatting sub-agent. |
| Model | — | Model for the sub-agent. Click 🔄 to load, ⚡ to speed-test. |
| Fallback Provider | *(blank)* | Provider to use if the primary model call fails. |
| Fallback Model | *(blank)* | Model to retry with on API error. Leave blank to disable. Click 🔄 / ⚡. |
| Additional instructions | — | Optional extra instructions for the calendar sub-agent. |
| Show metrics | `false` | Send a 📅 metrics message after each calendar operation. |

---

## Agents → Gmail

Connect DRADIS to your Gmail account. **Requires `google_client_id` and `google_client_secret`** (same credential as Google Calendar). Send `/gmailauth` to the bot to authorise.

Four tools are available:

| Tool | Description |
|------|-------------|
| `get_emails` | Fetches the latest N emails from the inbox. |
| `get_unread_emails` | Fetches unread emails only. |
| `search_emails` | Searches emails using Gmail query syntax (e.g. `from:user@example.com subject:invoice`). |
| `send_email` | Sends an email with the specified recipient, subject, and body. |

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | `false` | Activate Gmail access. |
| Authentication status | — | Shows whether the OAuth2 token is present. |
| LLM Provider | `openrouter` | Provider for the Gmail sub-agent. |
| Model | — | Model for the sub-agent. Click 🔄 to load, ⚡ to speed-test. |
| Fallback Provider | *(blank)* | Provider to use if the primary model call fails. |
| Fallback Model | *(blank)* | Model to retry with on API error. Leave blank to disable. Click 🔄 / ⚡. |
| Additional instructions | — | Optional extra instructions for the Gmail sub-agent. |
| Show metrics | `false` | Send a 📧 metrics message after each Gmail operation. |

---

## Agents → Custom Agents

Each agent defined in `/data/agents.json` appears as a sidebar item. Click to edit its provider, model, instructions, and active toggle. A green dot indicates the agent is active.

---

## Tasks

Create recurring automated tasks executed on a cron schedule and delivered to your Telegram chat. Tasks are stored in `/data/tasks.json`.

Click `+` in the Tasks sidebar header to create a new task.

| Field | Description |
|-------|-------------|
| Name | Display name shown in the sidebar. |
| Enabled | Toggle — a green dot shows the task is active. |
| Schedule preset | Common schedules: Every minute, Every hour, Daily at 8:00, Daily at 20:00, Every Monday at 9:00, Weekdays 9–18 every hour. |
| Cron expression | Raw 5-part cron field. Editing directly sets the preset to "Custom…" and shows a live description below. |
| Instructions | What DRADIS should do at fire time — passed directly to the main agent. |

Cron jobs reload immediately on save/delete — no add-on restart required.

**Testing a task manually:** each task form includes a **▶ Test Task** button. Clicking it triggers an immediate one-off execution without altering the cron schedule. The result is delivered to Telegram exactly as a scheduled run would.
