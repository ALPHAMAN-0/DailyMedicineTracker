---
status: accepted
date: 2026-09-20
decision-makers: project maintainers
---

# Build the app with Next.js App Router and TypeScript

## Context and Problem Statement

The app needs a browser UI with checkboxes and forms. It also needs server code that keeps the service account key private and calls the Google Sheets API. The README says the app is deployed on Vercel. Which framework and language should one repository use for both parts?

## Decision Drivers

* The service account key must stay on the server
* One project should hold the UI, the server code and the API routes
* Type errors should be caught before the code runs

## Considered Options

* Next.js App Router with TypeScript
* A React single-page app with a separate API server
* A static site that calls Google Sheets from the browser

## Decision Outcome

Chosen option: "Next.js App Router with TypeScript", because it keeps the UI, the server code and the API routes in one project, and it keeps environment variables on the server. The app uses Next.js 16, React 19 and TypeScript in strict mode. Pages that read the sheet run on the server. Forms and lists are client components. API routes are route handlers under `src/app/api`.

### Consequences

* Good, because there is one project for the UI, the server code and the API.
* Good, because environment variables stay on the server.
* Good, because type checking and lint are configured in the repository.
* Bad, because the framework is large for a small app.
* Bad, because framework upgrades change APIs. The code uses the newer `src/proxy.ts` file and awaits route `params`.

### Confirmation

`package.json` lists `next` (`^16.3.5`) and `react` (`^19.3.0`). `tsconfig.json` sets `"strict": true`. Route handlers live under `src/app/api/`, and the session check is in `src/proxy.ts`. Review checks upgrades against these files.

## Pros and Cons of the Options

### A React single-page app with a separate API server

* Good, because the front end and the back end are clearly separated.
* Bad, because there are two projects to build, deploy and keep in step.
* Neutral, because the app is small and one owner runs it (inferred reason for not choosing it).

### A static site that calls Google Sheets from the browser

* Good, because there is no server code.
* Bad, because the service account key would have to reach the browser.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `package.json`, `tsconfig.json`, `src/app/`, `src/proxy.ts`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
