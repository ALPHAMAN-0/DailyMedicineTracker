# ADR-0005: One tab per month, one row per day

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest evidence is the current code, which has no dates.

## Context
The owner wants a history that is easy to read by month (README: "creating that tab automatically"). Medicines are added and removed over time. Removing a medicine must not delete its history. Dates use the Asia/Dhaka time zone.

## Decision
Each calendar month has one tab, named like "September 2026". Each day has one row, with the date in column A. Each active dose has one column, labelled "medicine name - Dose n". The medicine list lives in a Medicines tab. Removing a medicine sets its Active flag to FALSE and records the date in RemovedAt.

## Alternatives Considered
### Alternative 1: One tab for all days, one row per dose
- **Pros**: One tab. Simple to append.
- **Cons**: Hard to read as a daily grid.
- **Why not**: (inferred) The month tabs are meant to be read like a calendar.

### Alternative 2: One tab per medicine
- **Pros**: Each medicine has its own history.
- **Cons**: Many tabs. Harder to see all medicines for one day.
- **Why not**: (inferred) The checklist shows all medicines for one day.

## Consequences
### Positive
- Each month is easy to read in the sheet.
- Removed medicines keep their history in past tabs.
- New dose columns are added to the current month tab when needed.

### Negative
- Column labels depend on the medicine name. Renaming is not supported.
- Columns are added but never removed. Old columns stay in the tab.
- Re-adding a removed medicine with the same name reuses its old columns (observed).

### Risks
- Two active medicines with the same name share columns (see [§11](../architecture/11-risks-and-technical-debt.md), R-06).
