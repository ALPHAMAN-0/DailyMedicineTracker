---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current design are hard to recover. The code shows what was built, but not why. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Records must sit in the repository, next to the code they describe
* Records must change in the same commit (or pull request) as the code change
* A record must show the options and trade-offs, not only the result

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

The same commit (or pull request) as an architecture change includes a new ADR, and the [ADR index](README.md) lists every record. No automated check in the repository enforces this; review does.

## Pros and Cons of the Options

### Wiki page outside the repository

* Good, because it is easy to edit and can hold images.
* Bad, because it lives outside the repository, so it drifts from the code.
* Bad, because it is not reviewed with code changes.

### Commit messages only

* Good, because it needs no extra files.
* Bad, because commit messages are hard to find and read.
* Bad, because they do not show which decisions are still in force.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `docs/04-adr/README.md`, commit `896d751`. This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. Decisions made before this ADR were backfilled from the code and are listed in the [ADR index](README.md). MADR: https://adr.github.io/madr/
