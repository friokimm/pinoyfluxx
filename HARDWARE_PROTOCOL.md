# Pinoyflux Bidirectional Hardware Communication Protocol (Proposed v1.1)

> **Status**: Proposed software contract — ready for firmware integration and confirmation with the Pinoyflux hardware team. Physical Arduino/ESP firmware verification remains pending until hardware assembly is complete.

## 1. Architecture Overview

Per the official CpE 414 Final Output specification:
- **Arduino** (Pro Mini / Nano / Uno) manages PMS7003, SGP30, DHT22, extractor fan control, and `SLEEP_MODE_PWR_DOWN` with BOD disabled (`sleep_bod_disable()`).
- **ESP Module** (ESP-01 / ESP8266 / ESP32) remains awake on Wi-Fi, communicates with the Pinoyflux Node.js server over HTTP/HTTPS, relays readings/heartbeats/ACKs, and wakes the Arduino via a **hardware interrupt pin** when a `WAKE` command arrives.
- **Note on Existing Embedded Folder**: `../embedded/PMS7003testing` and `../embedded/sgpp30testing` confirm PMS7003 (SoftwareSerial D10) and SGP30 (I2C A4/A5, TVOC in ppb). Note that `../embedded/dht22TESTING/dht22TESTING.ino` currently contains an unrelated ESP32-CAM sketch and must be replaced by the hardware team with actual DHT22 firmware.

## 2. Authentication & Local Network Configuration

All device-to-server requests require:
- `Content-Type: application/json`
- `Authorization: Bearer <DEVICE_TOKEN>` (minimum 32-character random secret stored in server `.env`, never in `public/` or Git).

Server endpoints:
- **Local LAN (offline-capable)**: `http://<HOST_LAN_IP>:8001` (set `HOST=0.0.0.0` in `.env` when receiving requests over local Wi-Fi/hotspot; keep `127.0.0.1` when strictly behind local Cloudflare Tunnel).
- **Public HTTPS (Cloudflare Tunnel)**: `https://pinoyflux.online` (use verified TLS certificates; do not disable certificate checks).

## 3. Exact Hardware API Endpoints

### 3.1 Live Sensor Data Ingestion
- **Endpoint**: `POST /api/v1/readings`
- **Cadence**: Every 5–10 seconds while awake. Backend automatically flags every 180-second (3-minute) interval as `record_kind = "periodic"` in SQLite.
- **Request JSON**:
```json
{
  "schemaVersion": 1,
  "deviceId": "workstation-01",
  "source": "hardware",
  "bootId": "boot-20261126-a1b2",
  "sequence": 42,
  "capturedAt": "2026-11-26T14:30:00.000Z",
  "pm25": 14.2,
  "temperature": 28.1,
  "humidity": 55.4,
  "gas": { "model": "SGP30", "unit": "ppb", "value": 115 },
  "fan": { "mode": "AUTO" },
  "systemMode": "AUTO"
}
```
- **Sensor Rules**:
  - `pm25`: PMS7003 atmospheric PM2.5 in `µg/m³` (`0`–`10000`, or `null` if warming/missing).
  - `gas`: SGP30 processed TVOC in `ppb` (`0`–`60000`, or `null` if warming/missing). Do not send raw signals or eCO2 here.
  - `temperature`: DHT22 in `°C` (`-40`–`125`, or `null`).
  - `humidity`: DHT22 in `% RH` (`0`–`100`, or `null`).
  - `fan.mode`: Actual extractor state reported by firmware: `OFF`, `LOW`, `MAX`, `AUTO`, or `UNKNOWN`.
  - `systemMode`: Current operating mode: `AUTO`, `MAINTENANCE`, or `SLEEP`.
  - `capturedAt`: ISO-8601 UTC timestamp synchronized via NTP (must be within ±30 seconds of server time).
- **Responses**: `201` accepted (`{"accepted":true,"id":"...","recordKind":"periodic|live"}`); `400` validation error; `401` invalid token; `403` simulated source blocked in production; `409` duplicate/out-of-order sequence or retired `bootId`; `413` payload > 8 KB; `415` wrong content-type; `503` token unconfigured.

### 3.2 Buffered Historical Ingestion (Offline Hardware Recovery)
- **Endpoint**: `POST /api/v1/readings/batch`
- **Purpose**: Upload buffered readings collected while the local server or Wi-Fi was temporarily unreachable (up to 200 readings per request; max 128 KB). Older `capturedAt` timestamps are accepted; future timestamps are rejected; duplicates are safely skipped via `(deviceId, bootId, sequence)`. Buffered historical rows do **not** overwrite the active `bootId` or current live device state.
- **Request JSON**: `{"readings": [ { ...same schema as /api/v1/readings... } ]}`
- **Response (`201`)**: `{"acceptedCount": 5, "duplicateCount": 1, "rejectedCount": 0, ...}`
- **Note on Device Authentication & Simulator Isolation**: Hardware devices authenticate strictly with `Authorization: Bearer <DEVICE_TOKEN>` and never require browser login cookies or CSRF tokens. In development, an optional separate `SIMULATOR_TOKEN` may be configured strictly for `source: "test"`; simulator tokens are rejected (`403`) if they attempt to submit `source: "hardware"`.

