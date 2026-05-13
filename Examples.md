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

DRADIS calls `read_url` directly via Jina Reader. The page content is fetched (max 8 000 characters) and analysed with its own model. No API key required, no extra LLM call.

---

## Lightning alert *(live monitor — no cron, no LLM, no token cost)*

DRADIS opens a persistent MQTT connection and listens for lightning strike data in real time. Each strike within the configured radius feeds a 60-minute sliding window buffer. Trajectory analysis (linear regression over 5-min windows) classifies the storm and adapts alert frequency automatically — no polling, no cron, no LLM.

Alerts are sent only when the storm is **approaching** or **moving away**. A stationary storm or insufficient data produces no notification.

| Field | Value |
|-------|-------|
| Type | ⚡ Lightning alert |
| Location | Bacoli (auto-resolves to lat/lon) |
| Radius | 50 km |
| Language | 🇬🇧 English |

Sample alert (AVVICINAMENTO — storm approaching):
```
⚡ Lightning detected — Bacoli
📍 Distance: 28.3 km to NW (315°)
🔴 Approaching at ~42 km/h
⏱ Estimated arrival: 40 min
⚡ Increasing intensity
🔕 Next update in 5 min
🕐 14:32
```

No API key required. Reconnects automatically on disconnect. Configure in Web UI → **Live Monitors** → `+`.

---

## Daily thunderstorm risk digest *(scheduled monitor)*

Every morning DRADIS fetches atmospheric instability data for the next 2 days and sends a convective risk summary divided by time band — with no LLM call, no token cost, and deterministic output.

| Field | Value |
|-------|-------|
| Monitor type | ⛈️ Thunderstorm risk (Open-Meteo) |
| Location | your city (e.g. *Bacoli*) |
| Forecast days | 2 |
| Cron | `0 7 * * *` |

The Telegram message shows one line per time band (NIGHT / MORNING / AFTERNOON / EVENING) with CAPE, Lifted Index, CIN, wind gusts, precipitation probability, and a risk level (🟢 LOW · 🟡 MODERATE · 🟠 HIGH · 🔴 SEVERE).

---

## Hourly rain alert *(scheduled monitor)*

Check every hour whether rain is expected in the next 2 hours. No notification is sent when skies are clear — only when precipitation is actually forecast.

| Field | Value |
|-------|-------|
| Monitor type | 🌧️ Rain alert (Open-Meteo) |
| Location | your city (e.g. *Bacoli*) |
| Hours ahead | 2 |
| Cron | `0 * * * *` |

The Telegram message lists each 15-minute slot with the expected precipitation in mm (🔵 rainy / ⚪ dry) and the total at the end.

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

## Email-to-calendar sync *(scheduled task)*

Every 12 hours DRADIS scans recent emails for deadlines or appointments and creates the corresponding Google Calendar events.

| Field | Value |
|-------|-------|
| Cron | `0 */12 * * *` |
| Instructions | `Read all emails received in the last 12 hours, including those with no subject. Ignore any automated notifications sent by Google Calendar itself. For each email that mentions a deadline, meeting, appointment, or event with a specific date and time, create the corresponding event in Google Calendar. Do not send any summary to Telegram — just create the events silently.` |

*Requires: Gmail sub-agent and Google Calendar sub-agent both enabled.*

---

## Aviation TAF briefing *(scheduled task)*

Every morning DRADIS fetches the Terminal Aerodrome Forecast (TAF) for a configured airport, decodes the encoded meteorological notation, and sends a plain-language summary to Telegram.

| Field | Value |
|-------|-------|
| Cron | `0 6 * * *` |
| Instructions | `Fetch the latest TAF for airport ICAO code LIRN (replace with your airport). Search the web for "TAF LIRN site:aviationweather.gov" or use https://aviationweather.gov/api/data/taf?ids=LIRN&format=json to get the raw forecast. Decode the TAF and send a clear plain-language summary to Telegram: validity period, wind (direction and speed in knots), visibility, significant weather (rain, thunderstorms, fog, snow), and cloud layers (few/scattered/broken/overcast). Highlight any conditions below VFR minimums (visibility < 5 km or ceiling < 1 500 ft).` |

*Requires: Web Search sub-agent enabled.*
*Replace `LIRN` with the ICAO code of your airport (e.g. `EGLL` for London Heathrow, `KJFK` for New York JFK, `LFPG` for Paris CDG).*

---

## Task management *(Google Tasks)*

> *"Add buy milk and call the doctor"*
> → DRADIS creates two tasks in your Google Tasks list and confirms.

> *"What do I have to do?"* → Lists all open tasks with IDs.

> *"Mark task 2 as done"* → Marks the task as completed.

*Requires: Google Tasks sub-agent enabled.*
