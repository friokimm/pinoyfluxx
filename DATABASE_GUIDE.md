# Pinoyflux Database & Synchronization Guide

## 1. Architecture: Offline-First SQLite + Online Supabase PostgreSQL

Pinoyflux uses a two-tier database architecture so the website and 3-minute logging remain 100% operational even when internet access or Supabase is unavailable:

1. **Local Offline Database (SQLite via built-in `node:sqlite`)**
   - Stored persistently at `SQLITE_PATH` (default: `./data/pinoyflux.sqlite`).
   - Uses WAL mode (`PRAGMA journal_mode = WAL`), foreign keys, parameterized SQL queries, unique constraints (`UNIQUE(device_id, boot_id, sequence)`), indexes, and atomic transactions.
   - Versioned migrations in `src/db/migrations/001_initial.sql` run automatically on server boot.
   - Supports online backups (`VACUUM INTO`) and integrity-checked restores via the Settings UI or `/api/v1/backups`.

2. **Online Cloud Database (Supabase PostgreSQL)**
   - Matching PostgreSQL schema in `supabase/migrations/001_initial.sql` with Row Level Security (RLS) enabled.
   - Accessed strictly server-side via `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` in `.env` (never exposed to `public/` or browsers).
   - When credentials are omitted, the app runs safely in offline-only SQLite mode and clearly reports `UNCONFIGURED`.

3. **Automatic Synchronization Service (`src/services/sync.js`)**
   - Every local write (sensor reading, sleep session create/update, alert, threshold, testing session, command, ACK, audit log) is transactionally recorded into SQLite AND queued in `sync_queue`.
   - Background worker runs every `SYNC_INTERVAL_MS` (default 15s) performing idempotent upserts (`on_conflict=...`, `Prefer: resolution=merge-duplicates`) to Supabase.
   - When internet disconnects, records remain safely queued with exponential backoff (`5s` up to `300s`).
   - When internet returns, queued records sync automatically, including **updated records** such as completed sleep sessions (`wake_at` and `duration_seconds`).
   - After a server restart, any records left in `processing` state are automatically recovered back to `pending`.

> **Operational Limitation**: Local SQLite logging requires the backend host machine and local LAN/Wi-Fi to remain reachable by the ESP. If the local backend server itself goes down, hardware-side buffering (`POST /api/v1/readings/batch`) is required to backfill measurements upon reconnection.

## 2. Database Tables

- `users`, `sessions` — Local salted `scrypt` authentication and HttpOnly cookie sessions (works offline).
- `devices`, `device_boots` — ESP heartbeat status, Arduino awake/asleep/unknown state, confirmed vs requested mode, boot sequence replay protection.
- `sensor_readings` — Live, 3-minute `periodic`, `buffered`, and `sensor_check` measurements strictly tagged `source = 'hardware' | 'test'`.
- `system_mode_history`, `hardware_commands`, `command_acknowledgments` — Bidirectional command queue, expiration, and device ACKs.
- `sleep_sessions` — Sleep start time, wake time, total duration, status, and pre-sleep snapshot.
- `testing_sessions` — 36-hour examination session tracker with expected vs actual 3-minute logs and missing intervals.
- `environmental_thresholds`, `alerts` — Configurable thresholds (with `provisional` flag) and incident lifecycle history.
- `audit_logs`, `sync_queue`, `system_metadata` — Security audit trail and persistent sync queue state.

## 3. Exact Supabase Setup Instructions

1. Create a free project at [https://supabase.com](https://supabase.com).
2. Open **SQL Editor** in your Supabase dashboard, paste the full contents of `supabase/migrations/001_initial.sql`, and click **Run**.
3. Go to **Project Settings -> API** and copy:
   - **Project URL** -> set as `SUPABASE_URL` in your local `.env`.
   - **service_role secret key** -> set as `SUPABASE_SERVICE_ROLE_KEY` in your local `.env` (keep strictly private; never commit `.env` or place in frontend files).
4. Restart the Pinoyflux server (`npm start`).
5. Open **System Settings & Sync** in the dashboard (or `GET /api/v1/health`) and verify `Online Supabase: ONLINE` and `Pending Queue` drains to `0`.

> **Verification Note**: Do not claim Supabase cloud sync is verified until real credentials are configured in `.env` and a live sync check succeeds. Automated tests verify the sync engine using a mock cloud transport.
