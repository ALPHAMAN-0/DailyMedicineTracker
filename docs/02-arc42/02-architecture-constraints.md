# 2. Architecture constraints

This section lists the technical, organisational and convention limits that shape the architecture.

## Technical constraints

| Constraint | Background / evidence |
|------------|------------------------|
| TypeScript with `strict` mode on | `tsconfig.json` (`"strict": true`) |
| Next.js 16 with the App Router, and React 19 | `package.json` (`next` `^16.3.5`, `react` `^19.3.0`) |
| Data is stored in one Google Spreadsheet, through `googleapis` and a service account | `src/lib/sheets.ts`, README |
| No database server | Follows from the choice of Google Sheets ([ADR-0002](../04-adr/0002-google-sheets-as-data-store.md)) |
| Hosted on Vercel | [ADR-0006](../04-adr/0006-deploy-the-app-on-vercel.md), README ("Deploying to Vercel") |
| Dates use the Asia/Dhaka time zone, fixed in code | `src/lib/date.ts` |
| 1 to 4 doses per medicine per day | `src/app/api/medicines/route.ts` |
| Node.js version is not pinned: no `engines` field and no version file | `package.json` (gap, see R-11 in [§11](11-risks-and-technical-debt.md)) |

## Organisational constraints

| Constraint | Background / evidence |
|------------|------------------------|
| Single user. There are no accounts, roles or sharing inside the app. | README ("single-user") |
| Secrets are supplied as environment variables and are never committed. | `.env.example`, README |
| No licence file and no deadline are stated in the repository. | Repository root |
| The docs are kept in the repository and change with the code. | [docs/README.md](../README.md) |

## Conventions observed in the code

- Route handlers live in `src/app/api/<name>/route.ts`.
- Interactive components are client components. They start with `"use client"`. Those in `src/components/` and the login page are client components.
- Imports use the `@/` alias, which maps to `src/`.
- Pages that read the sheet set `dynamic = "force-dynamic"`, so they are not cached.
- Environment variable names are read directly with `process.env`. There is no config module.

## Tooling

- `npm run lint` runs ESLint with the Next.js config (`eslint.config.mjs`).
- There is no test script and no test file in the repository.
- The repository has no CI workflow (`.github/workflows/` is absent).
- Type errors are not checked by a separate script. Next.js type-checks during `next build` (inferred from the Next.js default).

**Evidence:** `tsconfig.json`, `package.json`, `eslint.config.mjs`, `src/lib/sheets.ts`, `src/lib/date.ts`, `src/app/api/medicines/route.ts`, `.env.example`
