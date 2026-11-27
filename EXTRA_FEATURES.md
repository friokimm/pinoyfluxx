# Pinoyflux Additional Features (Target: 20/20 Extra Credit)

> All extra-credit points depend on official instructor evaluation during the CpE 414 demonstration. Mandatory modes (AUTO, MAINTENANCE, SLEEP) and offline/online database sync were implemented first.

| # | Feature | Rubric Allocation | Implementation Status | Hardware Dependency |
|---|---|---|---|---|
| 1 | **Secure Local Authentication & RBAC** | +2 pts (official) | Implemented & software-tested (`scrypt` salted hashes, HttpOnly DB sessions, Admin/Viewer roles, login rate-limiting, first-time local setup, works 100% offline) | None |
| 2 | **EEPROM & ESP AP Configuration Support** | +5 pts (official) | Website-side configuration panel (`#settings`) + `UPDATE_CONFIG` command protocol implemented & software-tested; Wi-Fi passwords intentionally excluded from web logs | **Requires hardware team** to implement ESP AP web portal (`192.168.4.1`) & Arduino/ESP EEPROM/NVM persistence |
| 3 | **PDF Report Generation (+ CSV Export)** | +3 pts (official) | Implemented & software-tested (zero-dependency paginated PDF 1.4 generator for Sensor Logs, Sleep History, and 36-Hour Testing Sessions with min/max/avg stats, units, timestamps, and Genuine vs Simulated banners) | Genuine examination PDFs await hardware data |
| 4 | **Advanced Environmental Analytics** | Up to +5 pts (proposed; requires instructor approval) | Implemented & software-tested (hourly/daily aggregations, date-range comparison, threshold exceedance frequency & estimated minutes, missing log gap detection, pairwise Pearson correlation with honest insufficient-data checks) | Genuine trends await hardware data |
| 5 | **Intelligent Alert & Incident Management** | Up to +5 pts (proposed; requires instructor approval) | Implemented & software-tested (configurable thresholds with `provisional` badges, persistent alert history, severity levels, acknowledge/resolve workflow, cooldown suppression, hysteresis auto-resolution, connectivity/stale/invalid-payload alerts, incident duration tracking) | Threshold calibration awaits hardware testing |
| 6 | **Supporting Backup Features** | Backup proposals if needed | Implemented & software-tested: 36-Hour Testing Session Tracker with missing-interval audit, Hardware Command & Security Audit Trail, Live SQLite Backup (`VACUUM INTO`) & Integrity-Checked Restore | 36h run awaits hardware |
