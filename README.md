# A2Finance (2027)
Household finance & commitment PWA for Adlan & Azfa.

## Upload checklist
- **Public `A2Finance` repo:** upload `index.html`, `sw.js`, `manifest.json`, and the PNG icons (`icon-192.png`, `icon-512.png`, `apple-touch-icon.png`).
- **Private `a2finance-vault` repo:** update `.github/workflows/daily-reminder.yml` so the reminder runs at **9:00 PM MYT** (`0 13 * * *`). Keep your existing `auth.json`, `scripts/send-reminder.mjs`, and 2026 `data.json` untouched.
