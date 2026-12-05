# 5. Building block view

This section shows the main parts of the system and what each one is responsible for.

## Level 1: white box of the whole system

The system has two containers: the Web App and the Bootstrap Script. The Web App has the building blocks in the table below. The diagram is on [C4 Level 2](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Session Proxy | Lets a request through when the session cookie is valid. Otherwise redirects to the login page. | `src/proxy.ts` |
| Login Page | Passcode form. Posts the passcode, then opens the home page. | `src/app/login/page.tsx` |
| Auth Route | Checks the passcode and sets the session cookie. | `src/app/api/auth/route.ts` |
| Home Page | Today's date and the checklist. Reads the sheet on each request. | `src/app/page.tsx` |
| Checklist Component | Dose checkboxes and "Save today". | `src/components/ChecklistForm.tsx` |
| Medicines Page | Lists the active medicines and hosts the add form. | `src/app/medicines/page.tsx` |
| Medicine List Component | Lists the medicines and removes them. | `src/components/MedicineList.tsx` |
| Medicine Form Component | Name and doses-per-day form. | `src/components/MedicineForm.tsx` |
| Log Route | Saves today's checks. | `src/app/api/log/route.ts` |
| Medicines Route | Lists and adds medicines. | `src/app/api/medicines/route.ts` |
| Medicine Delete Route | Removes one medicine by ID. | `src/app/api/medicines/[id]/route.ts` |
| Sheets Data Layer | All reads and writes to the spreadsheet. | `src/lib/sheets.ts` |
| Auth Helpers | Session token (HMAC-SHA256) and the comparison of secrets. | `src/lib/auth.ts` |
| Date Helpers | Today's date, the display date and the month tab name, in Asia/Dhaka. | `src/lib/date.ts` |
| Root Layout | HTML shell (`lang="en"`) and global styles. | `src/app/layout.tsx`, `src/app/globals.css` |
| Bootstrap Script | One-time creation and sharing of the spreadsheet. | `scripts/bootstrap-sheet.mjs` |
| Build and lint configuration | Next.js, TypeScript and ESLint settings. | `next.config.ts`, `tsconfig.json`, `eslint.config.mjs` |

## Level 2: inside the important blocks

### Web App

The Web App's components are on [C4 Level 3](../03-c4-model/03-component.md). The table above lists them with their source paths.

### Sheets Data Layer

`src/lib/sheets.ts` is the largest source file. It has four groups of functions.

| Group | Functions | Responsibility |
|-------|-----------|----------------|
| Medicines tab | `getMedicines`, `addMedicine`, `removeMedicine` | Reads and writes the persistent medicine list. |
| Monthly tab | `ensureMonthTab`, `getHeaderRow`, `ensureColumnsForActiveMedicines`, `upsertTodayRow` | Creates the month tab, adds dose columns and writes today's row. |
| High-level | `getTodayChecklist`, `saveTodayLog` | Used by the Home Page and the Log Route. |
| Helpers | `getSheetsClient`, `getSpreadsheetId`, `range`, `columnLetter`, `doseColumnLabel` | Client set-up, A1 ranges and column labels. |

## Important interfaces

- The Web App's own API: `POST` on `/api/auth`, `POST` on `/api/log`, `GET` and `POST` on `/api/medicines`, and `DELETE` on `/api/medicines/[id]`. Bodies are JSON.
- The Sheets Data Layer to the Google Sheets API, through `googleapis`.

**Evidence:** `src/proxy.ts`, `src/app/`, `src/components/`, `src/lib/sheets.ts`, `src/lib/auth.ts`, `src/lib/date.ts`, `scripts/bootstrap-sheet.mjs`, `next.config.ts`, `tsconfig.json`, `eslint.config.mjs`
