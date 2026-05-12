# HA Monitors

HA Monitors let DRADIS watch any Home Assistant entity and send a Telegram alert — written by the LLM — whenever its state changes. Each monitor has per-entity cooldown, configurable language, and binding LLM instructions.

**How it works**

```
Home Assistant entity
        │  state change
        ▼
mqtt_discoverystream_alt  ──publishes──▶  Mosquitto broker
                                                │
                                      DRADIS subscribes (MQTT)
                                                │
                                      cooldown check per entity
                                                │
                                      LLM generates alert text
                                                │
                                      Telegram message sent
```

DRADIS opens a persistent MQTT connection to the Mosquitto broker and subscribes to the MQTT topics of the selected entities. No HA Supervisor API is required — DRADIS only needs network access to the broker.

---

## Prerequisites

| Component | Role |
|-----------|------|
| **Mosquitto broker** add-on | MQTT broker inside HA |
| **MQTT integration** | Connects HA to Mosquitto |
| **mqtt_discoverystream_alt** (HACS) | Publishes entity states to MQTT topics |

---

## Step 1 — Install the Mosquitto broker add-on

1. In Home Assistant go to **Settings → Add-ons → Add-on store**.
2. Search for **Mosquitto broker** and click **Install**.
3. Go to the add-on **Configuration** tab. To create a dedicated MQTT user (recommended), scroll to the `logins` section and add:

```yaml
logins:
  - username: dradis
    password: your_password_here
```

4. Click **Save**, then go to the **Info** tab and click **Start**.
5. Enable **Start on boot** and **Watchdog**.

> **Note:** If you leave `logins` empty, Mosquitto will accept connections from any HA user using their HA username and password.

---

## Step 2 — Configure the MQTT integration

1. Go to **Settings → Devices & Services → Add integration**.
2. Search for **MQTT** and click it.
3. Fill in:
   - **Broker**: `core-mosquitto` (or `localhost` if running on the same host)
   - **Port**: `1883`
   - **Username / Password**: the credentials you set in Step 1 (leave blank if using HA user auth)
4. Click **Submit** and confirm.

---

## Step 3 — Install mqtt_discoverystream_alt from HACS

`mqtt_discoverystream_alt` is a HACS custom integration that publishes entity state changes to MQTT topics. It is more flexible than the built-in `mqtt_statestream` and supports retained messages, attributes, and timestamps.

### 3a — Install via HACS

1. Go to **HACS → Integrations → ⋮ → Custom repositories**.
2. Add the repository URL: `https://github.com/NAStools/mqtt_discoverystream_alt` — Category: **Integration**.
3. Search for **mqtt discoverystream alt** in HACS and click **Download**.
4. Restart Home Assistant.

### 3b — Configure in configuration.yaml

Add this to your `configuration.yaml`:

```yaml
mqtt_discoverystream_alt:
  - base_topic: homeassistant        # Must match the Statestream prefix in DRADIS MQTT settings
    publish_attributes: true         # Sends entity attributes (unit of measurement, friendly name, etc.)
    publish_timestamps: true         # Sends the exact timestamp of each state change
    publish_retain: true             # Retained messages let DRADIS discover entities immediately on subscribe
    republish_time: 1                # Re-publishes all states on startup (seconds)
    publish_discovery: true          # Publishes HA discovery payloads
    include:
      entities:
        - switch.sonoff_1000bad702   # Add all entities you want to monitor
```

| Option | Value | Why |
|--------|-------|-----|
| `base_topic` | `homeassistant` | Must match the **Statestream prefix** in DRADIS MQTT settings |
| `publish_retain` | `true` | Required — retained messages let DRADIS discover entities immediately on subscribe |
| `republish_time` | `1` | Ensures DRADIS receives current state on connect |
| `include.entities` | list | Limits publishing to only the entities you want to monitor — recommended to avoid flooding the broker |

After editing `configuration.yaml`, go to **Developer Tools → YAML → Check configuration**, then **Restart** Home Assistant.

> **Tip:** You can also include entire domains instead of individual entities:
> ```yaml
> include:
>   domains:
>     - binary_sensor
>     - switch
>     - sensor
> ```

---

## Step 4 — Configure DRADIS MQTT settings

1. Open the DRADIS Web UI.
2. In the sidebar go to **Settings → MQTT / Home Assistant**.
3. Fill in:
   - **Broker Host**: `core-mosquitto` (or the IP/hostname of your broker)
   - **Port**: `1883`
   - **Username / Password**: same credentials as Step 1
   - **Statestream prefix**: `homeassistant` (must match `base_topic` in `configuration.yaml`)
4. Click **Test connection** — you should see ✅ `core-mosquitto:1883`.
5. Click **Save**.

---

## Step 5 — Create an HA Monitor

1. In the sidebar expand **HA Monitors** and click **+**.
2. Fill in the form:

| Field | Description |
|-------|-------------|
| **Name** | A label for this monitor (e.g. `Door sensors`) |
| **Entities** | Click 🔍 **Discover** to fetch entities from the broker, or type `domain/object_id` manually and click **+ Add** |
| **Instructions** | Binding LLM instructions (see below) |
| **Cooldown (min)** | Minimum minutes between alerts for the same entity |
| **Language** | Language of the generated Telegram message |
| **Enabled** | Toggle to activate/deactivate without deleting |

3. Click **Save**.

> **Discovery note:** 🔍 Discover subscribes to the broker for 3 seconds and returns all entities that published a retained state. If an entity does not appear, either `publish_retain: true` is not set in the integration config, or the entity has never changed state since the integration was enabled. Use the manual input field in that case: type `switch/sonoff_1000bad702` — the `domain/object_id` format is required.

---

## Writing instructions

Instructions are **binding**: the LLM follows them without autonomous judgment.

**Always specify:**
- which states should trigger an alert
- which states should be silently ignored (reply `SKIP`)

**Examples:**

```
Alert me only when state is "off". For all other states reply SKIP.
```

```
Alert me when state becomes "on" or "off". For all other states reply SKIP.
```

```
Alert me only if state is "unavailable". For all other states reply SKIP.
```

```
Alert me when temperature exceeds 30. Otherwise reply SKIP.
```

If the instructions field is **left empty**, the LLM autonomously decides whether the state change is worth an alert — useful for exploratory monitoring but less predictable.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| 🔍 Discover returns empty list | `publish_retain: true` not set, or entity not in `include` list, or no state change has occurred yet | Check config; trigger a state change manually |
| Test connection fails | Wrong host, port, or credentials | Check Mosquitto add-on logs; verify credentials |
| Monitor shows as stopped | Broker unreachable or credentials rejected | Check MQTT settings; DRADIS retries automatically every 15 s |
| Alert sent for every state change | Cooldown too short | Increase **Cooldown (min)** |
| No alert for expected state | Instructions too restrictive, or entity not in the monitor list | Check instructions; re-discover entities |
| Alert in wrong language | Language field not set | Set **Language** in the monitor form |
