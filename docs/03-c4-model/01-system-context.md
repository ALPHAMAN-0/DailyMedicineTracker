# C4 Level 1: System context, Daily Medicine Tracker

This diagram shows the Daily Medicine Tracker as one box, the people who use it and the external systems it depends on. It is for everyone, including readers who have never seen the code.

```mermaid
flowchart TB
    owner(["<b>Owner</b><br/>[Person]<br/>Checks off daily doses and reads the history"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Sets up the environment, runs the bootstrap script and deploys"])
    tracker["<b>Daily Medicine Tracker</b><br/>[Software System]<br/>Records daily medicine doses and keeps the medicine list"]
    sheet["<b>Google Spreadsheet</b><br/>[External System: Google Sheets]<br/>Holds the medicine list and one tab per month of daily doses"]
    drive["<b>Google Drive API</b><br/>[External System]<br/>Shares the spreadsheet with the owner"]
    vercel["<b>Vercel</b><br/>[External System: hosting platform]<br/>Runs the web app and holds its environment variables"]

    owner -->|"Checks doses and saves today using<br/>[HTTPS]"| tracker
    owner -->|"Reads the history in<br/>[HTTPS, Google Sheets]"| sheet
    tracker -->|"Reads and writes the spreadsheet using<br/>[REST/HTTPS, service account]"| sheet
    maintainer -->|"Runs the bootstrap script, which creates the spreadsheet using<br/>[REST/HTTPS]"| sheet
    maintainer -->|"Shares the spreadsheet using<br/>[REST/HTTPS]"| drive
    vercel -->|"Hosts and runs the app using<br/>[Vercel platform]"| tracker

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class owner,maintainer c4person
    class tracker c4system
    class sheet,drive,vercel c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Owner | Person | Browser, Google Sheets | Checks off doses, saves them and reads the history |
| Maintainer | Person | Terminal, Vercel project settings (inferred) | Sets the environment variables, runs the bootstrap script once and deploys |
| Daily Medicine Tracker | Software system | Next.js 16, React 19, TypeScript | Unlocks with a passcode, shows today's checklist and keeps the medicine list |
| Google Spreadsheet | External system | Google Sheets | Stores the data: a Medicines tab and one tab per month |
| Google Drive API | External system | Google Drive API v3 | Shares the spreadsheet with the owner (`drive.file` scope, bootstrap only) |
| Vercel | External system | Vercel hosting | Runs the app; environment variables are set in the Vercel project |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Owner | Daily Medicine Tracker | Checks doses and saves today | HTTPS |
| Owner | Google Spreadsheet | Reads the history | HTTPS, Google Sheets |
| Daily Medicine Tracker | Google Spreadsheet | Reads and writes the data | REST/HTTPS, service account (`GOOGLE_SERVICE_ACCOUNT_EMAIL`, `GOOGLE_SERVICE_ACCOUNT_PRIVATE_KEY`) |
| Maintainer | Google Spreadsheet | Creates the spreadsheet once | REST/HTTPS |
| Maintainer | Google Drive API | Shares the spreadsheet with the owner | REST/HTTPS |
| Vercel | Daily Medicine Tracker | Hosts and runs the app | Vercel platform |

**Evidence:** `README.md`, `.env.example`, `src/lib/sheets.ts`, `scripts/bootstrap-sheet.mjs`, `src/proxy.ts`
