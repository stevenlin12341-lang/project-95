# PROJECT 95 — 90-Day Master Plan (Version 2.0)

Static, self-contained dashboard for Steponng's Project 95 plan (Dec 19, 2026 – Feb 1, 2027).

Live: https://stevenlin12341-lang.github.io/project-95/

## Views
- **Today** — WIB date, countdowns to Semester 2 (Jan 6, 2027) and the Feb 1, 2027 review, today's progress ring, today's two tasks (6:55 PM check-in + the day's session), daily 5-minute check-in with history, standing rules.
- **This week** — sessions done (out of 14 = 7 sessions + 7 check-ins), hours logged vs the 12-hour goal, week switcher, tap-to-complete, logged minutes and quick notes.
- **Grades** — Semester 1 average vs target average, editable scores for all 11 subjects, programme checklists for the four core priorities.
- **Universities** — editable tracker pre-seeded with NTU, NUS and BINUS.
- **Notes & Research** — mistake log, 10-section fintech/blockchain research report with sources, and Backup & Transfer (Export JSON / Import JSON / Reset).

## Notes
- All dates use Asia/Jakarta (WIB, UTC+7).
- The **Grades** tab is locked behind a 6-digit PIN. The default grades are stored only as PBKDF2-SHA-256 (200,000 iterations) + AES-256-GCM ciphertext (`salt`, `iv`, `ct`); unlocked grades stay in memory and lock again on reload or **Lock Grades**. Edited scores are re-encrypted with the derived key before being saved to `localStorage`. Export JSON includes the grades in plaintext only while they are unlocked; otherwise it exports the encrypted grades.
- Data is stored in the browser's `localStorage` under `project95_v2_state`; use Export/Import JSON to move it between devices.
- **Cloud Sync** (top-right pill): sign in with email + password to keep desktop, iPhone and iPad on the same data. Data is stored in Supabase table `public.project95_sync` (one row per user, protected by Row Level Security so each signed-in user can only read and write their own row). The page uses only the public publishable key. Changes save locally right away and upload after a short delay; the cloud copy is checked on sign-in, page load, when the tab becomes visible or focused, when coming back online, and with **Sync now**. The newest edit wins (by `updatedAt`). Grades are synced only as PIN-encrypted `gradesEnc`; plaintext grades are never uploaded.
- Single file (`index.html`) plus the pinned `@supabase/supabase-js@2.120.1` library from jsDelivr; no build step.
