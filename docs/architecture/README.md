# Architecture (arc42)

This folder describes the architecture of the Daily medicine tracker. It follows the [arc42](https://arc42.org) template, with one file per section.

The app is a single-user web app built with Next.js and deployed on Vercel. It stores all data in one Google Spreadsheet, using the Google Sheets API with a service account. A shared passcode unlocks the app, and a signed session cookie keeps the user signed in. The proxy checks that cookie on every page and API route, except the login page and the auth route.

| # | Section | File |
|---|---------|------|
| 1 | Introduction and goals | [01-introduction-and-goals.md](01-introduction-and-goals.md) |
| 2 | Architecture constraints | [02-architecture-constraints.md](02-architecture-constraints.md) |
| 3 | Context and scope | [03-context-and-scope.md](03-context-and-scope.md) |
| 4 | Solution strategy | [04-solution-strategy.md](04-solution-strategy.md) |
| 5 | Building block view | [05-building-block-view.md](05-building-block-view.md) |
| 6 | Runtime view | [06-runtime-view.md](06-runtime-view.md) |
| 7 | Deployment view | [07-deployment-view.md](07-deployment-view.md) |
| 8 | Crosscutting concepts | [08-crosscutting-concepts.md](08-crosscutting-concepts.md) |
| 9 | Architecture decisions | [09-architecture-decisions.md](09-architecture-decisions.md) |
| 10 | Quality requirements | [10-quality-requirements.md](10-quality-requirements.md) |
| 11 | Risks and technical debt | [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md) |
| 12 | Glossary | [12-glossary.md](12-glossary.md) |

Decision records are in the [ADR index](../adr/README.md). Requirements are in the [traceability matrix](../requirements/traceability-matrix.md).
