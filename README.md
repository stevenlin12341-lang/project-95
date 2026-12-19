# PROJECT 95 — 90-Day Master Plan (Version 2.0)

Static, self-contained dashboard for Steponng's Project 95 plan.

Live: https://stevenlin12341-lang.github.io/project-95/

## Views
- **Today** — current weekday (Asia/Jakarta), today's progress ring, today's two tasks (6:55 PM check-in + the day's session), daily 5-minute check-in with numbered history, standing rules.
- **This week** — standard recurring Monday – Sunday view: sessions done (out of 14 = 7 sessions + 7 check-ins), hours logged vs the 12-hour goal, tap-to-complete, logged minutes, quick notes, and a **Reset week** button. The week starts fresh every Monday (WIB).
- **Grades** — Semester 1 average vs target average, editable scores for all 11 subjects, programme checklists for the four core priorities.
- **Notes & Research** — mistake log, 10-section fintech/blockchain research report with sources (title and link), and Backup & Transfer (Export JSON / Import JSON / Reset).

## Notes
- The current weekday is worked out in Asia/Jakarta (WIB, UTC+7). No calendar dates are shown in the interface.
- The **Grades** tab is locked behind a 6-digit PIN. The default grades are stored only as PBKDF2-SHA-256 (200,000 iterations) + AES-256-GCM ciphertext (`salt`, `iv`, `ct`); unlocked grades stay in memory and lock again on reload or **Lock Grades**. Edited scores are re-encrypted with the derived key before being saved to `localStorage`. Export JSON includes the grades in plaintext only while they are unlocked; otherwise it exports the encrypted grades.
- Data is stored in the browser's `localStorage` under `project95_v2_state`; use Export/Import JSON to move it between devices. Saved data from earlier versions is migrated automatically (this week's ticks move into the standard week; old tracker keys are ignored).
- **Cloud Sync** (top-right pill): sign in with email + password to keep desktop, iPhone and iPad on the same data. Data is stored in Supabase table `public.project95_sync` (one row per user, protected by Row Level Security so each signed-in user can only read and write their own row). The page uses only the public publishable key. Changes save locally right away and upload after a short delay; the cloud copy is checked on sign-in, page load, when the tab becomes visible or focused, when coming back online, and with **Sync now**. The newest edit wins (by `updatedAt`). Grades are synced only as PIN-encrypted `gradesEnc`; plaintext grades are never uploaded.
- **Home Screen app (PWA):** `manifest.webmanifest` plus `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` and `favicon.ico`. On iPhone/iPad, use Share → Add to Home Screen to open it as a standalone app.
- `index.html` plus the pinned `@supabase/supabase-js@2.120.1` library from jsDelivr; no build step.
- **Language switcher** (`EN` | `ID` | `中文` in the header, next to Cloud Sync): switches all interface text between English, Indonesian and Simplified Chinese. The choice is saved as `state.lang` in `localStorage` and synced through Cloud Sync, so it follows you across iPhone, iPad and desktop. Text you typed yourself is never translated.
