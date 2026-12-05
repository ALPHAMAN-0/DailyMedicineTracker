# 4. Solution strategy

The key choices, and where each one is recorded:

| Area | Choice | Why (from the code and README, or inferred) | Record |
|------|--------|---------------------------------------------|--------|
| Language and framework | TypeScript, Next.js App Router, React | One repo holds the UI, the server code and the API routes. Vercel hosts Next.js apps. (inferred) | [ADR-0003](../adr/0003-nextjs-app-router-with-typescript.md) |
| Data store | One Google Spreadsheet, accessed with the Sheets API | The owner wants to open the data like Excel. No database server is needed. | [ADR-0002](../adr/0002-google-sheets-as-data-store.md) |
| Data layout | One tab per month, one row per day, one column per dose | Easy to read month by month in the sheet. | [ADR-0005](../adr/0005-monthly-tabs-with-one-row-per-day.md) |
| Access control | One shared passcode, then a signed cookie checked by the proxy | Single user, so no accounts are needed. | [ADR-0004](../adr/0004-passcode-session-cookie-auth.md) |
| Rendering | Pages read the sheet on each request. Forms are client components. | Today's checklist must reflect the sheet, so pages are not cached. | [ADR-0003](../adr/0003-nextjs-app-router-with-typescript.md) |
| Removing a medicine | Soft delete. The row is kept, with `Active` set to FALSE and a `RemovedAt` date. | Keeps the history of the medicine. Small detail, not recorded as an ADR. | [§8](08-crosscutting-concepts.md) |
| Time zone | Fixed to Asia/Dhaka in `src/lib/date.ts` | The user is in that time zone. The date of a row and the month tab name depend on it. | [§8](08-crosscutting-concepts.md) |

## How the pieces fit

The browser loads pages from the Next.js app. The proxy checks the session cookie first. Pages and API routes call the functions in `src/lib/sheets.ts`, which call the Google Sheets API. Interactive forms call the API routes with `fetch`.
