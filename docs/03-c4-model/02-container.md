# C4 Level 2: Container, Daily Medicine Tracker

This diagram opens the Daily Medicine Tracker box. It shows the two containers, the Web App and the Bootstrap Script, and the external systems they use. It is for technical readers.

```mermaid
flowchart TB
    owner(["<b>Owner</b><br/>[Person]<br/>Uses the app in a browser"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Runs the bootstrap script once"])
    subgraph boundary ["Daily Medicine Tracker [Software System]"]
        web["<b>Web App</b><br/>[Container: Next.js 16, React 19, TypeScript]<br/>Serves the login page, the checklist, the medicine list and the API routes"]
        boot["<b>Bootstrap Script</b><br/>[Container: Node.js script]<br/>Creates the spreadsheet and shares it, once"]
    end
    sheet["<b>Google Spreadsheet</b><br/>[External System: Google Sheets]<br/>Holds the medicine list and the daily log"]
    drive["<b>Google Drive API</b><br/>[External System]<br/>Shares files with a user"]

    owner -->|"Uses the app in a browser<br/>[HTTPS]"| web
    owner -->|"Reads the history in<br/>[HTTPS]"| sheet
    web -->|"Reads and writes the data using<br/>[REST/HTTPS, service account]"| sheet
    maintainer -->|"Runs once, with the service account<br/>[Node.js CLI]"| boot
    boot -->|"Creates the spreadsheet and writes its header using<br/>[REST/HTTPS]"| sheet
    boot -->|"Shares the spreadsheet with the owner using<br/>[REST/HTTPS]"| drive

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class owner,maintainer c4person
    class web,boot c4container
    class sheet,drive c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Owner | Person | Browser | Unlocks the app and records doses |
| Maintainer | Person | Terminal (inferred role) | Runs the bootstrap script once |
| Web App | Container | Next.js 16 (App Router), React 19, TypeScript, `googleapis` | Serves the pages and API routes, checks the session and reads and writes the spreadsheet |
| Bootstrap Script | Container | Node.js, `googleapis` | Creates the spreadsheet, writes the Medicines header and shares the sheet with the owner |
| Google Spreadsheet | External system (data store) | Google Sheets | Stores the Medicines tab and one tab per month |
| Google Drive API | External system | Google Drive API v3 | Shares the spreadsheet (bootstrap only) |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Owner | Web App | Uses the app | HTTPS |
| Owner | Google Spreadsheet | Reads the history | HTTPS |
| Web App | Google Spreadsheet | Reads and writes the data | REST/HTTPS, service account |
| Maintainer | Bootstrap Script | Runs once, with the environment variables | Node.js command line, `node --env-file` |
| Bootstrap Script | Google Spreadsheet | Creates the spreadsheet and writes its header | REST/HTTPS, service account |
| Bootstrap Script | Google Drive API | Shares the spreadsheet with the owner | REST/HTTPS, service account |

## Notes

- The Web App runs on Vercel (see the [deployment diagram](05-deployment.md) and [ADR-0006](../04-adr/0006-deploy-the-app-on-vercel.md)).
- The Web App keeps no data of its own. Every read and write goes to the spreadsheet ([ADR-0002](../04-adr/0002-google-sheets-as-data-store.md)).
- The component view of the Web App is on the [Level 3 page](03-component.md).

**Evidence:** `src/lib/sheets.ts`, `src/proxy.ts`, `scripts/bootstrap-sheet.mjs`, `package.json`, `README.md`
