# 11. Risks and technical debt

This section lists the risks and the debt found in the code, the config and the git history. The highest priority comes first. Items marked (inferred) are reasoned from the code and not seen in use.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | Env files can be committed by mistake. `.gitignore` has no rule for `.env` or `.env.local`. Only the example file is named, in a negation (`!.env.example`). | `.gitignore` (checked: `.env` and `.env.local` are not ignored) | High: a real passcode or service account key could reach a public repository. | Add a rule that ignores `.env*`, and keep `.env.example` tracked. Check `git status` before each commit, and scan with gitleaks before each push. |
| R-02 | One shared session token. It never changes, the server does not check its age, and there is no logout. A copied cookie works for 365 days. | `src/lib/auth.ts`, `src/app/api/auth/route.ts` | High: the data is health-related. | Use a random session ID checked on the server, add an expiry and a logout route. Rotate `SESSION_SECRET` if a cookie leaks. |
| R-03 | No rate limit on the passcode. The passcode is the only barrier. | `src/app/api/auth/route.ts` (inferred risk) | High: a guessed passcode gives full access. | Add a rate limit or lock-out on the Auth Route. Use a long passcode. |
| R-14 | Earlier commits added injected code and later removed it: a hidden payload after a long run of spaces in `eslint.config.mjs` (commit `7897c2f`), and an auto-run VS Code task, a font payload and loaders (commit `a98f44e`). The files read for these docs contain none of it. `package-lock.json` was not reviewed. | Git history: `7897c2f`, `a98f44e` | High if it returns: code runs when the lint config loads. | Review every change to config files and the lock file in each commit. Check `package.json` for install hooks before installing packages. |
| R-04 | Concurrent saves can add two rows for the same date. The code reads the Date column, then appends or updates, with no lock. | `upsertTodayRow` in `src/lib/sheets.ts` (inferred) | Medium: a duplicate row for one date. | Keep one user at a time, or serialise the writes per date. |
| R-05 | Formula input. Medicine rows are written with `USER_ENTERED`, so a name that starts with an equals sign is read by Sheets as a formula. | `addMedicine` and `removeMedicine` in `src/lib/sheets.ts` | Medium: a formula runs in the owner's spreadsheet. | Write names with `RAW` input, or prefix text that starts with an equals sign. |
| R-07 | Many Sheets API calls per request. Each save and each page load makes several reads, which can be slow or reach the quota. | `getTodayChecklist`, `saveTodayLog` (inferred) | Medium: slow pages, or quota errors. | Batch the reads. Cache the tab list for a short time. |
| R-06 | Column labels depend on the medicine name. Two active medicines with the same name share columns. Renaming is not supported. | `doseColumnLabel`, `ensureColumnsForActiveMedicines` | Medium: two medicines share one column. | Use the medicine ID in the column label, or block duplicate names in the Medicines Route. |
| R-08 | No automated tests. Date logic, column letters, auth and the sheet layout are untested. | No test script or test file in `package.json` | Medium: changes can break behaviour without notice. | Add unit tests for `src/lib/date.ts`, `src/lib/auth.ts` and `columnLetter`. |
| R-09 | Missing error handling. Sheets errors are not caught in the route handlers. The remove button ignores the response status. Removing an unknown ID returns 200. | `src/app/api/log/route.ts`, `src/components/MedicineList.tsx`, `removeMedicine` | Medium: the owner may think a save or removal worked when it did not. | Catch errors in the routes and return a clear status. Check `res.ok` in the remove handler. |
| R-10 | The README architecture diagram is wrong. It shows a generic database and an auth provider. The app uses a Google Spreadsheet and a passcode cookie. | README (Architecture section) | Low: misleading for new readers. | Replace the README diagram with a link to the [C4 pages](../03-c4-model/README.md). |
| R-11 | Node.js version is not pinned. | `package.json` has no `engines` field. No Node version file exists. | Low: a different runtime may behave differently. | Add an `engines` field to `package.json`. |
| R-12 | The time zone offset `+06:00` is written in `monthTabName`. | `src/lib/date.ts` | Low. Asia/Dhaka has no daylight saving time. | Keep it, and cover it with a test. |
| R-13 | `INSTRUCTION.md` in the repository root describes an unrelated project, not this app. This documentation does not use it. | `INSTRUCTION.md` | Low: confusing for readers and AI agents. | Remove it if it was added by mistake. |

## Technical debt summary

- No automated tests (R-08).
- No error handling in the route handlers (R-09).
- No `engines` pin (R-11).
- The README architecture diagram is out of date (R-10).
- Env files are not ignored by git (R-01).

**Evidence:** `.gitignore`, `src/lib/auth.ts`, `src/app/api/auth/route.ts`, `src/lib/sheets.ts`, `src/lib/date.ts`, `src/components/MedicineList.tsx`, `src/app/api/log/route.ts`, `package.json`, `eslint.config.mjs`, `README.md`, `INSTRUCTION.md`, git commits `7897c2f` and `a98f44e`
