# 3. Context and scope

This section shows who and what the system talks to, and where its border lies.

## Business context

| Partner | What it sends to the system | What it gets back |
|---------|-----------------------------|-------------------|
| Owner (single user) | Passcode, dose check-offs, new medicine names and doses per day | Today's checklist, saved log rows, the medicine list |
| Google Spreadsheet (opened by the owner) | Rows written by the app | The history, which the owner reads in Google Sheets |
| Maintainer (inferred) | Environment variables, one bootstrap run, deploys | The deployed app and the spreadsheet |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Browser to Web App | HTTPS. JSON for the API routes. Session cookie named `session`. | `src/proxy.ts`, `src/app/api/auth/route.ts` |
| Web App to Google Spreadsheet | REST over HTTPS, through `googleapis`. Service account JWT with the scope `https://www.googleapis.com/auth/spreadsheets`. Endpoint details come from the library. | `src/lib/sheets.ts` |
| Bootstrap Script to Google APIs | REST over HTTPS, through `googleapis`. Scopes `spreadsheets` and `drive.file`. Runs once, from a developer machine (inferred). | `scripts/bootstrap-sheet.mjs` |
| Vercel to Web App | Platform hosting. Environment variables are set in the Vercel project. | README, [ADR-0006](../04-adr/0006-deploy-the-app-on-vercel.md) |

The diagrams are on the C4 pages: [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Scope

In scope: the web app, its API routes, and the bootstrap script.

Out of scope: the features of Google Sheets itself (charts, formulas, sharing beyond the one share done by the bootstrap script), the Google Cloud project set-up (done by hand, see the README), and any other app.

**Evidence:** `src/proxy.ts`, `src/lib/sheets.ts`, `scripts/bootstrap-sheet.mjs`, `src/app/api/auth/route.ts`, `README.md`
