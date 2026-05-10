# HA Monitors

HA Monitors let DRADIS watch any Home Assistant entity and send a Telegram alert — written by the LLM — whenever its state changes. Each monitor has per-entity cooldown, configurable language, and binding LLM instructions.

**How it works**

```
Home Assistant entity
        │  state change
        ▼
mqtt_statestream  ──publishes──▶  Mosquitto broker
                                        │
                              DRADIS subscribes (MQTT)
                                        │
                              cooldown check per entity
                                        │
                              LLM generates alert text
                                        │
                              Telegram message sent
```

DRADIS opens a persistent MQTT connection to the Mosquitto broker and subscribes to the `mqtt_statestream` topics of the selected entities. No HA Supervisor API is required — DRADIS only needs network access to the broker.

---

## Prerequisites

| Component | Role |
|-----------|------|
| **Mosquitto broker** add-on | MQTT broker inside HA |
| **MQTT integration** | Connects HA to Mosquitto |
| **mqtt_statestream** | Publishes entity states to MQTT topics |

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

## Step 3 — Configure mqtt_statestream

`mqtt_statestream` publishes every entity state change to an MQTT topic. Add this to your `configuration.yaml`:

```yaml
mqtt_statestream:
  base_topic: homeassistant
  retain: true
  publish_attributes: false
  publish_timestamps: false
```

| Option | Value | Why |
|--------|-------|-----|
| `base_topic` | `homeassistant` | Must match the **Statestream prefix** in DRADIS MQTT settings |
| `retain: true` | required | Retained messages let DRADIS discover entities immediately on subscribe |
| `publish_attributes` | `false` | Only state values are needed — attributes double the message volume |
| `publish_timestamps` | `false` | Not used by DRADIS |

After editing `configuration.yaml`, go to **Developer Tools → YAML → Check configuration**, then click **Restart** (or **Reload** if your HA version supports partial reload for `mqtt_statestream`).

> **Tip:** You can limit which entities are published by adding an `include` / `exclude` filter:
> ```yaml
> mqtt_statestream:
>   base_topic: homeassistant
>   retain: true
>   include:
>     domains:
>       - binary_sensor
>       - sensor
>       - switch
>       - cover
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

> **Discovery note:** 🔍 Discover subscribes to the broker for 3 seconds and returns all entities that published a retained state. If an entity does not appear, either `retain: true` is not set in `mqtt_statestream`, or the entity has never changed state since statestream was enabled. Use the manual input field in that case: type `sensor.my_sensor` or `sensor/my_sensor` — both formats are accepted.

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

## Metrics

When **Show metrics** is enabled in DRADIS Settings, each Telegram alert generated by an HA Monitor includes a `📊` line with duration, input tokens, and output tokens. Token usage from HA Monitor calls is also included in the `/tokens` totals.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| 🔍 Discover returns empty list | `retain: true` not set, or no entity has changed state yet | Add `retain: true` to `mqtt_statestream`; trigger a state change manually |
| Test connection fails | Wrong host, port, or credentials | Check Mosquitto add-on logs; verify credentials |
| Monitor shows as stopped | Broker unreachable or credentials rejected | Check MQTT settings; DRADIS retries automatically every 15 s |
| Alert sent for every state change | Cooldown too short | Increase **Cooldown (min)** |
| No alert for expected state | Instructions too restrictive, or entity not in the monitor list | Check instructions; re-discover entities |
| Alert in wrong language | Language field not set | Set **Language** in the monitor form |