### 3.3 ESP Heartbeat & Command Polling
- **Endpoint**: `POST /api/v1/device/heartbeat` (or `GET /api/v1/device/commands` for poll-only)
- **Cadence**: Every 3–10 seconds **including while the Arduino is in `SLEEP_MODE_PWR_DOWN`** so the website knows the ESP is online and ready to deliver `WAKE`.
- **Request JSON**:
```json
{
  "deviceId": "workstation-01",
  "source": "hardware",
  "firmwareVersion": "1.0.0",
  "systemMode": "SLEEP",
  "fanMode": "OFF",
  "mcuPowerState": "asleep",
  "apConfig": {
    "staSsid": "PSU-CEA-Lab",
    "serverUrl": "https://pinoyflux.online",
    "apModeSupported": true,
    "eepromVersion": "v1",
    "logIntervalSeconds": 180
  }
}
```
> **Security Rule**: Never include Wi-Fi passwords in `apConfig`, heartbeats, or logs.
- **Response (`200`)**:
```json
{
  "ok": true,
  "serverTime": "2026-11-26T14:35:00.000Z",
  "deviceId": "workstation-01",
  "commands": [
    {
      "commandId": "f9a1c8e2-...",
      "commandType": "WAKE",
      "payload": { "targetMode": "AUTO" },
      "createdAt": "2026-11-26T14:34:58.000Z",
      "expiresAt": "2026-11-26T14:35:28.000Z"
    }
  ]
}
```

### 3.4 Command Acknowledgment
- **Endpoint**: `POST /api/v1/device/commands/:commandId/ack`
- **Important**: The website NEVER marks a mode change, actuator action, sleep transition, or wake-up as confirmed until this ACK arrives with `"status": "ok"`.
- **Request JSON**:
```json
{
  "source": "hardware",
  "status": "ok",
  "reportedMode": "AUTO",
  "reportedFanMode": "AUTO",
  "reportedMcuState": "awake",
  "message": "Arduino woken via INT0 and returned to AUTO.",
  "acknowledgedAt": "2026-11-26T14:35:01.000Z",
  "result": null
}
```
- For `SENSOR_CHECK`, include fresh readings inside `"result": { "sensor": "all", "pm25": 14.2, "tvoc": 115, "temperature": 28.1, "humidity": 55.4 }`.
- **Duplicate ACKs**: Handled idempotently (`{"duplicate": true, ...}`).

## 4. Command Types & Expiration Rules

| `commandType` | Payload Example | Device Behavior |
|---|---|---|
| `SET_MODE` | `{"mode":"AUTO"}` or `{"mode":"MAINTENANCE"}` | Switch Arduino mode enum (`AUTO` / `MAINTENANCE`). Pause automatic fan logic during `MAINTENANCE`. |
| `SENSOR_CHECK` | `{"sensor":"all"\|"pm25"\|"tvoc"\|"temperature"\|"humidity"}` | Read requested sensor immediately and return values in ACK `result`. |
| `SET_FAN` | `{"fanMode":"OFF"\|"LOW"\|"MAX"\|"AUTO"}` | Allowed **only** in confirmed `MAINTENANCE` mode. |
| `SLEEP` | `{"mode":"SLEEP"}` | ESP instructs Arduino to power down sensors, call `set_sleep_mode(SLEEP_MODE_PWR_DOWN)`, `sleep_bod_disable()`, `sleep_cpu()`, and sends ACK with `reportedMcuState: "asleep"`. |
| `WAKE` | `{"targetMode":"AUTO"}` | ESP pulses Arduino hardware interrupt pin (`INT0`/`INT1`), waits for Arduino ready signal in `AUTO`, and sends ACK with `reportedMode: "AUTO"`, `reportedMcuState: "awake"`. |
| `UPDATE_CONFIG` | `{"staSsid":"...","serverUrl":"...","logIntervalSeconds":180}` | Optional EEPROM/NVM update for non-secret settings; Wi-Fi password stays on local ESP AP portal (`192.168.4.1`). |

- **Expiration & Timeout**: Commands expire automatically after 30 seconds (`expiresAt`) and are never replayed after reconnect. Superseded pending mode/fan commands are automatically cancelled.

## 5. Quick Teammate Integration Checklist (To Confirm With Hardware Team)

1. Confirm exact microcontroller pair (Arduino Pro Mini + ESP-01, Nano + ESP-01, or Uno + ESP8266/ESP32) and interrupt wake pin.
2. Confirm exact extractor fan driver states (`OFF`, `LOW`, `MAX`, `AUTO`) and whether PWM or relay stages are used.
3. Replace unrelated ESP32-CAM sketch in `embedded/dht22TESTING/dht22TESTING.ino` with actual DHT22 driver inside the unified OOP Sensors library.
4. Confirm calibrated PM2.5, TVOC, Temperature, and Humidity alert thresholds (currently marked `[PROVISIONAL]` in the web app).
5. Confirm ESP AP portal (`192.168.4.1`) + EEPROM/NVM variable list for the +5 extra-credit feature.
