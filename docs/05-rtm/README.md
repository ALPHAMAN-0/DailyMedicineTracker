# Requirements traceability matrix

The requirements come from the repository [README](../../README.md). Where the README is silent, they are inferred from the code, and each row says which. They were traced against commit `896d751` on 2026-12-06. Each row links the requirement to its design (arc42 section and ADR), its source files and its tests.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

Verification is `None (no automated test)` for every row, because the repository has no test script and no test file. This matrix never claims that a test passes.

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The owner unlocks the app with a passcode, which sets a signed session cookie | `README.md` | [§4](../02-arc42/04-solution-strategy.md), [ADR-0004](../04-adr/0004-passcode-session-cookie-auth.md) | `src/app/login/page.tsx`, `src/app/api/auth/route.ts`, `src/lib/auth.ts` | None (no automated test) | Implemented |
| FR-02 | Every page and API route needs a valid session, except the login page, the auth route and static assets | Inferred from code (README login step) | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-passcode-session-cookie-auth.md) | `src/proxy.ts`, `src/lib/auth.ts` | None (no automated test) | Implemented |
| FR-03 | The home page shows today's checklist, with one checkbox per dose for each active medicine | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `src/app/page.tsx`, `src/components/ChecklistForm.tsx`, `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-04 | "Save today" writes today's doses as one row in the current month tab | `README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-monthly-tabs-with-one-row-per-day.md) | `src/components/ChecklistForm.tsx`, `src/app/api/log/route.ts`, `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-05 | The month tab is created automatically the first time it is needed | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-monthly-tabs-with-one-row-per-day.md) | `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-06 | Each new medicine or dose gets a column in the current month tab | Inferred from code | [ADR-0005](../04-adr/0005-monthly-tabs-with-one-row-per-day.md) | `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-07 | The medicines page lists the active medicines | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `src/app/medicines/page.tsx`, `src/components/MedicineList.tsx`, `src/app/api/medicines/route.ts` | None (no automated test) | Implemented |
| FR-08 | The owner adds a medicine with a name and 1 to 4 doses per day | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `src/components/MedicineForm.tsx`, `src/app/api/medicines/route.ts`, `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-09 | Removing a medicine stops it appearing, and keeps its history in the sheet | `README.md` | [ADR-0005](../04-adr/0005-monthly-tabs-with-one-row-per-day.md), [§4](../02-arc42/04-solution-strategy.md) | `src/app/api/medicines/[id]/route.ts`, `src/components/MedicineList.tsx`, `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-10 | Dates and month names use the Asia/Dhaka time zone | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/lib/date.ts` | None (no automated test) | Implemented |
| FR-11 | The checklist shows "Saved for today." after a save, or an error message if the save fails | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/components/ChecklistForm.tsx` | None (no automated test) | Implemented |
| FR-12 | All history can be read by opening the Google Spreadsheet | `README.md` | [ADR-0002](../04-adr/0002-google-sheets-as-data-store.md) | `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-13 | A one-time script creates the spreadsheet and shares it with the owner | `README.md` | [§7](../02-arc42/07-deployment-view.md) | `scripts/bootstrap-sheet.mjs` | None (no automated test) | Implemented |
| FR-14 | Saving again on the same day updates today's row, and does not add a second one | Inferred from code (README: "Save today" writes one row) | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-monthly-tabs-with-one-row-per-day.md) | `src/lib/sheets.ts` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | The app serves a single user. There are no accounts or roles. | `README.md` | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0004](../04-adr/0004-passcode-session-cookie-auth.md) | `src/lib/auth.ts` | None (no automated test) | Implemented |
| NFR-02 | Secrets are read from environment variables and are not stored in the repository | Inferred from code (`.env.example`, README) | [§7](../02-arc42/07-deployment-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `.env.example`, `src/lib/sheets.ts`, `src/lib/auth.ts`, `.gitignore` | None (no automated test) | Partial |
| NFR-03 | The session cookie is `httpOnly`, `sameSite` `lax`, and `secure` in production | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0004](../04-adr/0004-passcode-session-cookie-auth.md) | `src/app/api/auth/route.ts` | None (no automated test) | Implemented |
| NFR-04 | The passcode and the session token are compared in constant time | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/lib/auth.ts`, `src/app/api/auth/route.ts` | None (no automated test) | Implemented |
| NFR-05 | The app is deployable to Vercel, with the environment variables set in the Vercel project | `README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0006](../04-adr/0006-deploy-the-app-on-vercel.md) | `package.json` | None (no automated test) | Unverified |
| NFR-06 | TypeScript runs in strict mode and ESLint is configured | Inferred from code | [§2](../02-arc42/02-architecture-constraints.md) | `tsconfig.json`, `eslint.config.mjs`, `package.json` | None (no automated test) | Implemented |
| NFR-07 | The session cookie expires after 365 days | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0004](../04-adr/0004-passcode-session-cookie-auth.md) | `src/app/api/auth/route.ts` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 21 (14 FR, 7 NFR) |
| With an automated test | 0 of 21 |
| Implemented / Partial / Not implemented / Unverified / Removed | 19 / 1 / 0 / 1 / 0 |
| Source | 11 from the README, 10 inferred from code |

## Gaps

Requirements without tests:

- All 21 requirements. The repository has no test script and no test file.

Partial or unverified:

- NFR-02: `.gitignore` has no rule that ignores env files such as `.env` or `.env.local` (R-01 in [§11](../02-arc42/11-risks-and-technical-debt.md)). The committed `.env.example` has empty values, so no secret value was found in the tracked files.
- NFR-04: the comparison returns early when the two strings differ in length, so the length can leak. The content is not revealed by that early return.
- NFR-05: the Vercel deployment cannot be checked from the code. The repository has no `vercel.json`.

Documented features missing from the code:

- None found. Every feature in the README is present in the code.

Known behaviour not covered by a requirement:

- Logout: there is no logout route (see [§8](../02-arc42/08-crosscutting-concepts.md)).
- Rate limit on the passcode (R-03), concurrent saves (R-04), formula input (R-05) and error handling in the routes (R-09) are risks in [§11](../02-arc42/11-risks-and-technical-debt.md). No requirement exists for them yet.
