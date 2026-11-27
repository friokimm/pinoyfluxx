# CpE 414 Official Rubric Compliance Matrix — Pinoyflux

Source of truth: `CpE 414 Final Output.pdf` (Pampanga State University — College of Engineering and Architecture).

## Classification Legend
- **Implemented and software-tested**: Verified via automated tests (`npm test`) and/or live browser testing against local SQLite and virtual simulator.
- **Implemented and cloud-tested**: Verified against a live Supabase project (pending user's Supabase credentials in `.env`).
- **Implemented but awaiting physical hardware verification**: Software side is complete and tested with the virtual simulator; physical Arduino/ESP verification awaits hardware assembly.
- **Owned by hardware team**: Outside website scope (schematic, PCB, low-power MCU firmware, physical 36h hardware run).

## Website & Database Requirements

| Rubric Section | Requirement | Status Classification | Evidence / Files |
|---|---|---|---|
| **4. Web Interface — AUTO Mode** | Live dashboard (all sensors + output device, auto-updating), threshold recommendations, 3-min DB logging + log table | Implemented and software-tested; awaiting physical hardware verification | `public/index.html`, `public/script.js`, `src/services/logger.js`, `src/services/alerts.js` |
| **4. Web Interface — MAINTENANCE Mode** | Pause automatic operation, individual sensor check on request, manual actuator controls with ACK verification | Implemented and software-tested; awaiting physical hardware verification | `public/index.html` (`#maintenance`), `src/services/commands.js`, `tests/modes-simulator.test.js` |
| **4. Web Interface — SLEEP Mode** | SLEEP & WAKE buttons, awake/asleep/pending/unknown display + last transition timestamp, DB sleep log (start/wake/duration), return to AUTO | Implemented and software-tested; awaiting physical Arduino `SLEEP_MODE_PWR_DOWN` + ESP interrupt verification | `public/index.html` (`#sleep`), `src/services/commands.js`, `tests/modes-simulator.test.js` |
| **5. Database — Offline & Online Sync** | Local SQLite DB + Online Supabase PostgreSQL + automatic offline-to-online sync on reconnect | **Implemented, software-tested, and cloud-tested LIVE** (SQLite + live Supabase sync verified: 18 offline-queued records drained to 0 pending / 0 failed) | `src/db/sqlite.js`, `src/db/supabase.js`, `src/services/sync.js`, `supabase/migrations/001_initial.sql`, `tests/database-sync.test.js` |
| **9. Testing & Data Logs (20 pts)** | 36-hour duration across sessions, 3-minute (180s) logging interval | Session tracker & 180s backend logger implemented and software-tested; awaiting genuine 36-hour physical hardware test | `src/services/testing.js`, `src/services/logger.js`, `tests/extra-features.test.js` |
| **7. Extra — Login Page (+2)** | Dedicated login page, secure local server-side login/logout, password hashing, CSRF, authorized initial setup, RBAC, rate-limiting | Implemented and software-tested (`npm test` + Chrome QA) | `public/login.html`, `public/login.js`, `src/services/auth.js`, `tests/auth-security.test.js` |
| **7. Extra — EEPROM & AP Config (+5)** | Configure STA Wi-Fi & variables via AP web + nonvolatile storage | Website configuration panel & protocol implemented; **awaiting ESP AP portal + EEPROM firmware from hardware team** | `src/index.js` (`/api/v1/commands/ap-config`), `HARDWARE_PROTOCOL.md` |
| **7. Extra — PDF Log Generation (+3)** | Downloadable PDF logs from database (sensor, sleep, testing) | Implemented and software-tested | `src/services/pdf.js`, `tests/extra-features.test.js` |
| **7. Extra — Proposed: Environmental Analytics (+5)** | Aggregations, exceedances, gaps, correlations, date comparisons | Implemented and software-tested (subject to instructor approval) | `src/services/analytics.js`, `tests/extra-features.test.js` |
| **7. Extra — Proposed: Alert & Incident Management (+5)** | Configurable thresholds, persistent incident history, ack/resolve, hysteresis, cooldown | Implemented and software-tested (subject to instructor approval) | `src/services/alerts.js`, `tests/extra-features.test.js` |
| **10. Documentation (Ch. 6–10)** | Web interface guide, DB guide, additional features, testing & repo guide | Website chapters drafted and accurate to code | `docs/EXAM_DOCUMENTATION_CHAPTERS_6_TO_10.md` |
| **1–3, 6. Hardware / PCB / Low-Power / MCU OOP** | Schematic, PCB layout, BOD disable, OOP `.ino` libraries | Owned by hardware team (embedded `.ino` files left untouched) | `../embedded/` |
