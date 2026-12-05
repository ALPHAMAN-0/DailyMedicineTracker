# C4 Level 3: Components, Daily Medicine Tracker

This page opens the Web App container. It shows the main parts inside it: pages, client components, route handlers, the session proxy and two helper modules. It is for developers.

The Bootstrap Script is not split further: it is one script file, `scripts/bootstrap-sheet.mjs`, and [arc42 §5](../02-arc42/05-building-block-view.md) describes it.

## Web App

```mermaid
flowchart TB
    owner(["<b>Owner</b><br/>[Person]"])
    sheet["<b>Google Spreadsheet</b><br/>[External System: Google Sheets]"]
    subgraph webBoundary ["Web App [Container: Next.js 16]"]
        proxy["<b>Session Proxy</b><br/>[Component: Next.js proxy]<br/>Lets a request through only with a valid session cookie"]
        loginPage["<b>Login Page</b><br/>[Component: React client component]<br/>Asks for the passcode"]
        authRoute["<b>Auth Route</b><br/>[Component: Route handler]<br/>Checks the passcode and sets the session cookie"]
        homePage["<b>Home Page</b><br/>[Component: Next.js server component]<br/>Shows today's date and checklist"]
        checklist["<b>Checklist Component</b><br/>[Component: React client component]<br/>Dose checkboxes and Save today"]
        medsPage["<b>Medicines Page</b><br/>[Component: Next.js server component]<br/>Lists the active medicines"]
        medList["<b>Medicine List Component</b><br/>[Component: React client component]<br/>Lists medicines and removes them"]
        medForm["<b>Medicine Form Component</b><br/>[Component: React client component]<br/>Name and doses-per-day form"]
        logRoute["<b>Log Route</b><br/>[Component: Route handler]<br/>Saves today's checks"]
        medsRoute["<b>Medicines Route</b><br/>[Component: Route handler]<br/>Lists and adds medicines"]
        medDelete["<b>Medicine Delete Route</b><br/>[Component: Route handler]<br/>Removes one medicine by ID"]
        authLib["<b>Auth Helpers</b><br/>[Component: TypeScript, Web Crypto]<br/>Session token, HMAC and comparison"]
        sheetsLayer["<b>Sheets Data Layer</b><br/>[Component: TypeScript, googleapis]<br/>All reads and writes to the spreadsheet"]
        dateLib["<b>Date Helpers</b><br/>[Component: TypeScript, Intl]<br/>Today's date and month tab name in Asia/Dhaka"]
    end

    owner -->|"Opens the app in a browser<br/>[HTTPS]"| proxy
    proxy -->|"Checks the session cookie using<br/>[HMAC-SHA256]"| authLib
    proxy -->|"Passes allowed requests on to"| homePage
    loginPage -->|"Posts the passcode to<br/>[JSON/HTTPS]"| authRoute
    authRoute -->|"Creates the session token with"| authLib
    homePage -->|"Shows"| checklist
    homePage -->|"Reads today's checklist through"| sheetsLayer
    checklist -->|"Saves today's checks to<br/>[JSON/HTTPS]"| logRoute
    medsPage -->|"Shows"| medList
    medsPage -->|"Reads the active medicines through"| sheetsLayer
    medList -->|"Adds medicines through"| medForm
    medList -->|"Reloads the list from<br/>[JSON/HTTPS GET]"| medsRoute
    medList -->|"Removes a medicine using<br/>[HTTP DELETE]"| medDelete
    medForm -->|"Adds a medicine to<br/>[JSON/HTTPS POST]"| medsRoute
    logRoute -->|"Saves today's checks through"| sheetsLayer
    medsRoute -->|"Lists and adds medicines through"| sheetsLayer
    medDelete -->|"Removes a medicine through"| sheetsLayer
    sheetsLayer -->|"Gets today's date and tab name from"| dateLib
    sheetsLayer -->|"Reads and writes using<br/>[REST/HTTPS]"| sheet

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class owner c4person
    class proxy,loginPage,authRoute,homePage,checklist,medsPage,medList,medForm,logRoute,medsRoute,medDelete,authLib,sheetsLayer,dateLib c4component
    class sheet c4external
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Session Proxy | Component | Next.js proxy | Checks the session cookie on each request, redirects to the login page without it | `src/proxy.ts` |
| Login Page | Component | React client component | Passcode form, then opens the home page | `src/app/login/page.tsx` |
| Auth Route | Component | Route handler (`POST`) | Compares the passcode with `APP_PASSCODE` and sets the session cookie | `src/app/api/auth/route.ts` |
| Home Page | Component | Next.js server component | Today's date and the checklist, read on each request | `src/app/page.tsx` |
| Checklist Component | Component | React client component | Dose checkboxes and "Save today" | `src/components/ChecklistForm.tsx` |
| Medicines Page | Component | Next.js server component | Lists the active medicines and hosts the add form | `src/app/medicines/page.tsx` |
| Medicine List Component | Component | React client component | Lists medicines and removes them | `src/components/MedicineList.tsx` |
| Medicine Form Component | Component | React client component | Name and doses-per-day form | `src/components/MedicineForm.tsx` |
| Log Route | Component | Route handler (`POST`) | Saves today's checks | `src/app/api/log/route.ts` |
| Medicines Route | Component | Route handler (`GET`, `POST`) | Lists and adds medicines | `src/app/api/medicines/route.ts` |
| Medicine Delete Route | Component | Route handler (`DELETE`) | Removes one medicine by ID | `src/app/api/medicines/[id]/route.ts` |
| Auth Helpers | Component | TypeScript, Web Crypto | Session token, HMAC-SHA256 and comparison | `src/lib/auth.ts` |
| Sheets Data Layer | Component | TypeScript, `googleapis` | All reads and writes to the Google Spreadsheet | `src/lib/sheets.ts` |
| Date Helpers | Component | TypeScript, `Intl.DateTimeFormat` | Today's date, display date and month tab name in Asia/Dhaka | `src/lib/date.ts` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Session Proxy | Auth Helpers | Checks the session cookie | HMAC-SHA256 |
| Login Page | Auth Route | Posts the passcode | JSON over HTTPS |
| Auth Route | Auth Helpers | Creates the session token | Function call |
| Home Page | Sheets Data Layer | Reads today's checklist | Function call |
| Checklist Component | Log Route | Saves today's checks | JSON over HTTPS |
| Medicines Page | Sheets Data Layer | Reads the active medicines | Function call |
| Medicine Form Component | Medicines Route | Adds a medicine | JSON over HTTPS (`POST`) |
| Medicine List Component | Medicines Route | Reloads the list | JSON over HTTPS (`GET`) |
| Medicine List Component | Medicine Delete Route | Removes a medicine | HTTP `DELETE` |
| Log Route, Medicines Route, Medicine Delete Route | Sheets Data Layer | Read and write the data | Function call |
| Sheets Data Layer | Date Helpers | Gets today's date and the month tab name | Function call |
| Sheets Data Layer | Google Spreadsheet | Reads and writes the data | REST/HTTPS, service account |

**Evidence:** `src/proxy.ts`, `src/app/`, `src/components/`, `src/lib/`
