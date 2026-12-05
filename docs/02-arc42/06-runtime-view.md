# 6. Runtime view

This section shows four scenarios: unlocking the app, saving today's doses, adding a medicine and removing one. The participant names are the C4 names.

## Scenario 1: unlock the app

The owner posts the passcode from the Login Page. The Session Proxy checks the cookie on later requests.

```mermaid
sequenceDiagram
    participant O as Owner
    participant A as Auth Route
    participant P as Session Proxy
    O->>A: POST passcode (from the Login Page)
    A->>A: Compare with APP_PASSCODE
    A-->>O: Set session cookie
    O->>P: GET home page, with the cookie
    P->>P: Check the session cookie
    P-->>O: Serve the Home Page, or redirect to /login
```

Sources: `src/app/login/page.tsx`, `src/app/api/auth/route.ts`, `src/proxy.ts`, `src/lib/auth.ts`. The comparison is constant-time for equal lengths (see [§8](08-crosscutting-concepts.md)).

## Scenario 2: save today's doses

The Checklist Component changes only the browser state until "Save today" is pressed. The Log Route then writes the day's row.

```mermaid
sequenceDiagram
    participant O as Owner
    participant L as Log Route
    participant S as Sheets Data Layer
    participant G as Google Spreadsheet
    O->>L: POST checks
    L->>S: saveTodayLog
    S->>G: Read the Medicines tab
    S->>G: List the tab titles
    alt Month tab missing
        S->>G: Add the month tab and write its header
    end
    S->>G: Read the header row
    opt New medicine or dose
        S->>G: Write the header with the new columns
    end
    S->>G: Read the Date column
    alt Today row exists
        S->>G: Update today's row
    else No row for today
        S->>G: Append today's row
    end
    L-->>O: 200 ok, "Saved for today."
```

Sources: `src/components/ChecklistForm.tsx`, `src/app/api/log/route.ts`, `src/lib/sheets.ts`. When the Home Page loads, it reads the saved state for today from the spreadsheet.

## Scenario 3: add a medicine

The Medicine Form Component posts the name and the doses per day. The Medicines Route checks them, and the Sheets Data Layer appends a row to the Medicines tab.

```mermaid
sequenceDiagram
    participant O as Owner
    participant R as Medicines Route
    participant S as Sheets Data Layer
    participant G as Google Spreadsheet
    O->>R: POST name and doseCount
    R->>R: Trim the name, check doseCount is 1 to 4
    alt Invalid input
        R-->>O: 400, with an error text
    else Valid input
        R->>S: addMedicine
        S->>G: Append a row to the Medicines tab
        R-->>O: 201 ok
        O->>R: GET medicines
        R->>S: getMedicines
        S->>G: Read the Medicines tab
        R-->>O: Active medicines
    end
```

Sources: `src/components/MedicineForm.tsx`, `src/app/api/medicines/route.ts`, `src/lib/sheets.ts`. The new medicine gets an 8-character ID, `Active` set to TRUE and today's date as `CreatedAt`.

## Scenario 4: remove a medicine

The Medicine List Component calls the delete route with the medicine's ID. The Sheets Data Layer sets the row's `Active` flag to FALSE and writes today's date in `RemovedAt`.

```mermaid
sequenceDiagram
    participant O as Owner
    participant D as Medicine Delete Route
    participant S as Sheets Data Layer
    participant G as Google Spreadsheet
    O->>D: DELETE medicine by ID
    D->>S: removeMedicine
    S->>G: Read the Medicines tab
    S->>G: Set Active to FALSE and RemovedAt to today
    D-->>O: 200 ok
    O->>O: Remove the item from the list
```

Sources: `src/components/MedicineList.tsx`, `src/app/api/medicines/[id]/route.ts`, `src/lib/sheets.ts`. If the ID is not found, the route still returns 200, and the browser removes the item whatever the status is (observed; see R-09 in [§11](11-risks-and-technical-debt.md)).

**Evidence:** `src/app/login/page.tsx`, `src/app/api/auth/route.ts`, `src/proxy.ts`, `src/components/ChecklistForm.tsx`, `src/components/MedicineForm.tsx`, `src/components/MedicineList.tsx`, `src/app/api/log/route.ts`, `src/app/api/medicines/route.ts`, `src/app/api/medicines/[id]/route.ts`, `src/lib/sheets.ts`
