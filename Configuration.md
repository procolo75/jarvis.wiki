# Configuration

Only API keys and credentials go in the HA Configuration tab. All other settings are managed at runtime from the Web UI.

## HA Configuration tab

| Field | Type | Description |
|-------|------|-------------|
| `telegram_bot_token` | password | Telegram bot token (from BotFather) |
| `telegram_allowed_chat_id` | int | Telegram user ID allowed to interact |
| `openrouter_api_key` | password | *(Optional)* OpenRouter API key |
| `openai_api_key` | password | *(Optional)* OpenAI API key |
| `github_token` | password | *(Optional)* GitHub Personal Access Token for GitHub Models |
| `gemini_api_key` | password | *(Optional)* Google Gemini API key |
| `groq_api_key` | password | *(Optional)* Groq API key — required for the Voice sub-agent |
| `tavily_api_key` | password | *(Optional)* Tavily API key — required for the Web Search sub-agent |
| `google_client_id` | str | *(Optional)* Google OAuth2 client ID — required for Google Calendar |
| `google_client_secret` | password | *(Optional)* Google OAuth2 client secret — required for Google Calendar |

Fill in at least one LLM provider key. The active provider is selected from the Web UI.

## How to get your API keys

- **Telegram bot token**: open Telegram, start a chat with [@BotFather](https://t.me/BotFather), send `/newbot` and follow the prompts — you will receive a token like `123456:ABC-DEF...`
- **Telegram user ID**: start a chat with [@userinfobot](https://t.me/userinfobot) — it will reply with your numeric ID
- **OpenRouter API key**: sign up at [openrouter.ai](https://openrouter.ai), go to **Settings → Keys** to create a key
- **OpenAI API key**: sign up at [platform.openai.com](https://platform.openai.com), go to **API keys**
- **GitHub token**: go to [github.com/settings/tokens](https://github.com/settings/tokens) — a classic token with no scopes is sufficient for GitHub Models
- **Gemini API key**: sign up at [aistudio.google.com](https://aistudio.google.com), click **Get API key**
- **Groq API key**: sign up at [console.groq.com](https://console.groq.com), go to **API Keys**
- **Tavily API key** *(optional)*: sign up at [tavily.com](https://tavily.com) — the free tier includes 1 000 searches/month
- **Google Calendar credentials** *(optional)*: no Google username or password is stored — only a free OAuth2 credential is needed. Steps:
  1. Go to [console.cloud.google.com](https://console.cloud.google.com) and create or select a project
  2. **APIs & Services → Library** → search *Google Calendar API* → **Enable**
  3. **APIs & Services → OAuth consent screen** → choose **External** → fill in app name (e.g. *DRADIS*) and your email → save
  4. Still in consent screen → **Test users** → add your own Google account email → save
  5. **Credentials → Create credentials → OAuth client ID → Desktop app** → any name → **Create**
  6. Copy the **Client ID** and **Client Secret** from the dialog
  7. Paste them in the add-on Configuration tab (`google_client_id`, `google_client_secret`) and **restart the add-on**
  8. Send `/gcalauth` to the Telegram bot → click the authorization link it replies with
  9. Sign in with your Google account, grant access → **the browser redirects back to DRADIS automatically** ✅
  10. The bot confirms the connection. Enable Google Calendar in the Web UI and save.

  *If the automatic redirect doesn't work (HA on a different device from the browser), copy the full URL from the browser address bar and send it as `/gcalauth <url>`.*
