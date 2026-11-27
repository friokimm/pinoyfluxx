# Pinoyflux Virtual Hardware Simulator Guide (Development Only)

## Purpose

Because physical Arduino + ESP hardware assembly is handled separately by the hardware team, `tools/virtual-device.js` provides an isolated development-only virtual Pinoyflux device that speaks the exact bidirectional HTTP hardware protocol (`POST /api/v1/readings`, `POST /api/v1/device/heartbeat`, `POST /api/v1/device/commands/:id/ack`).

## Safety & Integrity Guardrails

- Strictly tags every reading, heartbeat, and acknowledgment with `"source": "test"`.
- Requires `NODE_ENV !== 'production'` **and** `ENABLE_DEV_SIMULATOR=true` in `.env` on both the server and simulator CLI.
- The backend rejects `"source": "test"` payloads with HTTP `403` when `NODE_ENV=production` or when `ENABLE_DEV_SIMULATOR` is not `true`.
- Supports an optional dedicated `SIMULATOR_TOKEN` (32+ chars) in `.env`:
  - When `SIMULATOR_TOKEN` is configured, the simulator uses it automatically and the backend restricts that token exclusively to `source: "test"` (it can never submit `source: "hardware"`), while `DEVICE_TOKEN` is restricted exclusively to genuine hardware.
  - When `SIMULATOR_TOKEN` is omitted in development with `ENABLE_DEV_SIMULATOR=true`, the simulator falls back to `DEVICE_TOKEN` with a console notice recommending a separate `SIMULATOR_TOKEN`.
- Dashboard visibly marks simulated data as **TEST DEVICE (SIMULATED)** and PDF/CSV reports banner it as simulated data.
- Simulated testing sessions are strictly excluded from the **36-hour genuine hardware** validation progress counter.
- The website NEVER automatically falls back to simulation when real hardware disconnects.

## How to Run on Windows (PowerShell)

1. In `.env`, ensure:
   - `NODE_ENV=development`
   - `ENABLE_DEV_SIMULATOR=true`
   - `DEVICE_TOKEN` is set (minimum 32 characters), and optionally `SIMULATOR_TOKEN` (recommended, separate 32+ character secret).
2. Start the Express server in Terminal 1:
   ```powershell
   Set-Location -LiteralPath 'C:\Users\Admin\Downloads\Pinoyfluxx\Pinoyflux'
   npm.cmd start
   ```
3. Start the simulator in Terminal 2:
   ```powershell
   Set-Location -LiteralPath 'C:\Users\Admin\Downloads\Pinoyfluxx\Pinoyflux'
   npm.cmd run sim
   ```

## Interactive Simulator Commands

Type any of the following in the simulator terminal and press Enter:

- `normal` — Normal ambient soldering bench air (PM2.5 ~12 µg/m³, TVOC ~110 ppb)
- `solder` — Moderate soldering plume (PM2.5 ~48 µg/m³, TVOC ~680 ppb -> warning alert)
- `critical` — Heavy fume spike (PM2.5 ~125 µg/m³, TVOC ~1850 ppb -> critical alert)
- `warming` — Simulates PMS7003/SGP30 warming up (`null` sensor readings)
- `invalid` — Sends an invalid sensor reading (`pm25: -42`, `humidity: 145`) to verify rejection & invalid-data incident
- `set pm25=40 tvoc=620 temp=30 hum=58` — Custom sensor values
- `disconnect` — Stops heartbeats and telemetry to verify offline detection
- `reconnect` — Reconnects with a fresh `bootId`
- `fail-next` — Next command from the website returns a simulated `error` ACK
- `timeout-next` — Next command is ignored so the server exercises command timeout handling
- `status` — Prints current simulator mode, fan state, and values
- `quit` — Stops the simulator cleanly

## Testing Operating Modes With the Simulator

1. Open `http://127.0.0.1:8001` and sign in as an Administrator on `/login`.
2. Verify **Overview** and **AUTO Mode** show live simulated readings (`TEST DEVICE (SIMULATED)`), recommendations, and periodic 3-minute DB logs.
3. Open **Maintenance**, click **Enter Maintenance Mode**, wait ~3s for the simulator ACK, then test **Check All Sensors / PM2.5** and manual **OFF / LOW / MAX / AUTO Policy** extractor controls.
4. Open **Sleep & Wake**, click **Send SLEEP Command** (confirm in dialog), verify MCU transitions to `ASLEEP` while ESP stays `ONLINE (AWAKE)` with last-known snapshot & historical sensor logs visible, then click **Send WAKE Command** and verify the completed sleep session appears in Sleep & Wake Session History and returns to `AUTO`.

> **Reminder**: Passing simulator tests proves **software-side readiness only** — it does not verify physical Arduino `SLEEP_MODE_PWR_DOWN`, BOD disable, or physical interrupt wiring.
