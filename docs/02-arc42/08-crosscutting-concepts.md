# 8. Crosscutting concepts

This section describes the concepts that apply across the code: sessions, secrets, validation, errors, persistence, dates and caching.

## Authentication and sessions

- The owner enters one shared passcode (`APP_PASSCODE`). The Auth Route compares it with `timingSafeEqual` (`src/lib/auth.ts`).
- On success, the Auth Route sets the cookie `session`. Its value is an HMAC-SHA256 of the fixed text `authenticated`, keyed with `SESSION_SECRET`.
- The cookie is `httpOnly`, `sameSite` `lax`, `path` `/`, and `secure` when `NODE_ENV` is production. It lasts 365 days.
- The Session Proxy (`src/proxy.ts`) checks the cookie on each request. It skips the login page, the auth route, the Next.js static and image assets, and the favicon.
- There is no logout route. The token is the same for every sign-in. Changing `SESSION_SECRET` is the only way to end existing sessions (observed).
- The comparison in `timingSafeEqual` returns early when the two strings differ in length. The length of the passcode can therefore leak, but not its content (see NFR-04 in the [RTM](../05-rtm/README.md#non-functional-requirements)).

Decision record: [ADR-0004](../04-adr/0004-passcode-session-cookie-auth.md).

## Secrets and configuration

- All secrets and settings are read from environment variables at run time.
- The service account private key is read with `\n` replaced by real newlines (`src/lib/sheets.ts`).
- `.env.example` lists the variable names with empty values.
- The `.gitignore` file ignores the service account key files (names ending in `.json.key`, names starting with `service-account` and ending in `.json`) and PEM key files. It has no rule that ignores env files such as `.env` or `.env.local`. Only the example file is excluded from that rule (`!.env.example`), and no rule before it matches. See R-01 in [§11](11-risks-and-technical-debt.md).

## Validation

- Add medicine (`POST` on the Medicines Route): the name is trimmed and required. `doseCount` must be an integer from 1 to 4. Invalid input returns 400 with an error message.
- Save today (`POST` on the Log Route): the body must have a `checks` object. The values are not checked further. Each value is read with `Boolean`.
- Login (`POST` on the Auth Route): the passcode must be a string. Otherwise it is treated as wrong (401).
- The add form checks that the name is not empty before it sends the request.

## Error handling

- Route handlers return JSON with an error text for the cases above: 400, 401, and 500 when `APP_PASSCODE` is missing.
- Errors from the Google Sheets calls are not caught in the route handlers (observed). Next.js returns its default server error (inferred).
- The checklist shows "Couldn't save. Try again." when a save fails.
- The add form shows the server's error text, or "Couldn't add medicine".
- The remove button does not check the response status (observed in `src/components/MedicineList.tsx`).

## Persistence

- The spreadsheet is the only store. See [ADR-0002](../04-adr/0002-google-sheets-as-data-store.md).
- Today's row is found by matching the date text in column A (`upsertTodayRow`). Dose columns are found by matching the header text "medicine name - Dose n" (`doseColumnLabel`).
- Ranges use A1 notation with quoted tab names (`range` in `src/lib/sheets.ts`).
- Checks are written with `RAW` input. Medicine rows are written with `USER_ENTERED` input (see R-05 in [§11](11-risks-and-technical-debt.md)).
- A monthly tab is created on the first save of a month. The Medicines tab is created by the bootstrap script.

## Logging and monitoring

- No logging library is used. The only logging is `console.error` in the bootstrap script (observed).
- No monitoring or analytics code was found.

## Time and dates

- Dates come from `Intl.DateTimeFormat` with the Asia/Dhaka time zone (`src/lib/date.ts`).
- The month tab name is built from the date, for example "September 2026". The offset `+06:00` is written in `monthTabName`.

## Caching

- The Sheets client is created once and kept in module memory (`getSheetsClient`).
- Pages that read the sheet use `dynamic = "force-dynamic"` and are not cached.

## Internationalisation

- The UI is in English only. The root layout sets `lang="en"` (`src/app/layout.tsx`).

## Styling

- Plain CSS in `src/app/globals.css`, with classes such as `card`, `row`, `primary`, `danger`, `dose-row` and `dose-pill`.

## Testing approach

- Not applicable: the repository has no test script and no test file. See R-08 in [§11](11-risks-and-technical-debt.md).

**Evidence:** `src/lib/auth.ts`, `src/app/api/auth/route.ts`, `src/proxy.ts`, `src/lib/sheets.ts`, `src/lib/date.ts`, `src/app/layout.tsx`, `src/app/globals.css`, `.gitignore`, `.env.example`, `scripts/bootstrap-sheet.mjs`
