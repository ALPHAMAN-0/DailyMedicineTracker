# 8. Crosscutting concepts

## Authentication and sessions

- The user enters one shared passcode (`APP_PASSCODE`). The auth route compares it with `timingSafeEqual` (`src/lib/auth.ts`).
- On success, the auth route sets the cookie `session`. The value is an HMAC-SHA256 of the fixed text `authenticated`, keyed with `SESSION_SECRET`.
- The cookie is `httpOnly`, `sameSite` `lax`, `path` set to the site root, and `secure` when `NODE_ENV` is production. It lasts 365 days.
- `src/proxy.ts` checks the cookie on every request. It skips the login page, the auth route, Next.js static and image assets, and the favicon.
- There is no logout route. The token does not change between sign-ins. Changing `SESSION_SECRET` is the only way to end existing sessions (observed).

## Secrets and configuration

- All secrets and settings are read from environment variables at run time.
- The service account private key is read with `\n` replaced by real newlines (`src/lib/sheets.ts`).
- `.env.example` lists the variable names with empty values.
- The `.gitignore` file ignores service account key files (names ending in json.key, names starting with service-account and ending in .json) and PEM key files. It has no rule that ignores env files such as .env.local. See [§11](11-risks-and-technical-debt.md).

## Validation

- Add medicine (POST on the medicines route): name is trimmed and required. `doseCount` must be an integer from 1 to 4. Invalid input returns 400 with an error message.
- Save today (POST on the log route): the body must have a `checks` object. The values are not checked further. Each value is read with `Boolean`.
- Login (POST on the auth route): the passcode must be a string. Otherwise it is treated as wrong.
- The add form checks that the name is not empty before it sends the request.

## Error handling

- Route handlers return JSON with an error text for the cases above (400, 401, and 500 when `APP_PASSCODE` is missing).
- Errors from the Google Sheets calls are not caught in the route handlers (observed). Next.js returns its default server error (inferred).
- The checklist shows "Couldn't save. Try again." when a save fails.
- The add form shows the server error text, or "Couldn't add medicine".
- The remove button does not check the response status (observed in `src/components/MedicineList.tsx`).

## Persistence

- The spreadsheet is the only store. See [ADR-0002](../adr/0002-google-sheets-as-data-store.md).
- Rows are found by matching the date text in column A (`upsertTodayRow`). Dose columns are found by matching the header text `<name> - Dose <n>`.
- Ranges use A1 notation with quoted tab names (`range` in `src/lib/sheets.ts`).
- Checks are written with `RAW` input. Medicine rows are written with `USER_ENTERED` input (see [§11](11-risks-and-technical-debt.md)).
- Monthly tabs are created on the first save of a month. The Medicines tab is created by the bootstrap script.

## Logging and monitoring

- No logging library is used. The only logging is `console.error` in the bootstrap script (observed).
- No monitoring or analytics code was found.

## Time and dates

- Dates come from `Intl.DateTimeFormat` with the Asia/Dhaka time zone (`src/lib/date.ts`).
- The month tab name is built from the date, for example "September 2026". The offset `+06:00` is hard-coded in `monthTabName`.

## Caching

- The Sheets client is created once and kept in module memory (`getSheetsClient`).
- Pages that read the sheet use `dynamic = "force-dynamic"` and are not cached.

## Internationalisation

- The UI is in English only. The root layout sets `lang="en"` (`src/app/layout.tsx`).

## Styling

- Plain CSS in `src/app/globals.css`, with classes such as `card`, `row`, `primary` and `danger`.
