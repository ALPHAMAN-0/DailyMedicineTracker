# C4 model: the architecture diagrams

The C4 model shows a software architecture as a set of maps at different zoom levels, like a map service. Each level answers a different question, and each page of this folder holds one level.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The system as one box, its users and the external systems it talks to | Everyone |
| 2 | [02-container.md](02-container.md) | The runnable parts (web app, script) and the external systems they use | Technical people |
| 3 | [03-component.md](03-component.md) | The main parts inside the web app | Developers |
| 4 | [04-code.md](04-code.md) | The one typed entity in the code | Developers |
| supplementary | [05-deployment.md](05-deployment.md) | Where the containers run | Developers, operators |

A container in C4 is anything that runs or stores data separately. Here the containers are the Web App (a Next.js server and browser app) and the Bootstrap Script (a Node.js script). A container is not the same as a Docker container.

The diagrams use the names below. The same names appear in [arc42](../02-arc42/README.md), the [ADRs](../04-adr/README.md) and the [RTM](../05-rtm/README.md).

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow has a label: a verb phrase, then the protocol or technology in brackets.
3. Every diagram has a heading that gives its level and scope.
4. A diagram has at most about 20 elements. Larger areas are split into separate diagrams.
5. Names are the same on every level and on every other page.
6. Only what exists. Every element and arrow is backed by code or configuration. Environment variable names are shown, never their values.

## Names used everywhere

| Name | Type | Meaning |
|------|------|---------|
| Owner | Person | The single user who records doses and reads the history |
| Maintainer | Person | Sets up the environment, runs the bootstrap script and deploys (inferred role) |
| Daily Medicine Tracker | Software system | The whole system |
| Web App | Container | Next.js 16 app: pages, client components, route handlers, session proxy |
| Bootstrap Script | Container | `scripts/bootstrap-sheet.mjs`, run once to create and share the spreadsheet |
| Google Spreadsheet | External system (data store) | The spreadsheet "Daily Medicine Tracker Data", with a Medicines tab and one tab per month |
| Google Drive API | External system | Shares the spreadsheet with the owner (used by the Bootstrap Script only) |
| Vercel | External system (hosting) | Hosts and runs the Web App |
