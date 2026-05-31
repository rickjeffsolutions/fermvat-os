# CHANGELOG

All notable changes to FermentVat OS will be documented here.

---

## [4.7.2] - 2026-05-14

- Fixed a race condition in the SCADA polling loop that was causing sporadic desync between live sensor data and the batch record timeline — this was the root cause of the phantom contamination alerts some users were seeing on multi-vessel runs (#1337)
- FDA 21 CFR Part 11 audit trail exports now correctly include kill-temperature event timestamps in UTC rather than facility local time; sorry, this one sat in the backlog way too long (#892)
- Minor fixes to the EMA batch record template (eCTD formatting, mostly)

---

## [4.7.0] - 2026-04-03

- Rewrote the contamination alert thresholding engine to support per-strain baseline profiles — you can now define expected DO and pH variance windows at the strain level instead of facility-wide, which should cut down on false positives significantly during lag phase
- SCADA integration now handles Siemens S7-1500 PLC reconnects without requiring a full session restart (#441)
- Added a "hold and review" state to the batch lifecycle so QA can flag a run for manual sign-off without blocking the auto-generated batch record from pre-populating
- Performance improvements

---

## [4.6.1] - 2026-01-28

- Patched an issue where bioethanol-mode facilities with more than 16 concurrent fermenters were hitting a timeout in the dashboard aggregation query — turned out to be a missing index that I somehow missed during the schema migration in 4.6.0, embarrassing (#1021)
- Kill-temperature log entries now include the ramp rate in addition to the hold duration, which a couple of pharma customers have been asking about for their SOPs

---

## [4.5.0] - 2025-09-11

- Overhauled the regulatory submission queue — FDA eBR submissions now retry with exponential backoff on gateway timeouts instead of just failing silently, and there's finally a proper status indicator in the dashboard so you're not left guessing whether your submission went through
- Specialty fermentation facilities can now define custom in-process control (IPC) checkpoints that feed directly into the auto-generated batch record narrative; this was a big lift and there are probably still rough edges (#784)
- Improved memory usage in the long-running batch monitor process, especially noticeable on facilities running 30+ day fed-batch campaigns
- Minor fixes