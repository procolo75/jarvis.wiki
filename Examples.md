# Usage Examples

## Voice appointment
*Requires: Voice sub-agent + Google Calendar*

Send a Telegram voice message:
> 🎙️ *"Add a meeting with Marco on Friday at 3pm"*

DRADIS transcribes the audio via Groq Whisper, interprets the request, creates the event in Google Calendar, and confirms via Telegram.

---

## Weather query
> *"What's the weather in Milan tomorrow?"*

DRADIS calls the Weather sub-agent (Open-Meteo, no API key needed) and replies with current conditions and a multi-day forecast including temperature, rain probability, wind, and UV index.

---

## Web search
> *"What are the latest Home Assistant announcements?"*

DRADIS routes the request to the Web Search sub-agent (Tavily), retrieves up to 5 results, and sends a concise summarised answer.

---

## Read a specific URL
> *"Summarise this article: https://www.example.com/article"*

DRADIS routes the request to the Web Search sub-agent, which calls `read_url` via Jina Reader. The page content is fetched, truncated to 8 000 characters, and synthesised into a concise summary. No API key required.

---

## Daily thunderstorm risk digest *(monitor)*

Every morning DRADIS fetches atmospheric instability data for the next 2 days and sends a convective risk summary divided by time band — with no LLM call, no token cost, and deterministic output.

| Field | Value |
|-------|-------|
| Monitor type | ⛈️ Thunderstorm risk (Open-Meteo) |
| Location | your city (e.g. *Bacoli*) |
| Forecast days | 2 |
| Cron | `0 7 * * *` |

The Telegram message shows one line per time band (NIGHT / MORNING / AFTERNOON / EVENING) with CAPE, Lifted Index, CIN, wind gusts, precipitation probability, and a risk level (🟢 LOW · 🟡 MODERATE · 🟠 HIGH · 🔴 SEVERE).

---

## Hourly rain alert *(monitor)*

Check every hour whether rain is expected in the next 2 hours. No notification is sent when skies are clear — only when precipitation is actually forecast.

| Field | Value |
|-------|-------|
| Monitor type | 🌧️ Rain alert (Open-Meteo) |
| Location | your city (e.g. *Bacoli*) |
| Hours ahead | 2 |
| Cron | `0 * * * *` |

The Telegram message lists each 15-minute slot with the expected precipitation in mm (🔵 rainy / ⚪ dry) and the total at the end.

---

## Aviation weather briefing — TAF *(scheduled task)*

Every morning DRADIS fetches the Terminal Aerodrome Forecast (TAF) for your airport, summarises wind, visibility, ceiling, and significant weather, and delivers a concise briefing to Telegram before your flight day.

| Field | Value |
|-------|-------|
| Cron | `0 6 * * *` |
| Instructions | `Fetch the latest TAF for airport ICAO code LIRN (replace with your airport). Search the web for "TAF LIRN site:aviationweather.gov" or use https://aviationweather.gov/api/data/taf?ids=LIRN&format=json to get the raw forecast. Decode it and send a clear summary in plain language: validity period, wind (direction and speed), visibility, significant weather phenomena (rain, thunderstorms, fog), and cloud layers. Highlight any conditions below VFR minimums.` |

*Requires: Web Search sub-agent enabled.*
*Replace `LIRN` with the ICAO code of your airport (e.g. `EGLL` for London Heathrow, `KJFK` for New York JFK).*

---

## Duplicate a task or monitor

Open any task or monitor in the Web UI and click **⎘ Copy**. DRADIS creates a new item named `Copy of <name>` with the same schedule and configuration, disabled by default. Rename it, adjust the cron or instructions, and enable it when ready.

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

## Email-to-calendar sync *(scheduled task)*

Every 12 hours DRADIS scans recent emails for deadlines or appointments and creates the corresponding Google Calendar events.

| Field | Value |
|-------|-------|
| Cron | `0 */12 * * *` |
| Instructions | `Read all emails received in the last 12 hours, including those with no subject. Ignore any automated notifications sent by Google Calendar itself. For each email that mentions a deadline, meeting, appointment, or event with a specific date and time, create the corresponding event in Google Calendar. Do not send any summary to Telegram — just create the events silently.` |

*Requires: Gmail sub-agent and Google Calendar sub-agent both enabled.*
