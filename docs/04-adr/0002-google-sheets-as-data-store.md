---
status: accepted
date: 2026-09-20
decision-makers: project maintainers
---

# Use Google Sheets as the data store

## Context and Problem Statement

The owner wants to open the medicine history like a spreadsheet at any time, as the README says. The data volume is small: one row a day and a short medicine list. The app runs on Vercel, where files written at run time are not kept between requests (inferred). Which data store should the app use?

## Decision Drivers

* The owner reads the history in a spreadsheet, with no export step
* No database server to run, pay for or maintain
* The data volume is small (one row a day)
* The app must not rely on files kept between requests (inferred)

## Considered Options

* Google Sheets through the Sheets API, with a service account
* A hosted SQL database (for example PostgreSQL)
* A local file (JSON or SQLite)

## Decision Outcome

Chosen option: "Google Sheets through the Sheets API, with a service account", because the owner can read the data in Google Sheets without an export, and no database server is needed. The app reads and writes one spreadsheet with the `googleapis` package, in `src/lib/sheets.ts`.

### Consequences

* Good, because the owner reads the history in Google Sheets with no export step.
* Good, because there is no database server to run.
* Good, because the bootstrap script creates the spreadsheet in one run (`scripts/bootstrap-sheet.mjs`).
* Bad, because there are no transactions. Each save makes several API calls.
* Bad, because rows are found by matching text, not by a key.
* Bad, because the app depends on the Google Sheets API and its quotas.
* Bad, because two saves at the same time can add two rows for one date (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-04).
* Bad, because medicine names are written with `USER_ENTERED`, so a name can be read as a formula (R-05).

### Confirmation

`package.json` depends on `googleapis`, and the reads and writes of the app go through `src/lib/sheets.ts`. Review checks that a new data access path does not bypass that file. No automated check exists.

## Pros and Cons of the Options

### A hosted SQL database (for example PostgreSQL)

* Good, because it has transactions and a typed schema.
* Good, because queries are easy to write.
* Bad, because it is one more service to set up, pay for and maintain.
* Bad, because the owner cannot open it like a spreadsheet without an export (inferred: the README asks for this).

### A local file (JSON or SQLite)

* Good, because there are no network calls and the code is simple.
* Bad, because files written at run time are not kept on serverless hosting (inferred).
* Bad, because the owner cannot open the data in a spreadsheet.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `src/lib/sheets.ts`, `scripts/bootstrap-sheet.mjs`, `package.json`, `README.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
