# 11. Risks and technical debt

Each item was seen in the code or config. Items marked (inferred) are reasoned from the code and not observed in use.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | Env files may be committed by mistake. The `.gitignore` has no rule for env files such as .env.local. It only has a negation for the example file, with no matching rule before it. | `.gitignore` | Add a rule that ignores all env files, and keep the example file tracked. Check `git status` before each commit. |
| R-02 | One shared session token. It never changes, has no expiry on the server, and there is no logout. A copied cookie works for 365 days. | `src/lib/auth.ts`, `src/app/api/auth/route.ts` | Add a random session ID with a server-side or expiry check, and a logout route. Rotate `SESSION_SECRET` if a cookie leaks. |
| R-03 | No rate limit on the passcode. A single passcode is the only barrier. | `src/app/api/auth/route.ts` (inferred risk) | Add a rate limit or lock-out on the auth route. Use a long passcode. |
| R-04 | Concurrent saves may add two rows for the same date. The code reads the Date column and then appends or updates, with no lock. | `upsertTodayRow` in `src/lib/sheets.ts` (inferred) | Keep one user at a time. Or serialise writes per date. |
| R-05 | Formula injection. Medicine rows are written with `USER_ENTERED`, so a name that starts with an equals sign is read by Sheets as a formula. | `addMedicine` and `removeMedicine` in `src/lib/sheets.ts` | Write names with `RAW` input, or prefix text that starts with an equals sign. |
| R-06 | Column names depend on the medicine name. Two active medicines with the same name share columns. Renaming is not supported. | `doseColumnLabel`, `ensureColumnsForActiveMedicines` | Use the medicine ID in the column label, or block duplicate names in the add-medicine route. |
| R-07 | Many Sheets API calls per request. Each save and each page load makes several reads. This can be slow or hit quota. | `getTodayChecklist`, `saveTodayLog` (inferred) | Batch the reads. Cache the tab list for a short time. |
| R-08 | No automated tests. Date logic, column letters, auth and the sheet layout are untested. | No test script or test file in `package.json` | Add unit tests for `src/lib/date.ts`, `src/lib/auth.ts` and `columnLetter`. |
| R-09 | Missing error handling. Sheets errors are not caught in the route handlers. The remove button ignores the response status. Removing an unknown ID returns 200. | `src/app/api/log/route.ts`, `src/components/MedicineList.tsx`, `removeMedicine` | Catch errors in the routes and return a clear status. Check `res.ok` in the remove handler. |
| R-10 | Wrong README diagram. The README diagram shows a generic database and auth provider. The app uses a Google Sheet and a passcode cookie. | README (Architecture section) | Use the diagrams in [§5](05-building-block-view.md) and [§3](03-context-and-scope.md), or update the README diagram. |
| R-11 | Node.js version not pinned. | `package.json` has no `engines` field. No Node version file exists in the repo. | Add an `engines` field to `package.json`. |
| R-12 | Hard-coded time zone offset in the month name. | `monthTabName` in `src/lib/date.ts` | Low risk. Asia/Dhaka has no daylight saving time. Keep, and note it in tests. |
| R-13 | Unrelated file in the repo root. `INSTRUCTION.md` describes a different project. It is not part of this app and is not documented here. | `INSTRUCTION.md` | Remove it from this repo if it was added by mistake. |

## Technical debt summary

- No tests (R-08).
- No error handling in the routes (R-09).
- No `engines` pin (R-11).
- The README architecture diagram is out of date (R-10).
