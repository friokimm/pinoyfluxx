# CpE 414 Final Examination Demonstration Checklist

## Before Defense Day
1. Verify `.env` is configured (`DEVICE_TOKEN`, `LOG_INTERVAL_SECONDS=180`, `PORT=8001`, `ENABLE_DEV_SIMULATOR=false`, optional `SUPABASE_URL` & `SUPABASE_SERVICE_ROLE_KEY`, `NODE_ENV=production` during genuine hardware demo).
2. Run `npm.cmd test` and confirm all automated tests pass (12/12).
3. Verify SQLite database exists at `data/pinoyflux.sqlite` and create a fresh pre-demo backup in **Settings**.
4. Verify your local Admin and Viewer accounts work offline without internet via `/login`.
5. Verify Supabase cloud dashboard shows synced tables (`sensor_readings`, `sleep_sessions`, `testing_sessions`, `alerts`).

## Live Demonstration Walkthrough (Instructor Rubric Order)
1. **Mandatory Login & RBAC (+2 Extra Credit)**: Open `http://127.0.0.1:8001` -> show automatic server redirect to `/login` -> attempt direct `/#settings` URL (blocked -> `/login`) -> sign in as Viewer (hardware controls disabled, monitoring/reports accessible) -> Sign out -> Sign in as Admin -> show Audit Trail entry in **Settings**.
2. **AUTO Mode**: Show **Overview** and **AUTO Mode** updating automatically, sensor units (`µg/m³`, `ppb`, `°C`, `% RH`), reported extractor state, threshold recommendations, and 3-minute DB log table.
3. **MAINTENANCE Mode**: Open **Maintenance** -> click **Enter Maintenance Mode** (show confirmed pause of auto mode) -> run individual **Sensor Check** -> test manual **Extractor** states (`OFF`/`LOW`/`MAX`/`AUTO Policy`) showing pending -> acknowledged status.
4. **SLEEP Mode**: Open **Sleep & Wake** -> click **Send SLEEP Command** (confirm dialog) -> show Arduino `ASLEEP` while ESP heartbeat stays `ONLINE`, last-known sensor snapshot, and DB historical sensor logs -> wait 1–2 minutes -> click **Send WAKE Command** -> show return to `AUTO` and completed entry in **Sleep & Wake Session History** with start time, wake time, and duration.
5. **Offline + Online Database Auto-Sync**: Disconnect internet while keeping local Wi-Fi/LAN up -> show website + SQLite logging continue uninterrupted with `Queued` incrementing -> reconnect internet -> show automatic sync draining queue to `0` and records appearing in Supabase.
6. **36-Hour Testing & PDF Reports (+3 Extra Credit)**: Open **Testing Sessions** showing accumulated genuine hours -> open **Reports** and download live **Sensor PDF**, **Sleep PDF**, and **System Performance PDF** + CSV.
7. **Proposed Extra Credit (+5 Analytics / +5 Alerts)**: Show **Analytics** (hourly/daily trends, exceedances, Pearson correlations) and **Incidents** (acknowledge/resolve incidents, configurable thresholds), plus **Device Network & EEPROM Variables** coordination with the hardware team.
