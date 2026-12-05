# 7. Deployment view

This section says where the app runs, which environments are visible and how it is configured. The deployment diagram is on [C4 deployment view](../03-c4-model/05-deployment.md).

## Infrastructure

- The Web App runs on Vercel, as the README says ([ADR-0006](../04-adr/0006-deploy-the-app-on-vercel.md)).
- The data is in one Google Spreadsheet, which the app reaches through the Google Sheets API ([ADR-0002](../04-adr/0002-google-sheets-as-data-store.md)).
- The Bootstrap Script runs once from a developer machine (inferred), then is not needed.
- The repository has no `vercel.json`, Dockerfile, compose file or CI workflow. The build and runtime settings are therefore set in the Vercel project, not in the code (inferred).

## Environments

| Environment | How it is reached | Source |
|-------------|-------------------|--------|
| Local development | `npm run dev` on port 3000, with a local env file (`.env.local`) | `package.json`, `.claude/launch.json`, README |
| Production | The Vercel project's URL. The URL is not in the repository. | README ("Deploying to Vercel") |
| Preview deployments | Not visible in the repository (inferred) | Not applicable: no Vercel configuration in the repository |

## One-time setup

1. Create a Google Cloud project, enable the Google Sheets API and the Google Drive API, and create a service account with a JSON key (README).
2. Copy `.env.example` to a local env file and fill in the values.
3. Run the bootstrap script once. It creates the spreadsheet, writes the Medicines header and shares the sheet with the owner.
4. Set `GOOGLE_SHEET_ID` to the spreadsheet ID printed by the script, locally and in the Vercel project.

## Build and run

| Task | Command | Source |
|------|---------|--------|
| Install dependencies | `npm install` | README |
| Run locally | `npm run dev` (port 3000) | `package.json`, `.claude/launch.json` |
| Production build | `npm run build` | `package.json` |
| Start the production build | `npm run start` | `package.json` |
| Lint | `npm run lint` | `package.json` |

The build and lint commands were not run for these docs. The docs were written from reading the code only.

## Configuration

Names only. The values are never stored in the repository. The template with empty values is `.env.example`.

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `GOOGLE_SERVICE_ACCOUNT_EMAIL` | Service account identity used by the Sheets client | Yes, for the app and the bootstrap script |
| `GOOGLE_SERVICE_ACCOUNT_PRIVATE_KEY` | Service account private key. Newlines are written as `\n`. | Yes, for the app and the bootstrap script |
| `GOOGLE_SHEET_ID` | ID of the spreadsheet the app reads and writes | Yes, for the app |
| `APP_PASSCODE` | The shared passcode that unlocks the app | Yes, for the app |
| `SESSION_SECRET` | Key for the HMAC of the session cookie | Yes, for the app |
| `GOOGLE_SHEET_OWNER_EMAIL` | Account the bootstrap script shares the spreadsheet with | Only for the one-time bootstrap, in a local env file |

**Evidence:** `README.md`, `.env.example`, `package.json`, `.claude/launch.json`, `scripts/bootstrap-sheet.mjs`, `src/lib/sheets.ts`, `src/lib/auth.ts`, `src/app/api/auth/route.ts`
