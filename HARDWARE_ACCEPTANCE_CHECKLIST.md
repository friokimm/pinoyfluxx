# Pinoyflux Physical Hardware Acceptance Checklist

Use this checklist when the physical Arduino + ESP hardware arrives from the hardware team. Do NOT mark any item verified based solely on virtual simulator runs.

## Pre-Integration Fixes
- [ ] Replace unrelated ESP32-CAM sketch in `../embedded/dht22TESTING/dht22TESTING.ino` with actual DHT22 sensor code inside the unified OOP Sensors library.
- [ ] Confirm `DEVICE_TOKEN` (32+ chars) matches between server `.env` and ESP firmware.
- [ ] Confirm `HOST=0.0.0.0` (for LAN) or active Cloudflare Tunnel (`https://pinoyflux.online`) is reachable from the ESP.

## Telemetry & AUTO Mode Verification
- [ ] ESP sends valid `POST /api/v1/readings` with `"source": "hardware"` and NTP-synchronized `capturedAt`.
- [ ] Dashboard displays **GENUINE HARDWARE** badge (not `TEST DEVICE`) and live PMS7003 PM2.5, SGP30 TVOC (ppb), DHT22 Temp (°C), and Humidity (% RH).
- [ ] Verify missing/disconnected sensor reports JSON `null` (displayed as `--`), never fake `0`.
- [ ] Leave running > 6 minutes with browser closed and verify `Sensor Data Logs` shows 3-minute (`180s`) `periodic` SQLite entries.
- [ ] Calibrate environmental thresholds in `#alerts` and clear `[PROVISIONAL]` flags once verified against real hardware.

## MAINTENANCE Mode Verification
- [ ] Click **Enter MAINTENANCE Mode** and confirm Arduino pauses automatic fan control and sends ACK `reportedMode: "MAINTENANCE"`.
- [ ] Trigger **Check PM2.5 / TVOC / Temp / Humidity / All** and verify fresh physical readings return in ACK.
- [ ] Test manual **OFF / LOW / MAX / AUTO** extractor controls and physically observe fan speed response + ACK confirmation.

## SLEEP & WAKE Verification (Critical Rubric Item)
- [ ] Click **Send SLEEP Command** and confirm Arduino enters `SLEEP_MODE_PWR_DOWN` with `sleep_bod_disable()` before `sleep_cpu()`.
- [ ] Measure/verify reduced current draw on Arduino while ESP stays awake sending `POST /api/v1/device/heartbeat` (`mcuPowerState: "asleep"`).
- [ ] Confirm live sensor readings stop arriving while asleep and dashboard shows last known snapshot.
- [ ] Click **Send WAKE Command** and confirm ESP pulses hardware interrupt pin, Arduino wakes into `AUTO`, and DB `Sleep History` logs exact start time, wake time, and total duration.

## Database Sync & 36-Hour Testing
- [ ] Configure real `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` in `.env`, run `supabase/migrations/001_initial.sql`, and verify live cloud sync.
- [ ] Disconnect internet briefly, verify local SQLite keeps logging, reconnect internet, and verify queued readings + completed sleep sessions sync automatically to Supabase.
- [ ] Complete >= 36 hours of genuine hardware testing sessions tracked in `#testing` and export final PDF & CSV reports.
- [ ] Verify ESP AP portal (`192.168.4.1`) + EEPROM/NVM credential persistence (+5 extra credit).
