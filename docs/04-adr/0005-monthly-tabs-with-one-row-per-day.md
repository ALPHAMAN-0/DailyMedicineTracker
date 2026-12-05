---
status: accepted
date: 2026-09-20
decision-makers: project maintainers
---

# One tab per month, one row per day

## Context and Problem Statement

The owner wants a history that is easy to read by month, as the README says. Medicines are added and removed over time, and removing a medicine must not delete its history. Dates use the Asia/Dhaka time zone. How should the spreadsheet be laid out?

## Decision Drivers

* Each month reads like a calendar in the spreadsheet
* A removed medicine keeps its history
* Today's doses are found quickly

## Considered Options

* One tab per calendar month, one row per day, one column per dose
* One tab for all days, one row per dose
* One tab per medicine

## Decision Outcome

Chosen option: "One tab per calendar month, one row per day, one column per dose", because each month is easy to read in the sheet, and a removed medicine keeps its history in the past tabs. Each calendar month has one tab, named like "September 2026". Each day has one row, with the date in column A. Each active dose has one column, labelled "medicine name - Dose n". The medicine list lives in a Medicines tab. Removing a medicine sets its `Active` flag to FALSE and records the date in `RemovedAt`.

### Consequences

* Good, because each month is easy to read in the sheet.
* Good, because a removed medicine keeps its history in past tabs.
* Good, because new dose columns are added to the current month tab when needed.
* Bad, because column labels depend on the medicine name. Renaming is not supported.
* Bad, because columns are added but never removed, so old columns stay in the tab.
* Bad, because a re-added medicine with the same name reuses its old columns (observed in `ensureColumnsForActiveMedicines`).
* Bad, because two active medicines with the same name share columns (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-06).

### Confirmation

`monthTabName` in `src/lib/date.ts` builds the tab name. `ensureMonthTab`, `ensureColumnsForActiveMedicines` and `upsertTodayRow` in `src/lib/sheets.ts` create the tab, add the dose columns and write the day's row. No automated test checks the layout (see the [RTM](../05-rtm/README.md)).

## Pros and Cons of the Options

### One tab for all days, one row per dose

* Good, because there is only one tab, and new rows are simple to append.
* Bad, because it is hard to read as a daily grid (inferred).

### One tab per medicine

* Good, because each medicine has its own history.
* Bad, because there are many tabs, and it is harder to see all medicines for one day.
* Bad, because the checklist shows all medicines for one day (inferred reason for not choosing it).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `src/lib/sheets.ts`, `src/lib/date.ts`, `README.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
