# C4 deployment view

This supplementary diagram shows where the containers run in production and where the Bootstrap Script runs. The production host is Vercel, as the README says. The repository has no `vercel.json`, Dockerfile or CI workflow, so the build and runtime settings are not visible in the code (inferred).

```mermaid
flowchart TB
    subgraph vercel ["Vercel [Deployment node: serverless platform]"]
        webI["<b>Web App</b><br/>[Container: Next.js 16]<br/>Serves pages and API routes"]
    end
    subgraph google ["Google cloud services [Deployment node: Google Sheets and Drive]"]
        sheetI["<b>Google Spreadsheet</b><br/>[External System: Google Sheets]<br/>Medicines tab and one tab per month"]
    end
    subgraph laptop ["Maintainer computer [Deployment node: developer machine]"]
        bootI["<b>Bootstrap Script</b><br/>[Container: Node.js script]<br/>Runs once, then exits"]
    end
    webI -->|"Reads and writes the data using<br/>[REST/HTTPS, service account]"| sheetI
    bootI -->|"Creates and shares the spreadsheet using<br/>[REST/HTTPS, service account]"| sheetI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class webI,bootI c4container
    class sheetI c4external
    style vercel fill:none,stroke:#444444
    style google fill:none,stroke:#444444
    style laptop fill:none,stroke:#444444
```

## Notes

- Environment variables are set in the Vercel project for the Web App: `GOOGLE_SERVICE_ACCOUNT_EMAIL`, `GOOGLE_SERVICE_ACCOUNT_PRIVATE_KEY`, `GOOGLE_SHEET_ID`, `APP_PASSCODE` and `SESSION_SECRET`.
- The Bootstrap Script also needs `GOOGLE_SHEET_OWNER_EMAIL`, in a local env file only. The Vercel project does not need it.
- Local development (`npm run dev`, port 3000) uses the same variables from a local env file. It is not a production target.
- The deployment itself was not checked from the code. See [ADR-0006](../04-adr/0006-deploy-the-app-on-vercel.md) and [arc42 §7](../02-arc42/07-deployment-view.md).

**Evidence:** `README.md`, `.env.example`, `package.json`, `scripts/bootstrap-sheet.mjs`, `.claude/launch.json`
