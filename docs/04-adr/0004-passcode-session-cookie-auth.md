---
status: accepted
date: 2026-09-20
decision-makers: project maintainers
---

# Use a shared passcode and a signed session cookie

## Context and Problem Statement

The app has one user and shows health-related records. Once deployed, it is reachable on a public URL (README). The owner needs a simple lock, not user accounts. How should the app check that a visitor is the owner?

## Decision Drivers

* Only the owner can read or change the data
* One user, so no accounts, roles or user table are needed
* Little code to maintain

## Considered Options

* A shared passcode, then a signed session cookie
* User accounts with an identity provider (for example OAuth sign-in)
* HTTP basic authentication set in the hosting settings

## Decision Outcome

Chosen option: "A shared passcode, then a signed session cookie", because the app has one user, and a passcode with a signed cookie needs little code. A single passcode in `APP_PASSCODE` unlocks the app. After a correct passcode, the server sets a cookie named `session`. Its value is an HMAC-SHA256 of the text `authenticated`, keyed with `SESSION_SECRET`. The proxy in `src/proxy.ts` checks this cookie on each request.

### Consequences

* Good, because there is little code and no user table.
* Good, because the cookie is `httpOnly`, `sameSite` `lax`, and `secure` in production.
* Good, because the passcode is compared with a constant-time function (`timingSafeEqual`, see the Confirmation).
* Bad, because there is one shared secret. Anyone with the passcode has full access.
* Bad, because the session token never changes, and there is no logout route.
* Bad, because the cookie lasts 365 days.
* Bad, because there is no rate limit on the passcode (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-03).
* Bad, because a copied cookie works until `SESSION_SECRET` changes (R-02).

### Confirmation

`src/app/api/auth/route.ts` sets the cookie with the flags above. `src/proxy.ts` checks it on every page and API route, except the login page, the auth route and static assets. The comparison in `src/lib/auth.ts` returns early when the two strings differ in length, so the length of the passcode can leak. The content is compared in constant time only for equal lengths.

## Pros and Cons of the Options

### User accounts with an identity provider

* Good, because users are named and sign-in and sign-out follow standard flows.
* Bad, because it needs more setup, a provider and user records.
* Neutral, because the app has one user (inferred reason for not choosing it).

### HTTP basic authentication in the hosting settings

* Good, because it needs no code.
* Bad, because the browser shows a pop-up.
* Bad, because the app has less control over the cookie and the login page (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `src/proxy.ts`, `src/lib/auth.ts`, `src/app/api/auth/route.ts`, `src/app/login/page.tsx`, `README.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
