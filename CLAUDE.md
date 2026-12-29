# Moving Company Bookings: guide for Claude

This repo holds the code of the "Moving Company Bookings" board, a Claude artifact shared by Atilla, Yasemin and Lauren.

## How it works

- `index.html` is the whole board: markup, styles and script in one file.
- Everything people type on the board (artists, venues, agencies, dates, votes, stars, notes, members) lives in the artifact's shared database, not in this repo. Changing the code never changes that data.
- Database collections: `items`, `notes`, `votes`, `stars`, `members`. Do not rename collections or the existing fields on items (`name`, `section`, `status`, `rank`, `hidden`, `picked`, `about`, `stats`, `links`, `research`, `createdBy`, `createdAt`), or old entries stop showing.
- Artists also have an `outreach` field (contact, company, email, others, note, link, status, at, by) behind the Contact and Outreach status columns. It is separate from the board's own `status`. The Contact column also shows the booking agency from `stats.agency`, so keep that value when refreshing `stats`. Contact details belong in the database only: this repo is public, so never commit names, emails or phone numbers.
- Section ids (`concepts`, `core`, `locals`, `boundaries`, `recs`, `venues`, `agencies`, `winter`, `spring`, `summer`, `fall`, `dates`) are stored on every item. Add new sections freely, but do not rename existing ids.
- The page talks to the database through `window.claude` (db, user profile, and `sample` for the "Got an idea?" box). Keep those calls as they are.

## How changes go live

1. Commit to `main` (or open a pull request into `main`).
2. About once an hour a scheduled task on Atilla's account checks `main`. If `index.html` changed, it updates the board with it. Nobody needs to do anything else.

## Rules

- No em dashes in any text on the page.
- Keep it one self-contained `index.html`. Fonts load from Google Fonts; no other outside scripts.
- Before committing, check the script still parses: extract the last `<script>` block and run `node --check` on it.
- Keep it working on a phone (about 390px wide) and in light and dark mode.
- Write a short, plain commit message saying what changed, so Atilla and Lauren can follow along.
