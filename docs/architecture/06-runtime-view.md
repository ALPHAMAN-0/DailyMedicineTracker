# 6. Runtime view

Four scenarios cover the main behaviour.

## Scenario 1: unlock the app

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Auth route
    participant P as Proxy
    B->>A: POST passcode
    A->>A: Compare with APP_PASSCODE in constant time
    A-->>B: Set session cookie
    B->>P: GET home page
    P->>P: Check session cookie
    P-->>B: Serve page or redirect to login
```

Sources: `src/app/login/page.tsx`, `src/app/api/auth/route.ts`, `src/proxy.ts`, `src/lib/auth.ts`.

## Scenario 2: save today's doses

```mermaid
sequenceDiagram
    participant B as Browser
    participant L as Log route
    participant S as Sheets layer
    participant G as Google Sheets API
    B->>L: POST checks
    L->>S: saveTodayLog
    S->>G: Read Medicines tab
    S->>G: List tab titles
    alt Month tab missing
        S->>G: Add month tab and write header
    end
    S->>G: Read header row
    opt New medicine or dose
        S->>G: Write header with new columns
    end
    S->>G: Read Date column
    alt Today row exists
        S->>G: Update today row
    else No row for today
        S->>G: Append today row
    end
    L-->>B: 200 ok
    B->>B: Show "Saved for today."
```

Sources: `src/components/ChecklistForm.tsx`, `src/app/api/log/route.ts`, `src/lib/sheets.ts`.

Note: the check boxes change only the browser state until "Save today" is pressed. The home page reads the saved state for today when it loads.

## Scenario 3: add a medicine

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Medicines route
    participant S as Sheets layer
    participant G as Google Sheets API
    B->>R: POST name and doseCount
    R->>R: Trim name and check doseCount is 1 to 4
    alt Invalid input
        R-->>B: 400 with error text
    else Valid input
        R->>S: addMedicine
        S->>G: Append row to Medicines tab
        R-->>B: 201 ok
        B->>R: GET medicines
        R->>S: getMedicines
        S->>G: Read Medicines tab
        R-->>B: Active medicines
    end
```

Sources: `src/components/MedicineForm.tsx`, `src/app/api/medicines/route.ts`, `src/lib/sheets.ts`. The new medicine gets an 8-character ID, `Active` set to TRUE and today's date as `CreatedAt`.

## Scenario 4: remove a medicine

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Delete route
    participant S as Sheets layer
    participant G as Google Sheets API
    B->>R: DELETE medicine by ID
    R->>S: removeMedicine
    S->>G: Read Medicines tab
    S->>G: Set Active to FALSE and RemovedAt to today
    R-->>B: 200 ok
    B->>B: Remove the item from the list
```

Sources: `src/components/MedicineList.tsx`, `src/app/api/medicines/[id]/route.ts`, `src/lib/sheets.ts`. If the ID is not found, the route still returns 200 (observed in `removeMedicine`). The browser removes the item from the list whatever the response status is (observed in `MedicineList.tsx`).
