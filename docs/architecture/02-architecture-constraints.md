# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| TypeScript with `strict` mode on | `tsconfig.json` |
| Next.js 16 (App Router) with React 19 | `package.json` (`next` ^16.3.5, `react` ^19.3.0) |
| Data is stored in a Google Spreadsheet, through `googleapis` and a service account | `src/lib/sheets.ts`, README |
| No database server | Follows from the choice of Google Sheets (see [ADR-0002](../adr/0002-google-sheets-as-data-store.md)) |
| Hosted on Vercel | README ("Deploying to Vercel") |
| Dates use the Asia/Dhaka time zone, fixed in code | `src/lib/date.ts` |
| 1 to 4 doses per medicine per day | `src/app/api/medicines/route.ts` |
| Node.js version is not pinned. There is no `engines` field and no version file in the repo. | `package.json` (inferred gap) |

## Organisational constraints

| Constraint | Source |
|------------|--------|
| Single user. There are no accounts, roles or sharing inside the app. | README ("single-user") |
| Secrets are provided as environment variables and are never committed. | `.env.example`, README |
| The docs are kept in the repo and reviewed with the code. | [docs/README.md](../README.md) |

## Conventions observed in the code

- Route handlers live in `src/app/api/<name>/route.ts`.
- Interactive components are client components. They start with `"use client"` and live in `src/components/`.
- Imports use the `@/` alias, which maps to `src/`.
- Pages that read the sheet set `dynamic = "force-dynamic"`, so they are not cached.
- Environment variable names are read directly with `process.env`. There is no config module.

## Tooling

- `npm run lint` runs ESLint with the Next.js config (`eslint.config.mjs`).
- There is no test script and no test file in the repo.
