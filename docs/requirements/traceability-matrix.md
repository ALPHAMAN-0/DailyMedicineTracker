# Requirements traceability matrix

## Sources and legend

Requirements come from the repo [README](../../README.md) and are inferred from the code where the README is silent. Each row says which.

Status values:

- `Implemented`: the code does what the requirement says.
- `Partial`: the code does part of it, or a gap is known.
- `Not implemented`: described in the docs but missing from the code.
- `Unverified`: cannot be decided from static reading.

Verification is `None (no automated test)` for every row, because the repo has no test files.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | The owner unlocks the app with a passcode, which sets a signed session cookie | README.md | [§4](../architecture/04-solution-strategy.md), [ADR-0004](../adr/0004-passcode-session-cookie-auth.md) | `src/app/login/page.tsx`, `src/app/api/auth/route.ts`, `src/lib/auth.ts` | None (no automated test) | Implemented |
| FR-02 | Every page and API route needs a valid session, except the login page and the auth route | Inferred from code (README login step) | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-passcode-session-cookie-auth.md) | `src/proxy.ts`, `src/lib/auth.ts` | None (no automated test) | Implemented |
| FR-03 | The home page shows today's checklist, with one checkbox per dose for each active medicine | README.md | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `src/app/page.tsx`, `src/components/ChecklistForm.tsx`, `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-04 | "Save today" writes today's doses as one row in the current month tab | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-monthly-tabs-with-one-row-per-day.md) | `src/components/ChecklistForm.tsx`, `src/app/api/log/route.ts`, `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-05 | The month tab is created automatically the first time it is needed | README.md | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-monthly-tabs-with-one-row-per-day.md) | `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-06 | Each new medicine or dose gets a column in the current month tab | Inferred from code | [ADR-0005](../adr/0005-monthly-tabs-with-one-row-per-day.md) | `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-07 | The medicines page lists the active medicines | README.md | [§5](../architecture/05-building-block-view.md) | `src/app/medicines/page.tsx`, `src/components/MedicineList.tsx`, `src/app/api/medicines/route.ts` | None (no automated test) | Implemented |
| FR-08 | The owner adds a medicine with a name and 1 to 4 doses per day | README.md | [§8](../architecture/08-crosscutting-concepts.md) | `src/components/MedicineForm.tsx`, `src/app/api/medicines/route.ts`, `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-09 | Removing a medicine stops it appearing, and keeps its history in the sheet | README.md | [ADR-0005](../adr/0005-monthly-tabs-with-one-row-per-day.md) | `src/app/api/medicines/[id]/route.ts`, `src/components/MedicineList.tsx`, `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-10 | Dates and month names use the Asia/Dhaka time zone | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/lib/date.ts` | None (no automated test) | Implemented |
| FR-11 | The checklist shows "Saved for today." after a save, or an error message if the save fails | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/components/ChecklistForm.tsx` | None (no automated test) | Implemented |
| FR-12 | All history can be read by opening the Google Sheet | README.md | [ADR-0002](../adr/0002-google-sheets-as-data-store.md) | `src/lib/sheets.ts` | None (no automated test) | Implemented |
| FR-13 | A one-time script creates the spreadsheet and shares it with the owner | README.md | [§7](../architecture/07-deployment-view.md) | `scripts/bootstrap-sheet.mjs` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | The app serves a single user. There are no accounts or roles. | README.md | [§2](../architecture/02-architecture-constraints.md), [ADR-0004](../adr/0004-passcode-session-cookie-auth.md) | `src/lib/auth.ts` | None (no automated test) | Implemented |
| NFR-02 | Secrets are read from environment variables and are not stored in the repo | Inferred from code (`.env.example`, README) | [§7](../architecture/07-deployment-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `.env.example`, `src/lib/sheets.ts`, `src/lib/auth.ts`, `.gitignore` | None (no automated test) | Partial (the `.gitignore` has no rule for env files, see [§11](../architecture/11-risks-and-technical-debt.md), R-01) |
| NFR-03 | The session cookie is `httpOnly`, `sameSite` `lax`, and `secure` in production | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-passcode-session-cookie-auth.md) | `src/app/api/auth/route.ts` | None (no automated test) | Implemented |
| NFR-04 | The passcode and session token are compared in constant time | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/lib/auth.ts`, `src/app/api/auth/route.ts` | None (no automated test) | Implemented (a length mismatch returns early, which leaks the length only) |
| NFR-05 | The app is deployable to Vercel, with the environment variables set in the Vercel project | README.md | [§7](../architecture/07-deployment-view.md) | `package.json` | None (no automated test) | Unverified (no `vercel.json`, no deploy config in the repo) |
| NFR-06 | TypeScript runs in strict mode and ESLint is configured | Inferred from code | [§2](../architecture/02-architecture-constraints.md) | `tsconfig.json`, `eslint.config.mjs`, `package.json` | None (no automated test) | Implemented |

## Coverage summary

- Requirements: 19 in total, 13 functional (FR) and 6 non-functional (NFR).
- Automated tests: 0 of 19. The repo has no test script and no test files.
- Status: 17 Implemented, 1 Partial (NFR-02), 1 Unverified (NFR-05), 0 Not implemented.
- Source: 11 from the README, 8 inferred from code.

## Gaps

Requirements without tests:

- All 19 requirements. No automated tests exist.

Partial or unverified:

- NFR-02: the `.gitignore` has no rule that ignores env files such as .env.local.
- NFR-04: the comparison returns early on a length mismatch, so the length is not hidden.
- NFR-05: the Vercel deployment cannot be checked from the code.

Documented features missing from the code:

- None found. Every feature in the README is present in the code.

Known behaviour not covered by a requirement:

- Logout: there is no logout route (see [§8](../architecture/08-crosscutting-concepts.md)).
- Concurrent saves (R-04), formula input (R-05) and error handling (R-09) are risks in [§11](../architecture/11-risks-and-technical-debt.md). No requirement exists for them yet.
