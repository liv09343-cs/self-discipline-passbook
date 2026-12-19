# Self-Discipline Passbook

A focus-timer and deadline manager for university students. Focused hours are saved as coins, and coins are spent on rewards you have to earn; the same app also tracks course, exam and project deadlines.

Live demo: <https://liv09343-cs.github.io/self-discipline-passbook/>

Current version: **v1.2** · see [CHANGELOG.md](./CHANGELOG.md) for release notes

![Self-Discipline Passbook cover](./public/og-cover.png)

## Features

- **Focus timer**: create your own focus items, start / pause / resume / stop, and convert time into coins at an hourly rate with 0.1-coin precision
- **Multiple ledgers**: each passbook keeps its own focus items, coin balance, rewards, transaction history and deadlines
- **Delayed-gratification rewards**: put a price on a reward; redemption is disabled automatically when the balance is not enough, and every redemption is written to the ledger
- **Deadline management**: add deadlines manually or read them from a screenshot via OCR, see them on a monthly calendar and sort by upcoming due dates
- **Due-date reminders**: export `.ics` to your system calendar, or turn on in-page browser notifications
- **Statistics**: 8 metrics, a 30-day focus heatmap and a day-by-day focus log
- **Data sync**: Supabase email sign-in, multi-device sync, backup files and an offline sync code for migrating between devices
- **PWA**: installable to the desktop, with a Service Worker for offline use

## Tech stack

- React 18 + Vite 5 + TypeScript
- Supabase (Auth + Postgres + RLS)
- tesseract.js (OCR for deadline screenshots)
- A pure-CSS design system (beige paper / vermilion / Songti serif / dashed ledger rules / hard shadows)

## Run locally

Requirements: Node.js 18+.

```bash
npm install
npm run dev
```

On Windows you can also double-click `start.bat` (a portable Node build is bundled in the project).

Production build:

```bash
npm run build
npm run preview
```

## Supabase configuration

1. Create a Supabase project
2. Run [`supabase/schema.sql`](./supabase/schema.sql) in the SQL Editor
3. Write the Project URL and Publishable key into `public/supabase-config.json`
4. Configure the Site URL and Redirect URLs under Authentication → URL Configuration

Config file format:

```json
{
  "url": "https://your-project.supabase.co",
  "key": "sb_publishable_xxx",
  "captchaSiteKey": ""
}
```

Only use the Publishable key — **never** put the Secret key in the front end.

`captchaSiteKey` is optional. If you enable CAPTCHA under Supabase Attack Protection, put the Cloudflare Turnstile Site Key here and the front end will render the human verification automatically; the Secret Key belongs only in the Supabase console.

Anti-abuse suggestions:

- Keep email confirmation enabled
- Set sign-up and email rate limits under Authentication → Rate Limits
- Execute `supabase/security-hardening.sql` to cap each user at 20 passbooks and 512 KB per passbook

## Deployment

GitHub Actions is already configured in this repository:

- pushing to `main` builds and publishes to GitHub Pages automatically
- in Settings → Pages → Source, choose **GitHub Actions**
- for a custom domain or another static host, upload `dist/` directly

## Project layout

```text
src/
  components/   pages and panels
  hooks/        timer, sync, notifications
  lib/          dates, ledgers, statistics, OCR, ICS, Supabase, backup
  store/        global state and seed data
supabase/       schema and RLS scripts
public/         icons, manifest, Service Worker, 404
```

## Known limitations

- Multi-device sync is ledger-level last-write-wins, with a "overwrite this device with the cloud" fallback
- Timer state is not synced across devices, so two devices cannot time at once by accident
- Browser notifications require the page to stay open; for reminders after the page is closed, use `.ics`
- OCR downloads the Chinese model on first use and needs a network connection; if it fails, paste the text instead
