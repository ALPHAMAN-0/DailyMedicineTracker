# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| Medicine | One item the user takes. Stored in the Medicines tab with an ID, a name, a dose count and an Active flag. |
| Dose | One time a medicine is taken in a day. Shown as a checkbox. Doses per day are 1 to 4. |
| Dose column | A column in a month tab. Its header is "medicine name - Dose n". |
| Medicines tab | The sheet tab that holds the medicine list. Created by the bootstrap script. |
| Month tab | A sheet tab for one month, named like "September 2026". Holds one row per day. Created on the first save of the month. |
| Today row | The row in the month tab whose Date is today in Asia/Dhaka. |
| Soft delete | Removing a medicine by setting Active to FALSE and RemovedAt to a date. The row is kept. |
| Passcode | The shared secret that unlocks the app. Set in `APP_PASSCODE`. |
| Session cookie | The cookie named `session`. Holds an HMAC of a fixed text, keyed with `SESSION_SECRET`. |
| Proxy | The Next.js request hook in `src/proxy.ts`. Checks the session cookie. |
| Service account | The Google identity the app uses to call the Sheets API. Its email and private key are in environment variables. |
| Spreadsheet ID | The ID of the Google Sheet, held in `GOOGLE_SHEET_ID`. |
| Bootstrap script | `scripts/bootstrap-sheet.mjs`. Run once to create and share the spreadsheet. |
| Server component | A Next.js page that runs on the server. The home and medicines pages are server components. |
| Client component | A component marked `"use client"`. The checklist, add form and list are client components. |
| App Router | The Next.js routing model under `src/app`. |
| ADR | Architecture Decision Record. See [adr/README.md](../adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| RTM | Requirements traceability matrix. See [traceability matrix](../requirements/traceability-matrix.md). |
