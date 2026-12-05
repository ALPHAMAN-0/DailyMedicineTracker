# 4. Solution strategy

This section says how the main goals are reached and which decision records hold the reasons.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Language and framework | TypeScript, Next.js App Router and React in one repository. The repository holds the UI, the server code and the API routes. | [ADR-0003](../04-adr/0003-nextjs-app-router-with-typescript.md) |
| Storage without a database server | One Google Spreadsheet, read and written through the Sheets API with a service account | [ADR-0002](../04-adr/0002-google-sheets-as-data-store.md) |
| A history the owner can read (§1, goal 3) | One tab per calendar month, one row per day, one column per dose | [ADR-0005](../04-adr/0005-monthly-tabs-with-one-row-per-day.md) |
| Only the owner gets in (§1, goal 2) | One shared passcode, then a signed session cookie checked by the session proxy | [ADR-0004](../04-adr/0004-passcode-session-cookie-auth.md) |
| Today's checklist always reflects the sheet (§1, goal 1) | Pages that read the sheet run on the server on each request (`force-dynamic`). Forms and lists are client components. | [ADR-0003](../04-adr/0003-nextjs-app-router-with-typescript.md) |
| The service account key never reaches the browser | The key is read from an environment variable, in server code only | [ADR-0002](../04-adr/0002-google-sheets-as-data-store.md), [ADR-0003](../04-adr/0003-nextjs-app-router-with-typescript.md) |
| Removing a medicine keeps its history | Soft delete: the row stays, `Active` is set to FALSE and `RemovedAt` gets today's date | [ADR-0005](../04-adr/0005-monthly-tabs-with-one-row-per-day.md), [§8](08-crosscutting-concepts.md) |
| Little to run (§1, goal 4) | Hosting on Vercel, with environment variables set in the Vercel project | [ADR-0006](../04-adr/0006-deploy-the-app-on-vercel.md) |
| Dates match the owner's day | The time zone is fixed to Asia/Dhaka in `src/lib/date.ts` | [§8](08-crosscutting-concepts.md) |

## How the pieces fit

The browser loads pages from the Next.js app. The session proxy checks the session cookie before a page or API route runs. Pages and API routes call the functions in `src/lib/sheets.ts`, which call the Google Sheets API. Forms call the API routes with `fetch`. The component view is on the [C4 Level 3 page](../03-c4-model/03-component.md).

**Evidence:** `src/app/page.tsx`, `src/app/medicines/page.tsx`, `src/proxy.ts`, `src/lib/sheets.ts`, `src/lib/date.ts`, `README.md`
