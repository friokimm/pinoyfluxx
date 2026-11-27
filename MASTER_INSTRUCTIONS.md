# PINOYFLUX — MASTER PROJECT CONTINUATION, RECOVERY, UI/UX REFINEMENT, AND IMPLEMENTATION INSTRUCTIONS

> Permanent project master reference for Google Antigravity IDE and OpenAI Codex handoffs.

## 1. Role, Context & Ownership

- **Project Name**: Pinoyflux — Environmental Monitoring & Control System (soldering workstation air-quality monitoring + automated fume extractor control).
- **Academic Context (Internal Documentation Only — NEVER shown in user-facing UI or standard reports)**:
  - Pampanga State University — College of Engineering and Architecture
  - Subject: CpE 414 — Embedded Systems (Final checking: Saturday, November 28, 2026)
- **Assigned Scope**: Website development only (backend, local/cloud databases, sync, frontend, virtual simulator, tests, documentation). Physical hardware assembly and embedded firmware (`../embedded/*.ino`) are owned by hardware teammates and must not be modified without approval.
- **Independent Verification Note**: Official `CpE 414 – Embedded Systems` 6-page Final Examination PDF was supplied and cross-checked in-session; website, database, and extra-credit capabilities are mapped in `REQUIREMENTS.md`, `RUBRIC_COMPLIANCE.md`, and `docs/EXAM_DOCUMENTATION_CHAPTERS_6_TO_10.md`.

## 2. Non-Negotiable Preservation Constraints

- Preserve the existing project root (`C:\Users\Admin\Downloads\Pinoyfluxx\Pinoyflux`), technology stack, working features, database architecture, genuine records, and Windows PowerShell compatibility.
- Stack: HTML/CSS/Vanilla JS (offline-capable, zero external CDNs), Node.js v24+ (`engines: >=24.0.0`), Express 5, built-in `node:sqlite` (WAL mode, versioned migrations), Supabase PostgreSQL (`supabase/migrations/001_initial.sql`), custom persistent `sync_queue` auto-sync, Cloudflare Tunnel compatibility (`127.0.0.1:8001`), and isolated virtual hardware simulator (`tools/virtual-device.js`).
- Do NOT rebuild from scratch, migrate frameworks, fabricate sensor measurements, fabricate hardware ACKs, fabricate 36-hour evidence, or expose secrets/credentials.
- Must run 100% locally via Express (`http://127.0.0.1:8001` — NEVER Live Server on port 5500) without internet access, Supabase, or Cloudflare Tunnel.

## 3. Mandatory Product & Security Requirements

### 3.1 Dedicated Mandatory Login Page & Server-Side Auth

- Unauthenticated visitors to `/`, `/index.html`, or any dashboard route receive an HTTP `302` redirect to `/login` with `Cache-Control: no-store`.
- No unauthenticated guest access, no welcome screen before login, no dashboard rendered behind a modal.
- All monitoring, logs, analytics, alert, testing, health, and PDF/CSV report APIs enforce server-side session authentication (`auth.requireAuth`).
- All administrative controls enforce `auth.requireAdmin` plus per-session CSRF token validation (`X-CSRF-Token`) and same-origin checks (`Origin` / `Sec-Fetch-Site`).
- Hardware endpoints (`/api/v1/readings`, `/api/v1/readings/batch`, `/api/v1/device/heartbeat`, `/api/v1/device/commands`, `/api/v1/device/commands/:id/ack`) remain independent of browser sessions via Bearer device tokens (`DEVICE_TOKEN` / optional isolated `SIMULATOR_TOKEN`).
- First-time administrator setup requires direct local host access (explicitly blocks Cloudflare Tunnel / reverse-proxy headers even from `127.0.0.1`) AND a valid Setup Authorization Code (printed once to the local server terminal or set via `SETUP_TOKEN`), or offline CLI provisioning (`npm run create-admin`). Setup is permanently disabled (`409`) once an account exists.

### 3.2 Premium Liquid Glass Industrial UI/UX & Zero Academic Branding

- Original Pinoyflux design system combining Apple-inspired selective Liquid Glass materials (navigation sidebar, sticky topbar, segmented controls, frosted `<dialog>` modals, and dedicated `/login` card), Linear typography restraint (self-hosted `Inter` + `IBM Plex Mono`), Grafana interactive visualizations (**Apache ECharts 6.1.0** + sensor zone meters), IBM Carbon solid high-contrast telemetry surfaces (`#090c11` canvas, `#11161f` solid data panels, `#38bdf8` primary accent), Untitled UI form ergonomics, consistent **Lucide** iconography, and **Motion Free** spring animations with strict `prefers-reduced-motion` support (full specification in `DESIGN_SYSTEM.md`).
- Zero paid tools, zero external CDNs (100% self-hosted in `public/fonts/` and `public/vendor/`), zero excessive neon or decorative clutter.
- All academic/university/course/rubric references are strictly removed from user-facing pages (`public/*`) and standard downloadable PDF reports (`src/services/pdf.js`), while preserved in internal project documentation.

### 3.3 Mandatory Operating Modes & Data Integrity

- **AUTO Mode**: Live readings (`PM2.5 µg/m³`, `TVOC ppb`, `Temp °C`, `Humidity % RH`), reported extractor state, threshold recommendations, and backend-controlled 180-second (3-minute) persistent SQLite logging independent of open browsers.
- **MAINTENANCE Mode**: Confirmed pause of automatic operation, on-demand individual/all sensor checks, manual extractor states (`OFF`, `LOW`, `MAX`, `AUTO` policy), command expiration/timeout, and ACK-only confirmation.
- **SLEEP & WAKE Mode**: `SLEEP` & `WAKE` commands, confirmed Arduino power-down vs continued ESP heartbeat, last-known sensor snapshot dashboard, database-backed historical sensor logs, and database-backed sleep/wake session history with duration + return to AUTO.
- **Simulator Isolation**: Requires `NODE_ENV !== 'production'` AND `ENABLE_DEV_SIMULATOR=true`; supports separate `SIMULATOR_TOKEN` strictly scoped to `source="test"`; never impersonates genuine hardware and never counts toward genuine 36-hour totals.

### 3.4 Additional Features (Target: 20 Extra-Credit Points)

- Secure local authentication & RBAC (+2)
- EEPROM/ESP AP configuration panel & `UPDATE_CONFIG` protocol (+5, firmware pending hardware team)
- Paginated PDF 1.4 & CSV report generation (+3)
- Advanced environmental analytics (proposed +5, instructor approval required)
- Intelligent alert & incident management (proposed +5, instructor approval required)
- Supporting features: 36-hour Testing Session Tracker, SQLite backup & integrity-checked restore, audit trail.

## 4. Honest Verification Classification

Every capability must be classified accurately as:

- **Verified via automated software tests (`npm test`)**
- **Verified via live browser QA**
- **Verified against live Supabase cloud** (live connectivity & offline-to-online sync verified)
- **Verified with physical Arduino + ESP hardware** (pending hardware delivery)
