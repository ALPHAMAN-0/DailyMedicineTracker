# 1. Introduction and goals

## Purpose

The Daily medicine tracker is a simple, single-user app for recording daily medicine doses. Each day the user checks off the doses taken and saves. The data is kept in a Google Sheet with one tab per month, so the user can open it like a spreadsheet at any time (from the [README](../../README.md)).

## Key features

- Passcode unlock on the login page (`src/app/login/page.tsx`).
- Today's checklist, with one checkbox per dose for each active medicine (`src/app/page.tsx`).
- "Save today" writes one row for today into the current month's tab.
- Add a medicine with 1 to 4 doses per day (`src/app/medicines/page.tsx`).
- Remove a medicine. It stops appearing from then on, and its history stays in the past sheet tabs.

The app shows only today. All history and reporting is done in the Google Sheet.

## Top quality goals

| Priority | Goal | How the code supports it |
|----------|------|--------------------------|
| 1 | Today's doses are saved correctly | `upsertTodayRow` in `src/lib/sheets.ts` updates today's row if it exists, or appends one. |
| 2 | Only the owner can read or change the data | Passcode and signed cookie (`src/lib/auth.ts`), enforced by `src/proxy.ts`. |
| 3 | The data is easy to read without the app | One Google Sheet, one tab per month (see [ADR-0002](../adr/0002-google-sheets-as-data-store.md) and [ADR-0005](../adr/0005-monthly-tabs-with-one-row-per-day.md)). |
| 4 | Little to run and maintain (inferred) | No database server. The app is hosted on Vercel and uses Google Sheets for storage. |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Owner and only user | Records doses each day and reads the history in the Google Sheet. |
| Maintainer and deployer (inferred) | Sets the environment variables, runs the bootstrap script once, and deploys to Vercel. |
| Google Sheets | Holds the data. The app uses the Sheets API with a service account. |
