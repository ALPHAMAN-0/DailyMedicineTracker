# Architecture Decision Records

This folder records the significant technical decisions of the Daily Medicine Tracker in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-google-sheets-as-data-store.md) | Use Google Sheets as the data store | accepted | 2026-09-20 |
| [0003](0003-nextjs-app-router-with-typescript.md) | Build the app with Next.js App Router and TypeScript | accepted | 2026-09-20 |
| [0004](0004-passcode-session-cookie-auth.md) | Use a shared passcode and a signed session cookie | accepted | 2026-09-20 |
| [0005](0005-monthly-tabs-with-one-row-per-day.md) | One tab per month, one row per day | accepted | 2026-09-20 |
| [0006](0006-deploy-the-app-on-vercel.md) | Deploy the app on Vercel | accepted | 2026-09-20 |

ADRs 0002 to 0006 were backfilled from the code. Their dates are the date of the earliest git evidence. The format is in [template.md](template.md).

## Adding a decision

1. Copy [template.md](template.md) to the next free number, `NNNN-short-title.md`. Numbers are never reused.
2. Fill it in with `status: proposed`, and commit it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged. Add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one's status to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
