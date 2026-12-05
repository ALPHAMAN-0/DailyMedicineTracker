# 1. Introduction and goals

This section says what the Daily Medicine Tracker is for, who uses it and which qualities matter most.

## Purpose

The Daily Medicine Tracker is a simple, single-user web app for recording daily medicine doses. Each day the owner checks off the doses taken and saves. The data is kept in a Google Spreadsheet with one tab per month, so the owner can open it like a spreadsheet at any time (see the [README](../../README.md)).

## Key features

- Passcode unlock on the login page (`src/app/login/page.tsx`). Requirement FR-01.
- Today's checklist, with one checkbox per dose for each active medicine (`src/app/page.tsx`). FR-03.
- "Save today" writes one row for today into the current month's tab. FR-04.
- Add a medicine with 1 to 4 doses per day (`src/app/medicines/page.tsx`). FR-08.
- Remove a medicine. It stops appearing from then on, and its history stays in the past tabs. FR-09.

The app shows only today. All history and reporting is done in the Google Spreadsheet. The full list of requirements is in the [RTM](../05-rtm/README.md#functional-requirements).

## Top quality goals

| Priority | Quality goal | Motivation | Requirements |
|----------|--------------|------------|--------------|
| 1 | Reliability: today's doses are saved and shown again on reload | The saved doses are the record the app exists for (inferred) | FR-03, FR-04, FR-14 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 2 | Security: only the owner can read or change the data | The app holds health-related records. It has one shared passcode and a signed session cookie ([ADR-0004](../04-adr/0004-passcode-session-cookie-auth.md)). | NFR-01, NFR-02, NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Usability: the history is readable without the app | The README says the owner can open the sheet like Excel at any time ([ADR-0002](../04-adr/0002-google-sheets-as-data-store.md)). | FR-12 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 4 | Maintainability: little to run and maintain (inferred) | No database server ([ADR-0002](../04-adr/0002-google-sheets-as-data-store.md)). Hosted on Vercel ([ADR-0006](../04-adr/0006-deploy-the-app-on-vercel.md)). | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Owner (the only user) | Records doses each day and reads the history in the spreadsheet. |
| Maintainer (inferred) | Sets the environment variables, runs the bootstrap script once and deploys to Vercel. |

**Evidence:** `README.md`, `src/app/page.tsx`, `src/app/medicines/page.tsx`, `src/app/login/page.tsx`, `src/lib/sheets.ts`, `src/app/api/auth/route.ts`
