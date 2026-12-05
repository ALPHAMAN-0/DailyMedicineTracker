# Architecture (arc42)

This folder describes the architecture of the Daily Medicine Tracker. It follows the [arc42](https://arc42.org) template, with one file per section.

The app is a single-user web app built with Next.js 16 and React 19, written in TypeScript. It is deployed on Vercel. It stores all data in one Google Spreadsheet, through the Google Sheets API with a service account. A shared passcode unlocks the app, and a signed session cookie keeps the owner signed in. The Session Proxy checks that cookie on every page and API route, except the login page, the auth route and static assets.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the app does for the owner, and the four quality goals |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Fixed choices: TypeScript strict, Next.js 16, the spreadsheet, no database server, the Asia/Dhaka time zone |
| 3 | [Context and scope](03-context-and-scope.md) | The owner, the spreadsheet, the maintainer and the interfaces between them |
| 4 | [Solution strategy](04-solution-strategy.md) | How each goal is reached, and the ADR that holds the reason |
| 5 | [Building block view](05-building-block-view.md) | The files and what each one is responsible for |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios: unlock, save today, add a medicine, remove a medicine |
| 7 | [Deployment view](07-deployment-view.md) | Vercel, the spreadsheet, the environment variables and the build commands |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Sessions, secrets, validation, errors, persistence, dates and caching |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The list of ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | The quality tree and the quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Known risks, with evidence and mitigations |
| 12 | [Glossary](12-glossary.md) | The terms used in the code and the docs |

## Quick tour

For a ten-minute overview, read §1 (what the app is for), §3 (its context), §4 (the key choices) and §5 (the files). The diagrams are on the [C4 pages](../03-c4-model/README.md). The decisions are in the [ADR index](../04-adr/README.md). The requirements are in the [RTM](../05-rtm/README.md).

**Evidence:** `README.md`, `package.json`, `src/proxy.ts`, `src/lib/sheets.ts`
