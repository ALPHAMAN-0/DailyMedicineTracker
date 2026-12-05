# C4 Level 4: Code, the medicine entity

The app has no ORM models and no schema file. The only typed entity in the code is `Medicine`, which the Sheets Data Layer returns for each row of the Medicines tab. The daily log has no type: it is a map from medicine ID to a list of checked doses, in `src/components/ChecklistForm.tsx` and `saveTodayLog` in `src/lib/sheets.ts`.

```mermaid
classDiagram
    class Medicine {
        +string id
        +string name
        +number doseCount
        +boolean active
        +string createdAt
        +string removedAt
    }
```

The fields match the columns of the Medicines tab: `ID`, `Name`, `DoseCount`, `Active`, `CreatedAt` and `RemovedAt`. The class has no relations to other types.

**Evidence:** `src/lib/sheets.ts` (`Medicine` interface, `getMedicines`, `addMedicine`), `scripts/bootstrap-sheet.mjs` (header row)
