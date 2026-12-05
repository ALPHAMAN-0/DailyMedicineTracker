# 3. Context and scope

## Business context

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Owner (single user) | Passcode, dose check-offs, new medicine names and doses per day | Today's checklist, saved log rows, medicine list |
| Google Sheet (opened by the owner) | Rows written by the app | History read by the owner in Google Sheets |
| Maintainer (inferred) | Environment variables, bootstrap run, deploy | Deployed app and spreadsheet |

## Technical context

| Channel | Protocol and details | Source |
|---------|----------------------|--------|
| Browser to app | Browser requests to the Next.js app. Session cookie. | `src/proxy.ts`, `src/app/api/auth/route.ts` |
| App to Google Sheets API | `googleapis` client, service account JWT, scope `spreadsheets` | `src/lib/sheets.ts` |
| Bootstrap script to Google APIs | Sheets and Drive API, scopes `spreadsheets` and `drive.file`. Runs once, from a developer machine. | `scripts/bootstrap-sheet.mjs` |
| Vercel to app | Hosting and runtime. Environment variables are set in the Vercel project. | README |

## Context diagram

```mermaid
flowchart LR
    Owner["Owner in a browser"] --> App["Medicine tracker web app"]
    App --> Sheet["Google Spreadsheet Daily Medicine Tracker Data"]
    Owner --> Sheet
    Maintainer["Maintainer"] --> Boot["scripts bootstrap-sheet.mjs"]
    Boot --> Sheet
    Boot --> Drive["Google Drive API share only"]
    Maintainer --> Vercel["Vercel project settings"]
    Vercel --> App
```

## Scope

In scope: the web app, its API routes, and the bootstrap script.

Out of scope: the Google Sheet's own features (charts, formulas, sharing), Google Cloud project setup (done by hand, see README), and any other app.
