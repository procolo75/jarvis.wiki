# Usage Examples

## Voice appointment
*Requires: Voice sub-agent + Google Calendar*

Send a Telegram voice message:
> 🎙️ *"Add a meeting with Marco on Friday at 3pm"*

DRADIS transcribes the audio via Groq Whisper, interprets the request, creates the event in Google Calendar, and confirms via Telegram.

---

## Weather query
> *"What's the weather in Milan tomorrow?"*

DRADIS calls the Weather sub-agent (Open-Meteo, no API key needed) and replies with current conditions and a 3-day forecast including temperature, rain probability, wind, and UV index.

---

## Web search
> *"What are the latest Home Assistant announcements?"*

DRADIS routes the request to the Web Search sub-agent (Tavily), retrieves up to 5 results, and sends a concise summarised answer.

---

## Daily appointments digest *(scheduled task)*

Every morning DRADIS sends a Telegram message with your Google Calendar events for the day.

| Field | Value |
|-------|-------|
| Cron | `0 8 * * *` |
| Instructions | `Fetch today's calendar events and send a tidy summary to Telegram.` |

*Requires: Google Calendar sub-agent enabled.*

---

## Morning news briefing *(scheduled task)*

Every weekday morning DRADIS searches the web for the latest tech news and delivers a digest.

| Field | Value |
|-------|-------|
| Cron | `0 7 * * 1-5` |
| Instructions | `Search for today's top technology news and send a short summary to Telegram.` |

*Requires: Web Search sub-agent enabled.*

---

## Morning email digest *(scheduled task)*

Every weekday morning DRADIS checks unread emails and sends a summary to Telegram.

| Field | Value |
|-------|-------|
| Cron | `0 8 * * 1-5` |
| Instructions | `Check unread emails and send a brief summary of each (sender, subject, key points) to Telegram.` |

*Requires: Gmail sub-agent enabled.*

---

## Evening inbox summary *(scheduled task)*

At the end of each weekday DRADIS reports any new emails received during the day.

| Field | Value |
|-------|-------|
| Cron | `0 18 * * 1-5` |
| Instructions | `Fetch unread emails from today and send a summary to Telegram. If there are none, just say the inbox is clear.` |

*Requires: Gmail sub-agent enabled.*

---

## Weekly email report *(scheduled task)*

Every Monday morning DRADIS delivers a summary of the previous week's emails.

| Field | Value |
|-------|-------|
| Cron | `0 9 * * 1` |
| Instructions | `Search for emails received in the last 7 days. Summarise the most important ones by sender and topic, and send the report to Telegram.` |

*Requires: Gmail sub-agent enabled.*

---

## Combined: voice search + calendar
*Requires: Voice + Web Search + Google Calendar*

> 🎙️ *"Search for a good Japanese restaurant in Milan and add dinner there on Saturday at 8pm"*

DRADIS searches the web for the restaurant, picks a result, and creates the calendar event — all in one message.
