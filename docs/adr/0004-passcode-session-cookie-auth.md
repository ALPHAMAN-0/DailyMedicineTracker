# ADR-0004: Use a shared passcode and a signed session cookie

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest evidence is the current code, which has no dates.

## Context
The app has one user and holds health-related records. It is reachable on a public URL once deployed (README). The owner needs a simple lock, not user accounts. The README asks for a passcode and a signed session cookie.

## Decision
A single passcode, set in `APP_PASSCODE`, unlocks the app. After a correct passcode, the server sets a cookie named `session`. Its value is an HMAC-SHA256 of the text `authenticated`, keyed with `SESSION_SECRET`. The proxy in `src/proxy.ts` checks this cookie on each request.

## Alternatives Considered
### Alternative 1: User accounts with an identity provider (for example OAuth sign-in)
- **Pros**: Named users. Standard sign-in and sign-out flows.
- **Cons**: More setup. Needs a provider and user records. The app has one user.
- **Why not**: (inferred) The README describes a single-user app with a passcode.

### Alternative 2: HTTP basic auth set in the hosting settings
- **Pros**: No code needed.
- **Cons**: Browser pop-up. Less control over the cookie and the login page.
- **Why not**: (inferred) The repo has its own login page.

## Consequences
### Positive
- Little code. No user table.
- The cookie is `httpOnly`, `sameSite` `lax`, and `secure` in production.
- The passcode is compared in constant time.

### Negative
- One shared secret. Anyone with the passcode has full access.
- The session token never changes. There is no logout route.
- The cookie lasts 365 days.

### Risks
- No rate limit on the passcode (see [§11](../architecture/11-risks-and-technical-debt.md), R-03).
- A copied cookie works until `SESSION_SECRET` changes (R-02).
