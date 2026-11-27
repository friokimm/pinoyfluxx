# Pinoyflux — Agent Handoff Document (Antigravity <-> Codex)

Last Updated: 2026-11-27

## 1. Current Project Phase

- **Phase**: Recovery, Security & Mandatory Login Upgrade, Industrial UI/UX Refinement, Academic De-Branding, Automated Regression Suite, and Live Chromium Browser QA **COMPLETE**.
- **Canonical Project Root**: `C:\Users\Admin\Downloads\Pinoyfluxx\Pinoyflux`
- **Verified Runtime**: Node.js `v24.19.0`, npm `11.17.0`, Windows PowerShell `5.1.26100.10068`.
- **Safe Checkpoints**:
  - Transfer backup (original Drive copy, SHA-256 verified): `C:\Users\Admin\Downloads\Pinoyfluxx\Pinoyflux-transfer-backup-20261127\Pinoyflux (1)`
  - Pre-upgrade source checkpoint: `C:\Users\Admin\.gemini\antigravity\brain\40b7291b-d26a-410c-b5bc-e0e6d73afa29\scratch\pinoyflux-pre-upgrade-backup`
- **Primary Database State (`data/pinoyflux.sqlite`)**: Clean (0 QA users, 0 QA readings). All automated tests and live browser QA ran strictly against isolated temporary SQLite databases.

## 2. Completed Tasks & Verified Functionality

### A. Project Transfer & Runtime Recovery
- Confirmed `C:\Users\Admin\Downloads\Pinoyfluxx\Pinoyflux` contains zero residual `(1)` filenames or directories (all 46 source/doc files verified complete against `Pinoyflux (1)`).
- Added `"engines": { "node": ">=24.0.0" }` and `"create-admin"` script to `package.json`.
- Preserved local `.env` (with existing 64-char `DEVICE_TOKEN`) untouched and updated `.env.example` with optional `SIMULATOR_TOKEN` and `SETUP_TOKEN`.

