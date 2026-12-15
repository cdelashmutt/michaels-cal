# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A small script that logs into the Michaels employee ("WorkSmart"/WFM) portal, scrapes the current and next month's work schedule, and converts it into an `.ics` calendar file. Meant to be run manually or on a cron schedule so the output file can be served and subscribed to from a calendar app.

## Commands

- `pnpm install` — install dependencies
- `pnpm start` — run the script (`node --import=tsx --env-file=.env src/index.ts`)
- `pnpm fix` — format/lint and auto-fix via Biome (`biome check --write .`)

There are no tests and no build step — this is a single-shot script run directly with `tsx`, not a compiled/bundled app. `tsconfig.json` has `noEmit: true`; it exists only for editor type-checking.

Requires a `.env` file (see `.env.example`) with `MICHAELS_USER` and `MICHAELS_PASS`. Optional vars: `MICHAELS_ADDRESS` (added as event location) and `TZ` (for correct date parsing when running in a different timezone than the store).

## Architecture

Everything lives in `src/index.ts` as one top-to-bottom script (no framework, no server) plus `src/env.ts` for env var loading/validation. The flow is:

1. **Login** — `getLoginParams()` GETs the login page and scrapes hidden form fields (`wbat`, `url_login_token`) out of the HTML via `node-html-parser`, then `loginToWfm()` POSTs credentials plus those tokens. Success is verified by checking for a `JSESSIONID` cookie and a redirect `Location` header — the portal doesn't return a clean success/failure status. Session state is held in a shared `tough-cookie` `CookieJar` attached to a `got.extend()` client (`michaelsClient`) that's reused for every request.
2. **Schedule scraping** — `fetchSchedule()` GETs the timesheet calendar page (optionally for a specific `NEW_MONTH_YEAR`) and parses day cells out of the schedule table. Each day becomes a `ScheduleEntry` (vacation flag + raw shift-name string like `"9:00 AM - 5:00 PM"` + date). This is called once for the current month and once for next month (`getNextMonthYear()` computes the rollover).
3. **Normalization** — `normalizeScheduleEntries()` reduces the raw per-day entries into `NormalizedScheduleEntry[]`: consecutive vacation days are merged into a single multi-day vacation block; scheduled days get their shift-name string split into start/end `Date`s.
4. **ICS generation** — normalized entries are mapped to `ics` library `EventAttributes` (stable `uid` per date so re-runs update rather than duplicate events; `sequence` derived from the current time so calendar clients pick up changes) and written to `out/michaels-cal.ics`.
5. The whole thing runs as a top-level `try/catch` that logs and `process.exit(1)`s on failure — there's no retry logic, so transient portal errors just fail the run.

Debugging artifacts (`login.html`, `schedule.html`, the two month JSON dumps, and the final `.ics`) are all written to `out/` on every run — useful for inspecting what the portal actually returned when scraping breaks.

### Fragility notes

The scraper depends on the exact HTML structure of a third-party portal we don't control (specific CSS selectors like `.etmScheduleTable > tr > td:not(.calTD-OutOfScope)`, `#htmlHeaderTable td`, hidden input names). If Michaels changes their portal markup, selectors in `getLoginParams()`/`fetchSchedule()` will need updating — check the dumped `out/*.html` files first when scraping breaks.
