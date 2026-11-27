# Pinoyflux — Environmental Monitoring & Extractor Control System

Pinoyflux is an offline-first industrial IoT web platform for monitoring soldering workstation air quality (`PMS7003` PM2.5, `SGP30` TVOC, `DHT22` Temperature & Humidity) and controlling an automated fume extractor with bidirectional **AUTO**, **MAINTENANCE**, and **SLEEP/WAKE** operating modes.

## Key Capabilities

- **Mandatory Authentication & RBAC**: Dedicated full-screen `/login` page with server-side session enforcement, salted `scrypt` password hashing, HttpOnly cookies, per-session CSRF protection, login rate limiting, Admin/Viewer roles, and authorized local-only first-time administrator setup (blocks proxied/tunnel setup claims).
- **Offline-First Database & Auto-Sync**: Built-in `node:sqlite` (WAL mode, versioned migrations, `VACUUM INTO` backups, integrity-checked restore) + Supabase PostgreSQL (`supabase/migrations/001_initial.sql`) with automatic persistent `sync_queue` retry and recovery.
- **Three Mandatory Operating Modes**:
  - **AUTO Mode**: Live dashboard, threshold recommendations, and independent 180-second (3-minute) backend SQLite logging.
  - **MAINTENANCE Mode**: Confirmed pause of automatic operation, on-demand individual/all sensor diagnostics, and ACK-verified manual extractor control (`OFF`, `LOW`, `MAX`, `AUTO` policy).
  - **SLEEP & WAKE Mode**: `SLEEP` & `WAKE` commands (with confirmation dialog), ESP heartbeat vs Arduino power state monitoring, last-known pre-sleep sensor snapshot, historical database sensor logs, and sleep duration history returning to `AUTO`.
- **Analytics, Incidents, Testing & Reports**: Paginated Data Logs, Hourly/Daily Environmental Analytics with Pearson correlations and exceedance tracking, Incident Management with configurable thresholds, 36-hour Testing Session Tracker (separating genuine hardware vs simulated runs), and offline PDF 1.4 & CSV report generation.
- **Isolated Virtual Hardware Simulator**: Development-only testing utility (`tools/virtual-device.js`) requiring `ENABLE_DEV_SIMULATOR=true` in non-production environments, supporting an isolated `SIMULATOR_TOKEN` scoped strictly to `source: "test"`.

## Quick Start on Windows (PowerShell)

Prerequisites: **Node.js v24+** (verified on `v24.19.0`, npm `11.17.0`).

```powershell
Set-Location -LiteralPath 'C:\Users\Admin\Downloads\Pinoyfluxx\Pinoyflux'
npm.cmd ci
Copy-Item .env.example .env
```

Generate a 32+ character `DEVICE_TOKEN` and paste it into `.env`:
```powershell
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Start the Express backend (do **not** use VS Code Live Server on port 5500):
```powershell
npm.cmd start
```

1. Open `http://127.0.0.1:8001` in your browser (unauthenticated visitors redirect automatically to `http://127.0.0.1:8001/login`).
2. On first run (when no user accounts exist yet), enter the **One-Time Setup Authorization Code** printed in your PowerShell startup terminal (or configured via `SETUP_TOKEN`) to create the primary local Administrator account — or run `npm.cmd run create-admin` locally in PowerShell.

## Testing Without Physical Hardware

Run the automated test suite (uses isolated temporary/in-memory SQLite databases):
```powershell
npm.cmd test
```

Run the isolated virtual hardware simulator (requires `ENABLE_DEV_SIMULATOR=true` in `.env` while `NODE_ENV=development`; optionally configure a dedicated 32+ char `SIMULATOR_TOKEN` in `.env` for strict credential isolation):
```powershell
# Terminal 1
npm.cmd start

# Terminal 2
npm.cmd run sim
```

## Project Documentation Map

- [MASTER_INSTRUCTIONS.md](MASTER_INSTRUCTIONS.md) — Complete master continuation and compliance instructions
- [HANDOFF.md](HANDOFF.md) — Continuous Antigravity <-> Codex handoff log
- [PROJECT_STATUS.md](PROJECT_STATUS.md) — Current implementation and verification tracker
- [REQUIREMENTS.md](REQUIREMENTS.md) & [RUBRIC_COMPLIANCE.md](RUBRIC_COMPLIANCE.md) — Official requirement and compliance matrix
- [HARDWARE_PROTOCOL.md](HARDWARE_PROTOCOL.md) — Bidirectional Arduino/ESP HTTP API contract
- [DATABASE_GUIDE.md](DATABASE_GUIDE.md) — SQLite, Supabase setup instructions, and auto-sync architecture
- [SIMULATOR_GUIDE.md](SIMULATOR_GUIDE.md) — Virtual hardware simulator instructions
- [TESTING_GUIDE.md](TESTING_GUIDE.md) — Automated tests & 36-hour hardware validation protocol
- [EXTRA_FEATURES.md](EXTRA_FEATURES.md) — Additional features summary
- [HARDWARE_ACCEPTANCE_CHECKLIST.md](HARDWARE_ACCEPTANCE_CHECKLIST.md) — Physical hardware verification checklist
- [DEMO_CHECKLIST.md](DEMO_CHECKLIST.md) — Final demonstration procedure
- [docs/EXAM_DOCUMENTATION_CHAPTERS_6_TO_10.md](docs/EXAM_DOCUMENTATION_CHAPTERS_6_TO_10.md) — Documentation chapters 6–10
