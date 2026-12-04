# Data and privacy

q tool stores team profiles, match records, notes, draft information and settings on the user's device. Linux: `~/.local/share/deadlock-draft-scout/scout.sqlite3`. Windows: `%LOCALAPPDATA%\questa-tool\scout.sqlite3`. Hero artwork is cached locally. Exports are saved locally; users choose whether to share them.

Live features make requests to Deadlock API and Statlocker, including player IDs, match IDs and search terms as needed. These services receive ordinary network request information and apply their own terms and privacy practices. The optional browser fallback uses Chromium to load Statlocker. No q tool account or developer-operated analytics/telemetry service is configured . Installing dependencies contacts their distribution services.

Do not publish your database, API captures, logs containing personal information, or private team material in a public GitHub issue. Redact identifiers and notes before sharing diagnostics. Back up your database with the application closed. Deleting the local database removes stored app data; keep a backup first if you want to retain it. This summary describes the current build and should be reviewed before future changes.

Since version 43, q tool checks public GitHub releases on startup and on request. Selecting Send feedback opens a Tally form in your browser. No team data, logs, contact information or database contents are automatically submitted. GitHub and Tally receive normal web request information. Feedback is optional and subject to Tally’s privacy practices.

Version 45 adds local SQLite backups, draft recovery, named analytics presets and scrim block notes. These remain on the device. The local diagnostic summary contains timestamps, event codes, exception class names, app version, OS and Python version, not request URLs, team/player IDs, notes or database contents. The older Windows startup log is separate and may include technical paths or tracebacks; do not share it unredacted. No diagnostic data is transmitted automatically. Verified update downloads contact the public GitHub release service and are installed only with user confirmation.

Exported import error logs include only allowlisted failure stages, exception categories, HTTP status, version, OS and timestamp. Match IDs may be included only by explicit opt-in. No raw payloads, player account IDs, names, credentials or notes are included. Users choose if and where to share the file.
