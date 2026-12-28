# Moving Company Bookings

The code behind the Moving Company booking board (artists, local DJs, venues, agencies, prospect dates).

Board: https://claude.ai/artifact/Q5G5MFWXDuzpk6aCFnVKWj

## Changing the board

Connect this repo to your own Claude and tell it what you want changed, for example "make the venue cards show capacity first". Claude reads `CLAUDE.md`, edits `index.html` and commits to `main`.

About once an hour the board picks up the newest `index.html` from `main` on its own. The board's data (artists, notes, votes) is never touched by code changes.
