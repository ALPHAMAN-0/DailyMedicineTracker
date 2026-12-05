# 12. Glossary

This section defines the terms used in the code and in these docs, in alphabetical order.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short file that records one decision. See the [ADR index](../04-adr/README.md). |
| App Router | The Next.js routing model, which uses the folders under `src/app`. |
| arc42 | The template for the 12 architecture sections in this folder. |
| Auth Route | The route `POST /api/auth`. It checks the passcode and sets the session cookie. |
| Bootstrap Script | `scripts/bootstrap-sheet.mjs`. Run once to create and share the spreadsheet. |
| C4 model | A set of diagrams at four zoom levels. See the [C4 pages](../03-c4-model/README.md). |
| Client component | A React component marked `"use client"`, which runs in the browser. The Checklist Component, the forms and the list are client components. |
| Dose | One time a medicine is taken in a day. Shown as a checkbox. The number of doses per day is 1 to 4. |
| Dose column | A column in a month tab. Its header is "medicine name - Dose n". |
| MADR | Markdown Architectural Decision Records, the format of the ADRs in this repository. |
| Medicine | One item the owner takes. It has an ID, a name, a dose count and an `Active` flag, and it is one row of the Medicines tab. |
| Medicines tab | The sheet tab that holds the medicine list. Created by the bootstrap script. |
| Month tab | A sheet tab for one calendar month, named like "September 2026". It holds one row per day. It is created on the first save of the month. |
| Owner | The single user of the app. |
| Passcode | The shared secret that unlocks the app. Its value is set in `APP_PASSCODE`. |
| RTM | Requirements traceability matrix. The requirements, their design, code and tests. See the [RTM](../05-rtm/README.md). |
| Server component | A Next.js page that runs on the server. The Home Page and the Medicines Page are server components. |
| Service account | The Google identity that the app uses to call the Sheets API. Its email and private key are in environment variables. |
| Session cookie | The cookie named `session`. Its value is an HMAC-SHA256 of a fixed text, keyed with `SESSION_SECRET`. |
| Session Proxy | The Next.js request hook in `src/proxy.ts`. It checks the session cookie. |
| Soft delete | Removing a medicine by setting `Active` to FALSE and `RemovedAt` to a date. The row is kept. |
| Spreadsheet ID | The ID of the Google Spreadsheet, held in `GOOGLE_SHEET_ID`. |
| Today row | The row in the month tab whose date is today in Asia/Dhaka. |
| Vercel | The hosting platform for the Web App. See [ADR-0006](../04-adr/0006-deploy-the-app-on-vercel.md). |

**Evidence:** `src/proxy.ts`, `src/lib/sheets.ts`, `src/lib/auth.ts`, `src/app/api/auth/route.ts`, `scripts/bootstrap-sheet.mjs`, `src/app/page.tsx`