### B. Mandatory Dedicated Login Page & Server-Side Auth Hardening
- Replaced the Welcome Gate + Guest Read-Only mode + Auth Modal with a dedicated full-screen login page (`public/login.html`, `public/login.js`) served at `/login`.
- Server-side route protection in `src/index.js`:
  - Unauthenticated requests to `/`, `/index.html`, or any non-asset GET route redirect `302 -> /login` with `Cache-Control: no-store, no-cache, must-revalidate, private`.
  - Authenticated requests to `/login` redirect `302 -> /`.
  - All monitoring, history, logs, sleep-sessions, analytics, thresholds, alerts, testing-sessions, health, sync-status, and PDF/CSV report API endpoints require valid server-side sessions (`auth.requireAuth`).
  - All mutating Admin endpoints and logout enforce per-session HMAC-SHA256 CSRF token validation (`X-CSRF-Token`, persisted secret in `system_metadata`) and same-origin checks (`Origin` / `Sec-Fetch-Site`).
  - Added `Content-Security-Policy` (`script-src 'self'`), `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, and `Referrer-Policy`.
  - Added browser `pageshow` (`event.persisted`) session re-check and automatic `401 -> /login?expired=1` redirection in `public/live-source.js` and `public/script.js`.
- **Authorized First-Time Administrator Setup**:
  - `src/services/auth.js` explicitly blocks `POST /api/v1/auth/setup` over proxied/Cloudflare-Tunnel requests (`CF-Connecting-IP`, `CF-Ray`, `X-Forwarded-For`, `Forwarded`, non-loopback `Host`) even when reaching `127.0.0.1`.
  - Requires a valid Setup Authorization Code (printed once to the local server terminal on boot, or set via `SETUP_TOKEN`), rate-limited on failures, and permanently disabled (`409`) once the first user exists.
  - Added offline CLI provisioning utility `tools/create-admin.js` (`npm run create-admin`).
- **Hardware Token Independence & Simulator Isolation**:
  - Hardware endpoints (`POST /api/v1/readings`, `POST /api/v1/readings/batch`, `POST /api/v1/device/heartbeat`, `GET /api/v1/device/commands`, `POST /api/v1/device/commands/:id/ack`) remain strictly Bearer-token authenticated and independent of browser sessions.
  - Enforced `ENABLE_DEV_SIMULATOR=true` (and `NODE_ENV !== 'production'`) on both server and simulator CLI.
  - Added optional `SIMULATOR_TOKEN` strictly scoped to `source="test"`, preventing simulator credentials from ever submitting `source="hardware"`.
- **Bugfix in `src/services/logger.js`**:
  - Fixed a bug where buffered historical ingestion (`POST /api/v1/readings/batch`, `record_kind = 'buffered'`) overwrote `devices.last_boot_id` and `devices.last_sequence`, which could reject subsequent live readings from the active boot with `409 Retired bootId`.

### C. Premium Liquid Glass Industrial UI/UX & Zero Academic Branding
- Upgraded `public/styles.css`, `public/index.html`, `public/login.html`, `public/login.js`, `public/navigation.js`, and `public/script.js` and added `public/motion-ui.js` and `public/charts.js` to implement an original Pinoyflux design system documented in `DESIGN_SYSTEM.md` (combining selective Apple Liquid Glass navigation/overlay materials, Linear typography restraint, Grafana interactive visualization, IBM Carbon solid high-contrast telemetry surfaces, and Untitled UI form ergonomics).
- Bundled 100% free, open-source assets locally for full offline operation under strict CSP (`'self'`): `Inter` & `IBM Plex Mono` `.woff2` fonts (`public/fonts/`), **Lucide** icons (`public/vendor/lucide.min.js`), **Motion Free** (`public/vendor/motion.js`), and **Apache ECharts 6.1.0** (`public/vendor/echarts.common.min.js`).
- Removed all academic/university/course/rubric text from `public/*`, `src/services/pdf.js`, `src/services/testing.js`, and `tools/virtual-device.js`.
- Preserved all 10 operational views under refined navigation (`MONITORING`: Overview, AUTO Mode, Maintenance, Sleep & Wake; `DATA MANAGEMENT`: Data Logs, Analytics, Incidents, Testing Sessions, Reports; `SYSTEM`: Settings, Sign out) with a Motion Free spring-animated sliding active navigation pill, `document.startViewTransition` SPA route transitions, per-sensor threshold zone meters, and frosted `@starting-style` native `<dialog>` confirmations.
- Upgraded Sleep & Wake view to display MCU/ESP state, 5-cell last-known pre-sleep sensor snapshot, Sleep & Wake Session History table, AND Database-Backed Historical Sensor Logs table.
- Added multi-sensor ECharts trend switchers (`PM2.5`, `TVOC`, `Temp`, `Humidity`) with dashed Warning/Critical `markLine` thresholds & glass tooltips on Overview and Analytics, Analytics date-range comparison deltas, Incidents `Warn Min`/`Crit Min` + `Calibrated` toggle, Maintenance Mode Transition History, Change Password + Admin Enable/Disable user controls, and Admin `Clear Simulated Data` button strictly scoped to `source='test'`.

## 3. Files Added or Modified

- **Added**:
  - `public/login.html` — Dedicated full-screen login & authorized initial setup page
  - `public/login.js` — Login/setup controller with password visibility toggle, validation, and loading/error states
  - `tools/create-admin.js` — Offline CLI utility for local Admin/Viewer provisioning
  - `tests/auth-security.test.js` — Regression tests for dedicated login, server-side route/API protection, session expiry, logout, CSRF, Viewer RBAC, and reverse-proxy/Cloudflare setup blocking
- **Modified**:
  - `package.json` — Added `engines.node >= 24.0.0` and `create-admin` script
  - `.env.example` — Added documented `SIMULATOR_TOKEN` and `SETUP_TOKEN`, aligned `ENABLE_DEV_SIMULATOR` guidance
  - `src/services/auth.js` — Added persistent HMAC CSRF tokens, same-origin check, active-user session join, proxy/tunnel detection, and setup authorization code verification
  - `src/index.js` — Enforced `auth.requireAuth` across all monitoring/report APIs, `auth.requireCsrf` on mutations, server-side `/` -> `/login` redirect with no-cache headers, CSP, `SIMULATOR_TOKEN` + `ENABLE_DEV_SIMULATOR` enforcement, and local setup code console banner
  - `src/services/logger.js` — Prevented buffered historical backfills from overwriting live `devices.last_boot_id` / state
  - `src/services/pdf.js` — Removed academic branding from PDF headers/subtitles, updated palette to match industrial slate/cyan
  - `src/services/testing.js` — Removed academic reference from API progress note
  - `tools/virtual-device.js` — Added `SIMULATOR_TOKEN` support, `ENABLE_DEV_SIMULATOR=true` CLI check, removed university string from default simulated SSID
  - `public/index.html`, `public/styles.css`, `public/script.js`, `public/navigation.js`, `public/live-source.js` — Full UI/UX industrial refinement, academic removal, CSRF client support, 401 redirect, native `<dialog>`, pagination, and Sleep sensor history
  - `tests/server.test.js`, `tests/database-sync.test.js`, `tests/modes-simulator.test.js`, `tests/extra-features.test.js`, `tests/client.test.js` — Updated for mandatory auth/CSRF/simulator enforcement and added academic-branding & backup-restore regression assertions
  - Documentation files: `MASTER_INSTRUCTIONS.md`, `HANDOFF.md`, `PROJECT_STATUS.md`, `README.md`, `SIMULATOR_GUIDE.md`, `REQUIREMENTS.md`, `RUBRIC_COMPLIANCE.md`, `DEMO_CHECKLIST.md`, `HARDWARE_PROTOCOL.md`, `docs/EXAM_DOCUMENTATION_CHAPTERS_6_TO_10.md`

## 4. Existing Functionality Preserved

- Built-in `node:sqlite` (WAL mode, 15 tables, `001_initial.sql`, transactions, `VACUUM INTO` backups, integrity-checked restore).
- `src/db/supabase.js` + `supabase/migrations/001_initial.sql` + `src/services/sync.js` persistent retry/backoff queue & idempotent upserts.
- All 3 mandatory operating modes (AUTO, MAINTENANCE, SLEEP/WAKE) and all 10 website views.
- Independent 180-second backend logging, buffered batch ingestion, replay/sequence protection, and hardware Bearer endpoints.
- All extra features (Secure Login +2, EEPROM/AP panel +5 protocol, PDF/CSV reports +3, Analytics +5 proposed, Alerts/Incidents +5 proposed, 36-hour Testing Session Tracker).
- Embedded firmware sketches were NOT modified.

## 5. Verification Results (Honest Classification)

### Automated Software Verification (`npm test`)
- **Command**: `npm.cmd test` (`node --test tests/*.test.js`)
- **Result**: **13 passed, 0 failed, 0 skipped** across 6 test files (~2.0s).
- **CLI Verification**: Tested `node tools/create-admin.js` on an isolated temporary SQLite file — succeeded cleanly.

### Live Browser & Accessibility Verification (Playwright Core + `@axe-core/playwright`)
- **Execution**: Launched real local Google Chrome (`C:\Program Files\Google\Chrome\Application\chrome.exe`) via `playwright-core` + `@axe-core/playwright` against an isolated QA server on `http://127.0.0.1:8003` + running virtual simulator (`tools/virtual-device.js`).
- **Result**: **44/44 interactive browser & accessibility checks PASSED**, **0 `axe-core` WCAG 2.1 AA violations across all 8 audited views** (`login-initial-setup`, `login-standard`, `overview`, `maintenance`, `sleep`, `analytics`, `incidents`, `settings`), **0 external CDN requests** (100% self-hosted offline), **0 unexpected console/page/HTTP errors**, and **0px horizontal overflow** across `1440×900`, `1280×800`, `768×1024`, and `390×844`.
- **Visual Review**: Archived 11 baseline "before" screenshots and inspected all 11 matching "after" screenshots directly; caught and fixed leading icon padding specificity on `/login` inputs and horizontal table padding inside the half-width User Accounts panel.

### Live Cloud Database Verification (Supabase PostgreSQL)
- **Status**: **VERIFIED LIVE** on November 27, 2026 against the user's Supabase project (`supabase/migrations/001_initial.sql` applied; `Enable Data API` + RLS active; backend credentials stored strictly in local `.env`).
- **Verification Evidence**: `supabase.healthCheck()` returned `healthy / Connected to Supabase PostgreSQL`; `sync.processBatch()` automatically drained **18 previously offline-queued local SQLite records -> 0 pending, 0 failed, 18 synced**, and live queries confirmed HTTP `200` with synced rows present in Supabase cloud tables (`audit_logs`, etc.).
- **Note**: `src/db/supabase.js` supports both modern Supabase `sb_secret_*` keys (`apikey` header) and legacy `service_role` JWTs (`apikey` + `Authorization: Bearer`), and automatically normalizes trailing `/rest/v1/` paths on `SUPABASE_URL`.

### External / Pending Verification (NOT Yet Verified)
1. **Physical Hardware Verification**: Arduino `SLEEP_MODE_PWR_DOWN` + BOD disable, ESP interrupt wake-up, real PMS7003/SGP30/DHT22 calibration, ESP AP (`192.168.4.1`) + EEPROM firmware (+5), and genuine 36-hour physical hardware run await physical hardware delivery from teammates.
2. **Official Exam Manual Assembly**: Official `CpE 414 Final Output.pdf` was supplied and cross-checked in-session; final Long Bond (`8.5" × 13"`, Calisto MT) manual assembly with screenshots, Git link, genuine 36-hour logs, and Chapter 11 Weekly Progress remains to be finalized by the group.

## 6. Environment Variable Names (No Secrets)

- `PORT`, `HOST`, `NODE_ENV`
- `DEVICE_ID`, `DEVICE_TOKEN`, `SIMULATOR_TOKEN` (optional, recommended for dev simulator isolation)
- `SQLITE_PATH`, `LOG_INTERVAL_SECONDS`
- `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `VIEWER_USERNAME`, `VIEWER_PASSWORD`, `SESSION_TTL_HOURS`, `SETUP_TOKEN` (optional)
- `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SYNC_INTERVAL_MS`
- `ENABLE_DEV_SIMULATOR` (`true` required locally to run `npm run sim`; always ignored/blocked in `production`)

## 7. Exact Windows Startup & Simulator Commands (PowerShell)

### Start Main Application
```powershell
Set-Location -LiteralPath 'C:\Users\Admin\Downloads\Pinoyfluxx\Pinoyflux'
npm.cmd test
npm.cmd start
```
1. Open `http://127.0.0.1:8001` (redirects automatically to `http://127.0.0.1:8001/login`).
2. On first boot (empty `users` table), copy the **One-Time Setup Authorization Code** displayed in the PowerShell startup console into the Setup form to create your Administrator account (or run `npm.cmd run create-admin` locally).

### Start Virtual Hardware Simulator (Development Only)
1. Set `ENABLE_DEV_SIMULATOR=true` (and optionally a separate 32+ char `SIMULATOR_TOKEN`) in `.env`, then restart `npm.cmd start`.
2. In a second PowerShell window:
```powershell
Set-Location -LiteralPath 'C:\Users\Admin\Downloads\Pinoyfluxx\Pinoyflux'
npm.cmd run sim
```

## 8. Remaining Tasks in Priority Order (Next Agent / Operator)

1. **Configure Live Supabase**: Create Supabase project, execute `supabase/migrations/001_initial.sql`, set `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` in `.env`, restart server, verify `Cloud Sync: ONLINE` and outage recovery in `#settings`.
2. **Coordinate Hardware Integration**: Share `HARDWARE_PROTOCOL.md` and `HARDWARE_ACCEPTANCE_CHECKLIST.md` with hardware teammates (including replacing unrelated ESP32-CAM code in `embedded/dht22TESTING/dht22TESTING.ino`).
3. **Physical Hardware Acceptance & 36-Hour Validation**: Verify real sensor readings, physical MAINTENANCE overrides, physical Arduino `SLEEP_MODE_PWR_DOWN` + hardware interrupt wake-up, ESP AP/EEPROM persistence, and complete >= 36 hours of genuine physical hardware logging.
4. **Cross-check Official PDF**: Supply `CpE 414 Final Output.pdf` to verify final manual formatting and rubric line-items.
