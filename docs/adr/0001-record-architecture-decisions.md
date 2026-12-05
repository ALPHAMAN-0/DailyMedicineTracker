# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-12-05 is the date of the earliest evidence (these docs). The repo had no earlier decision record.

## Context
The app has several choices that shape it: the data store, the framework, the access model and the sheet layout. None of them is written down in the repo. The code shows what was built, but not why. The team is one owner with a maintainer role, so the reasons are easy to lose.

## Decision
We record architecture decisions as short Markdown files in `docs/adr/`, in the Nygard format, numbered in order. We never rewrite an accepted ADR. A changed decision gets a new ADR that supersedes the old one.

## Alternatives Considered
### Alternative 1: Wiki pages
- **Pros**: Easy to edit. Can hold diagrams and images.
- **Cons**: Lives outside the repo, so it drifts from the code. Not reviewed with code changes.
- **Why not**: (inferred) The docs are meant to change in the same pull request as the code.

### Alternative 2: Commit messages only
- **Pros**: No extra files.
- **Cons**: Hard to find and read. Does not show the decisions that are still in force.
- **Why not**: (inferred) A decision record should be found by its title and status.

## Consequences
### Positive
- Decisions and their reasons are in the repo, next to the code.
- Reviewers can see when a decision changes.

### Negative
- Each decision needs a short written record. This takes time.

### Risks
- Records can go out of date if they are not updated with the code.
