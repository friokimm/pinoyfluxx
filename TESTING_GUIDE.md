# Pinoyflux Testing Guide & 36-Hour Examination Protocol

## 1. Automated Software Quality Assurance (`npm test`)

Run the complete automated test suite from `pinoyflux/Pinoyflux`:
```powershell
npm test
```

Covered suites:
- `tests/server.test.js` — Device token authentication, schema validation, replay/sequence protection, 30s freshness window, missing credentials safety.
- `tests/database-sync.test.js` — SQLite persistence across server restarts, 180s periodic logging cadence, offline buffered batch ingestion, live SQLite backup creation, offline-to-online Supabase sync queue with outage retry/backoff, and re-sync of completed sleep sessions.
- `tests/modes-simulator.test.js` — Bidirectional AUTO, MAINTENANCE (on-demand sensor check + manual fan control + lock enforcement), SLEEP/WAKE lifecycle, sleep duration calculation, command failure, command timeout, duplicate ACK idempotency, RBAC enforcement, and production simulator blocking.
- `tests/extra-features.test.js` — First-run admin setup, login rate limiting (429), threshold alert creation & hysteresis auto-resolution, environmental analytics (min/max/avg, exceedances, Pearson correlation), 36-hour testing session tracker & overlap rejection, PDF 1.4 report generation (sensor/sleep/testing), and CSV export.
- `tests/client.test.js` — Frontend telemetry rendering, offline clearing, SLEEP display, missing sensor (`--`) handling, server-unavailable error state, and simulated data labeling.

## 2. Official 36-Hour Hardware Testing Procedure

Per `CpE 414 Final Output.pdf` (Section 9 — 20 points):
- **Required Total Duration**: `>= 36 hours` of genuine physical hardware operation.
- **Required Logging Interval**: `3 minutes` (`180 seconds`) for full 20/20 points (4–5 minutes earns 18/20).
- **Multi-Session Rule**: Testing does not need to be continuous; multiple sessions (e.g., 5–8 hours/day) accumulate automatically.

Steps when hardware is ready:
1. Ensure `.env` has `LOG_INTERVAL_SECONDS=180` and hardware firmware sends `"source": "hardware"`.
2. Start the server (`npm start`) and verify genuine hardware readings appear on `#overview`.
3. Open **Testing Sessions (36h)** (`#testing`), select **Genuine Physical Hardware**, enter a descriptive session title (e.g., `Day 1 Bench Run`), and click **Start Session**.
4. Keep the hardware and local backend server running during the session; SQLite logs every 180 seconds automatically even if the browser closes.
5. Click **End Session** when finishing the run. Pinoyflux computes actual duration, actual vs expected 3-minute logs, and missing intervals.
6. Export **Report Generator -> 36-Hour Testing Sessions (PDF)** and **Sensor Reading Logs (PDF/CSV)** plus **Sleep Duration History (PDF)** for Chapter 9 of the final examination manual.

> **Academic Integrity Rule**: Never start a `"hardware"` session with simulated data or manually fabricate timestamps. Simulated `"test"` sessions are tracked separately and excluded from the 36-hour genuine counter.
