# Daily Medicine Tracker: documentation

The Daily Medicine Tracker is a single-user Next.js and TypeScript web app. The owner checks off daily medicine doses, and the data is kept in one Google Spreadsheet, with one tab per month. The app is deployed on Vercel.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|---------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and the [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md), and the [risks in arc42 §11](02-arc42/11-risks-and-technical-debt.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

- [Repository README](../README.md): the setup steps (Google Cloud, the bootstrap script, local run and Vercel deployment) and a user-level description of the app.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `896d751` | Whole repository. The docs were migrated to the five-pillar layout and checked against the code at this commit. |
