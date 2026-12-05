# Docs

Documentation for the Daily medicine tracker. The docs live in this repo, next to the code.

## What is here

| Folder | What it holds | Start here |
|--------|---------------|------------|
| `architecture/` | arc42 architecture, one file per section (12 sections) | [architecture/README.md](architecture/README.md) |
| `adr/` | Architecture Decision Records | [adr/README.md](adr/README.md) |
| `requirements/` | Requirements traceability matrix | [requirements/traceability-matrix.md](requirements/traceability-matrix.md) |

The setup steps and a user-level description of the app are in the repo [README](../README.md).

## Docs as code

- Docs live in the repo next to the code. They are Markdown files with Mermaid diagrams, which GitHub renders.
- A change to the code that changes how it works also changes the docs, in the same pull request.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. To change a decision, write a new ADR that supersedes it, and mark the old one as superseded.
- Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
- These docs were reconstructed from the code on 2026-12-05. Items marked `(inferred)` are not stated in the repo.
