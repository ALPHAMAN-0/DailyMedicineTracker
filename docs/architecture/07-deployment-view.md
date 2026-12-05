# 7. Deployment view

## Build and run

| Task | Command | Source |
|------|---------|--------|
| Install dependencies | `npm install` | README |
| Run locally | `npm run dev` (port 3000) | `package.json`, `.claude/launch.json` |
| Production build | `npm run build` | `package.json` |
| Start the production build | `npm run start` | `package.json` |
| Lint | `npm run lint` | `package.json` |

The build and lint commands were not run for these docs. The docs were written from reading the code only.

## Environment variables

Names only. Values are never stored in the repo.

| Variable | Used by | Set in |
|----------|---------|--------|
| `GOOGLE_SERVICE_ACCOUNT_EMAIL` | `src/lib/sheets.ts`, `scripts/bootstrap-sheet.mjs` | Local env file and Vercel |
| `GOOGLE_SERVICE_ACCOUNT_PRIVATE_KEY` | `src/lib/sheets.ts`, `scripts/bootstrap-sheet.mjs` | Local env file and Vercel. Newlines are written as `\n`. |
| `GOOGLE_SHEET_ID` | `src/lib/sheets.ts` | Local env file and Vercel. Printed by the bootstrap script. |
| `APP_PASSCODE` | `src/app/api/auth/route.ts` | Local env file and Vercel |
| `SESSION_SECRET` | `src/lib/auth.ts` | Local env file and Vercel |
| `GOOGLE_SHEET_OWNER_EMAIL` | `scripts/bootstrap-sheet.mjs` | Local env file only (one-time bootstrap) |

The template with empty values is in `.env.example`.

## One-time setup

1. Create a Google Cloud project, enable the Sheets and Drive APIs, and create a service account with a JSON key (README).
2. Fill in the local env file from `.env.example`.
3. Run the bootstrap script once. It creates the spreadsheet, writes the Medicines header and shares the sheet with the owner.
4. Set `GOOGLE_SHEET_ID` from the script output.

## Deployment

```mermaid
flowchart LR
    Repo["GitHub repository"] --> Vercel["Vercel project"]
    EnvVars["Vercel environment variables"] --> Vercel
    Vercel --> App["Next.js app runtime"]
    App --> Sheet["Google Spreadsheet"]
```

- The README says to push the repo to GitHub, or to run `vercel` from the folder. (README)
- The repo has no `vercel.json`. Build and runtime settings come from the Vercel project. (inferred)
- No Dockerfile, compose file or CI workflow was found in the repo.
- Vercel is not verified from static reading. See [NFR-05 in the traceability matrix](../requirements/traceability-matrix.md).
