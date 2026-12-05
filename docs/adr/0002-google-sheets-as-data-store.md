# ADR-0002: Use Google Sheets as the data store

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest evidence is the current code, which has no dates.

## Context
The owner wants to open the medicine history like a spreadsheet at any time (README). The data volume is small: one row a day, and a short medicine list. The app runs on Vercel, which does not keep local files between requests (inferred). A server database would be one more service to run.

## Decision
We store all data in one Google Spreadsheet. The app reads and writes it through the Google Sheets API v4, using the `googleapis` package and a service account (`src/lib/sheets.ts`).

## Alternatives Considered
### Alternative 1: Hosted SQL database (for example Postgres)
- **Pros**: Transactions. Typed schema. Easy queries.
- **Cons**: One more service to set up, pay for and maintain. The owner cannot open it like a spreadsheet without an export.
- **Why not**: (inferred) The README asks for the data to be readable in a spreadsheet.

### Alternative 2: Local file (JSON or SQLite)
- **Pros**: No network calls. Simple code.
- **Cons**: Files written at run time are not kept on serverless hosting (inferred). The owner cannot open the data in a spreadsheet.
- **Why not**: (inferred) Hosting on Vercel and the spreadsheet requirement.

## Consequences
### Positive
- The owner reads the history in Google Sheets with no export step.
- No database server to run.
- The bootstrap script creates the sheet in one run.

### Negative
- No transactions. Each save makes several API calls.
- Rows are found by matching text, not by key.
- The app depends on the Google Sheets API and its quotas.

### Risks
- Two saves at the same time can add two rows for one date (see [§11](../architecture/11-risks-and-technical-debt.md), R-04).
- Medicine names are written with `USER_ENTERED`, so a name can be read as a formula (R-05).
