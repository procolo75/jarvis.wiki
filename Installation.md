# Installation

## Requirements

- Home Assistant with Supervisor (HAOS or Supervised)
- A Telegram bot (created via [@BotFather](https://t.me/BotFather))
- An API key for at least one supported LLM provider (OpenRouter, OpenAI, GitHub Models, Gemini, or Groq)
- *(Optional)* A [Tavily](https://tavily.com) API key for the Web Search sub-agent
- *(Optional)* A [Groq](https://console.groq.com) API key for the Voice sub-agent (required to enable voice transcription)
- *(Optional)* Google Cloud OAuth2 credentials — one credential covers both the Google Calendar and Gmail sub-agents

## Steps

1. In Home Assistant go to **Settings → Apps → Install App → ⋮ → Repositories**
2. Add the repository URL: `https://github.com/procolo75/dradis`
3. Find **DRADIS Agentic AI for Home Assistant** in the store and click **Install**
4. Fill in the **Configuration** tab with your credentials
5. Start the app
