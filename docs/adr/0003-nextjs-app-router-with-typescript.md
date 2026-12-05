# ADR-0003: Build the app with Next.js App Router and TypeScript

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest evidence is the current code, which has no dates.

## Context
The app needs a browser UI with checkboxes and forms. It also needs server code to hold the service account key and to call the Google Sheets API. The README says the app is deployed on Vercel. A single repo should hold both parts.

## Decision
We build the app with Next.js 16 using the App Router, React 19 and TypeScript in strict mode. Pages that read the sheet run on the server. Forms and lists are client components. API routes are route handlers under `src/app/api`.

## Alternatives Considered
### Alternative 1: React single-page app with a separate API server
- **Pros**: Clear split between front end and back end.
- **Cons**: Two projects to build, deploy and keep in step.
- **Why not**: (inferred) The app is small and one owner runs it.

### Alternative 2: Static site that calls Google Sheets from the browser
- **Pros**: No server code.
- **Cons**: The service account key would have to reach the browser.
- **Why not**: (inferred) The code keeps the key in server-only environment variables.

## Consequences
### Positive
- One project for the UI, server code and API.
- Environment variables stay on the server.
- Type checking and lint are configured in the repo.

### Negative
- The framework is large for a small app.
- Framework upgrades change APIs. The code uses the newer `proxy.ts` file and awaits route `params`.

### Risks
- Upgrading Next.js or React may need code changes in the routes and the proxy.
