# 🏥 AIoT Smart Hospital Queue Monitor

**100% backendless** — ESP8266 publishes live data → GitHub Pages shows it globally.  
No Flask. No Python. No server. No cloud account needed.

---

## Architecture

```mermaid
graph TD
    subgraph Hardware [ESP8266 NodeMCU]
        IR_IN[IR Entry Sensor] --> TE[Token Engine]
        IR_OUT[IR Exit Sensor] --> TE
        RFID[RFID RC522] --> TE
        TE --> AI[On-Device AI Predictor]
        AI --> MQ[MQTT Client]
        AI --> API[Local JSON API]
    end

    subgraph Cloud [Public MQTT]
        MQ -- TCP:1883 --> BR((broker.emqx.io))
    end

    subgraph Client [Web App]
        BR -- WSS:8084 --> UI[GitHub Pages Dashboard]
    end
```

---

## Quick Start

### Step 1 — Hardware

| Component | ESP8266 Pin |
|-----------|-------------|
| RFID SDA  | D8 (GPIO15) |
| RFID SCK  | D5 (GPIO14) |
| RFID MOSI | D7 (GPIO13) |
| RFID MISO | D6 (GPIO12) |
| RFID RST  | D4 (GPIO2)  |
| IR Entry  | D2 (GPIO4)  |
| IR Exit   | D1 (GPIO5)  |

### Step 2 — Arduino Libraries

Install these via **Arduino IDE → Library Manager**:
- `MFRC522` by miguelbalboa
- `ArduinoJson` by bblanchon (v6+)
- `PubSubClient` by Nick O'Leary  ← **new, required for MQTT**

Board package: `ESP8266` (from `http://arduino.esp8266.com/stable/package_esp8266com_index.json`)

### Step 3 — Configure esp_code.ino

Open `esp8266/esp_code.ino` and edit these lines:

```cpp
const char* WIFI_SSID     = "YOUR_WIFI_NAME";      // ← your WiFi
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";   // ← your password

// Make this topic unique — use your own name
const char* MQTT_TOPIC    = "smarthospital/queue/umang/data";
```

> ⚠️ **Important:** Since `broker.emqx.io` is a public broker, anyone who
> knows your topic name can see your data. Use a unique topic.

### Step 4 — Update index.html topic

Open `index.html` and find line:
```javascript
var currentTopic = 'smarthospital/queue/umang/data';
```
Change it to match your MQTT topic exactly.

### Step 5 — Flash ESP8266

1. Select board: `NodeMCU 1.0 (ESP-12E Module)`
2. Select correct COM port
3. Upload `esp_code.ino`
4. Open Serial Monitor (115200 baud) — you should see:
   ```
   [MQTT] ✓ Connected!
   [MQTT] Publishing to topic: smarthospital/queue/data
   [MQTT] ✓ Published 512 bytes
   ```

### Step 6 — Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `hospital-monitor`)
2. Upload `index.html` to the root of the repo
3. Go to **Settings → Pages → Source → Deploy from branch → main**
4. Your dashboard will be live at:
   `https://yourusername.github.io/hospital-monitor/`

That's it. Anyone in the world can view it live.

---

## Files

```
├── index.html              ← GitHub Pages dashboard (MQTT WebSocket)
├── README.md               ← This file
└── esp8266/
    └── esp_code.ino        ← Arduino sketch (MQTT + local server)
```

---

## Features

| Feature | Description |
|---------|-------------|
| **Token System** | 5 concurrent tokens, 10s RFID verification window |
| **IR Edge Detection** | Falling-edge only — no false triggers from stationary objects |
| **RFID Verification** | RC522 — patient must scan within 10s of entry |
| **AI Wait Prediction** | Weighted model: 60% current + 30% historical + 10% pressure |
| **Anomaly Detection** | Z-score based statistical anomaly flagging |
| **MQTT Publishing** | Every 2 seconds to free public broker |
| **Local Web Server** | `/api` JSON endpoint on LAN |
| **Live Dashboard** | GitHub Pages, updates every MQTT message (~2s) |
| **No Backend** | Zero servers, zero cloud accounts required |

---

## MQTT Details

| Setting | Value |
|---------|-------|
| Broker | `broker.emqx.io` |
| ESP8266 port | `1883` (TCP) |
| Browser port | `8084` (WSS) |
| Protocol | MQTT v3.1.1 |
| QoS | 0 (fire and forget) |
| Publish interval | 2 seconds |

**Alternative free brokers** (if emqx is slow):
- `test.mosquitto.org` — port 1883 / WSS 8081
- `broker.hivemq.com` — port 1883 / WSS 8884

To switch broker, change `MQTT_SERVER` in the `.ino` and update the 
`mqtt.connect(...)` URL in `index.html`.

---

## Troubleshooting

**ESP8266 not connecting to MQTT**
- Check WiFi credentials
- Check Serial Monitor for MQTT state codes:
  - `-2` = server unreachable (firewall/port block)
  - `-4` = timeout (broker overloaded, try again)
  - `5`  = unauthorized (shouldn't happen with public broker)

**Dashboard shows "Waiting for ESP8266 data"**
- Verify MQTT topic in `.ino` matches `index.html` exactly
- Check ESP8266 serial monitor — should say `✓ Published`
- Try opening browser console (F12) for MQTT connection errors

**RFID not reading**
- Check SPI wiring (SDA → D8, SCK → D5, MOSI → D7, MISO → D6, RST → D4)
- RFID module needs 3.3V (NOT 5V — will damage it)
- Run `rfid.PCD_DumpVersionToSerial()` check in serial monitor

---

## Live Demo Flow

1. Person walks past **entry IR** → Token #1 created (amber, countdown starts)
2. Person scans **RFID card** within 10 seconds → Token turns green (VERIFIED)
3. Person walks past **exit IR** → Oldest verified token removed
4. If no RFID scan within 10s → Token expires, crowd count reverts
5. Dashboard updates every ~2 seconds via MQTT

---

*Built with ESP8266 · MFRC522 · PubSubClient · ArduinoJson · MQTT.js · GitHub Pages*
