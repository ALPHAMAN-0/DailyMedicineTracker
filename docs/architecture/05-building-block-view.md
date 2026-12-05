# 5. Building block view

## Level 1: white box

```mermaid
flowchart TD
    Browser["Browser"] --> Proxy["src/proxy.ts session gate"]
    Proxy --> Pages["App pages src/app"]
    Proxy --> Routes["API route handlers src/app/api"]
    Pages --> Components["Client components src/components"]
    Components --> Routes
    Pages --> Sheets["Sheets data layer src/lib/sheets.ts"]
    Routes --> Sheets
    Routes --> Auth["Auth helpers src/lib/auth.ts"]
    Proxy --> Auth
    Pages --> Dates["Date helpers src/lib/date.ts"]
    Sheets --> Dates
    Sheets --> GoogleSheets["Google Sheets API"]
    Bootstrap["scripts bootstrap-sheet.mjs"] --> GoogleSheets
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Session gate | Lets a request through when the session cookie is valid. Otherwise redirects to the login page. | `src/proxy.ts` |
| Login page | Passcode form. Calls the auth route, then opens the home page. | `src/app/login/page.tsx` |
| Auth route | Checks the passcode and sets the session cookie. | `src/app/api/auth/route.ts` |
| Home page | Today's date and the checklist. Reads the sheet on each request. | `src/app/page.tsx` |
| Checklist component | Dose checkboxes and "Save today". | `src/components/ChecklistForm.tsx` |
| Medicines page | Lists active medicines and hosts the add form. | `src/app/medicines/page.tsx` |
| Medicine list component | Lists medicines and removes them. | `src/components/MedicineList.tsx` |
| Medicine form component | Name and doses-per-day form. | `src/components/MedicineForm.tsx` |
| Log route | Saves today's checks. | `src/app/api/log/route.ts` |
| Medicines routes | List and add medicines. | `src/app/api/medicines/route.ts` |
| Medicine delete route | Removes one medicine by ID. | `src/app/api/medicines/[id]/route.ts` |
| Sheets data layer | All reads and writes to the spreadsheet. | `src/lib/sheets.ts` |
| Auth helpers | Session token, HMAC and constant-time comparison. | `src/lib/auth.ts` |
| Date helpers | Today's date, display date and month tab name in Asia/Dhaka. | `src/lib/date.ts` |
| Root layout | HTML shell and global styles. | `src/app/layout.tsx`, `src/app/globals.css` |
| Bootstrap script | One-time creation and sharing of the spreadsheet. | `scripts/bootstrap-sheet.mjs` |
| Build configuration | Next.js, TypeScript and ESLint settings. | `next.config.ts`, `tsconfig.json`, `eslint.config.mjs` |

## Level 2: the Sheets data layer

`src/lib/sheets.ts` is the largest file. It has three groups of functions.

```mermaid
flowchart TD
    High["getTodayChecklist and saveTodayLog"] --> MedTab["Medicines tab getMedicines addMedicine removeMedicine"]
    High --> MonthTab["Monthly tab ensureMonthTab getHeaderRow"]
    High --> Cols["ensureColumnsForActiveMedicines"]
    High --> Upsert["upsertTodayRow"]
    MonthTab --> Client["getSheetsClient and getSpreadsheetId"]
    MedTab --> Client
    Cols --> Client
    Upsert --> Client
```

| Group | Functions | Responsibility |
|-------|-----------|----------------|
| Medicines tab | `getMedicines`, `addMedicine`, `removeMedicine` | Reads and writes the persistent medicine list. |
| Monthly tab | `ensureMonthTab`, `getHeaderRow`, `ensureColumnsForActiveMedicines`, `upsertTodayRow` | Creates the month tab, adds dose columns and writes today's row. |
| High-level | `getTodayChecklist`, `saveTodayLog` | Used by the home page and the log route. |
| Helpers | `getSheetsClient`, `getSpreadsheetId`, `range`, `columnLetter`, `doseColumnLabel` | Client setup, A1 ranges and column names. |
