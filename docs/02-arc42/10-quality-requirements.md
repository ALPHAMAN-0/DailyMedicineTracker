# 10. Quality requirements

This section lists the quality characteristics the app aims for, and the scenarios that test them. The requirement IDs link to the [RTM](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart LR
    Q["Quality"] --> R["Reliability"]
    Q --> S["Security"]
    Q --> U["Usability"]
    Q --> M["Maintainability"]
    Q --> P["Performance efficiency (inferred)"]
    R --> QS01["QS-01 saves twice"]
    R --> QS04["QS-04 rejects 5 doses"]
    S --> QS02["QS-02 no cookie"]
    S --> QS03["QS-03 wrong passcode"]
    U --> QS05["QS-05 removes a medicine"]
    M --> QS06["QS-06 developer changes code"]
    P --> QS07["QS-07 Sheets calls per request"]
```

- Reliability: today's row is updated, not duplicated, and a medicine's history is kept when it is removed.
- Security: only the owner can use the app, and the cookie flags are set.
- Usability: checking off a dose is one tap, and the history is readable in Google Sheets.
- Maintainability: strict TypeScript and ESLint are configured. The code is split into pages, components, routes and one data layer.
- Performance efficiency (inferred): no target is written in the repository. Each save and each page load makes several Sheets API calls (see R-07 in [§11](11-risks-and-technical-debt.md)).

## Quality scenarios

No numeric targets (response time, availability, volume) are set in the repository. Each scenario says the expected behaviour. The "Measure" column is `Target not defined` unless the repository states a measure.

| ID | Quality | Scenario (source, stimulus, response) | Measure | Related requirement |
|----|---------|----------------------------------------|---------|---------------------|
| QS-01 | Reliability | The owner, in normal use, saves today's doses twice. The same row is updated, and a second row for the same date is not written. Concurrent saves are an exception (R-04). | Target not defined | FR-14 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-02 | Security | A request without a valid session cookie opens a page. The request is redirected to the login page. | Target not defined | FR-02 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-03 | Security | A wrong passcode is sent to the Auth Route. It returns 401 with "Incorrect passcode", and no cookie is set. | Target not defined | FR-01, NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Reliability | A medicine is added with 5 doses per day. The Medicines Route returns 400 with "Doses per day must be between 1 and 4". | Target not defined | FR-08 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-05 | Usability | The owner removes a medicine. It no longer appears in the checklist, and its earlier columns stay in the past tabs. | Target not defined | FR-09 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-06 | Maintainability | A developer changes the code. `npm run lint` lints it, and `npm run build` type-checks it (inferred from the Next.js build). | Target not defined | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-07 | Performance efficiency (inferred) | The owner saves or loads the page. The Sheets Data Layer makes several reads and writes for one request. | Target not defined | None (no requirement exists yet; see R-07) |

**Evidence:** `src/lib/sheets.ts`, `src/proxy.ts`, `src/app/api/auth/route.ts`, `src/app/api/medicines/route.ts`, `src/app/api/log/route.ts`, `src/components/ChecklistForm.tsx`, `package.json`, `tsconfig.json`, `eslint.config.mjs`
