# Pinoyflux Website Development Status

Last Updated: 2026-11-27

## Current Status Summary

- **Canonical Workspace**: `C:\Users\Admin\Downloads\Pinoyfluxx\Pinoyflux`
- **Automated Tests (`npm test`)**: **13 passed, 0 failed, 0 skipped** (6 suites, ~3.2s)
- **Live Browser & Accessibility QA (Playwright + `@axe-core/playwright` against isolated QA server + simulator)**: **44/44 checks passed**, **0 WCAG 2.1 AA violations** across 8 audited views, **0 external CDN requests** (100% offline self-hosted), 0 console/page/HTTP errors, 0px horizontal overflow across `1440x900`, `1280x800`, `768x1024`, and `390x844`
- **Local SQLite**: Verified healthy (`node:sqlite`, WAL mode, `001_initial.sql`, backup & integrity-checked restore)
- **Live Supabase Cloud**: **Verified Live** (Nov 27, 2026) — `supabase/migrations/001_initial.sql` applied, Data API + RLS enabled, `healthCheck` returned `healthy`, and `sync.processBatch()` automatically drained 18 offline-queued local records to `0 pending / 0 failed / 18 synced`
- **Physical Hardware & 36-Hour Genuine Run**: **Pending** (hardware assembly owned by teammates)
- **Official Examination PDF**: Cross-checked directly against the official `CpE 414 – Embedded Systems` 6-page Final Examination PDF supplied by the user

## Phase Tracker

- [x] **P0 — Transfer Recovery & Stability**: Verified zero `(1)` filenames in `Pinoyflux`, created pre-upgrade backup checkpoint, verified Node.js `v24.19.0` / npm `11.17.0`, added `engines` (`>=24.0.0`), verified baseline and upgraded startup.
- [x] **P1 — Mandatory Dedicated Login Page & Auth Hardening**: Replaced Welcome gate + guest modal with `/login`, server-side `/` redirect + `no-store` headers, API `requireAuth` gating across all monitoring/report routes, per-session HMAC CSRF protection, reverse-proxy/Cloudflare Tunnel first-run setup blocking + one-time Setup Authorization Code, offline `npm run create-admin` CLI, and Viewer/Admin RBAC.
- [x] **P1 — Academic De-Branding & Professional Industrial UI/UX**: Removed all university/course/exam/rubric branding from `public/*`, `src/services/pdf.js`, `src/services/testing.js`, and `tools/virtual-device.js`; refined all 10 views into a restrained dark industrial HMI/SCADA design (`#0b1016` / `#111923` / `#28323e` / `#22d3ee`) with native `<dialog>` confirmations, sticky-header tables, and tabular numerals.
- [x] **P2 — Operating Modes, DB, Simulator Isolation & Bugfixes**: Verified AUTO, MAINTENANCE, SLEEP/WAKE (added pre-sleep sensor snapshot + DB sensor history table directly on `#sleep`), fixed `logger.js` buffered backfill bug (`last_boot_id` preservation), enforced `ENABLE_DEV_SIMULATOR=true` + optional isolated `SIMULATOR_TOKEN`.
- [x] **P3 — Automated Regression Suite, Live Browser QA & Documentation**: Expanded to 13 automated tests (including `tests/auth-security.test.js`), executed 34-check real headless Chrome CDP QA + visual screenshot review, and updated all project guides and Codex-ready handoff docs.
- [x] **P4 — High-Impact Usability & Control Polish**: Added multi-sensor trend switcher (`PM2.5`, `TVOC`, `Temp`, `Humidity`) + dashed Warning/Critical threshold reference lines on Overview & Analytics charts, Analytics Date-Range Comparison UI (`compareFrom`/`compareTo` + delta KPIs), Incidents `Warn Min` / `Crit Min` + `Calibrated` toggle, Maintenance Mode Transition History table, Change My Password + Admin User Enable/Disable controls (with self/last-admin guards), and Admin `Clear Simulated Data` button strictly scoped to `source = 'test'`.
- [x] **P5 — Premium Liquid Glass UI/UX Upgrade (Zero-Cost Offline Tools)**: Bundled self-hosted `Inter` + `IBM Plex Mono` `.woff2` fonts, `Lucide` icons, `Motion Free` spring animations (sliding nav active pill, View Transitions, login entrance/success transitions, `@starting-style` frosted `<dialog>` top-layer modals, tactile press, `prefers-reduced-motion`), and **Apache ECharts 6.1.0** interactive telemetry & analytics charts + per-sensor zone meters. Documented full tokens in `DESIGN_SYSTEM.md`; verified with Playwright + `axe-core` (0 WCAG 2.1 AA violations across all 8 audited views) and before/after visual review.
- [x] **Live Supabase Verification**: Configured local `.env`, applied `supabase/migrations/001_initial.sql`, verified live PostgreSQL connectivity and automatic drain of offline-queued SQLite records (0 pending, 0 failed).
- [ ] **External — Physical Hardware Integration & 36-Hour Run**: Awaiting physical Arduino + ESP assembly from hardware team.
