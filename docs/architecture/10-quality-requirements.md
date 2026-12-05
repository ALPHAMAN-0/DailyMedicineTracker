# 10. Quality requirements

## Quality tree

- Reliability
  - Today's doses are saved and shown again on reload
  - A medicine's history is kept when it is removed
- Security
  - Only the owner can use the app
  - Secrets are kept out of the repo
  - Session cookie flags are set
- Usability
  - Checking off doses takes one tap per dose
  - History is readable in Google Sheets without the app
- Maintainability
  - Strict TypeScript and ESLint are configured
  - Code is split into pages, components, routes and one data layer
- Performance (inferred)
  - No target is written in the repo. Each save makes several Sheets API calls (see [§11](11-risks-and-technical-debt.md)).

## Quality scenarios

No numeric targets (response time, availability, volume) are set in the repo. The scenarios below describe the expected behaviour. Each one is traced to code in the [traceability matrix](../requirements/traceability-matrix.md).

| ID | Quality | Stimulus | Environment | Expected response | Measure |
|----|---------|----------|-------------|-------------------|---------|
| QS-01 | Reliability | The owner saves today's doses twice | Normal use | The same row is updated. A second row for the same date is not written. | None set. Not tested. |
| QS-02 | Security | A request without a valid session cookie opens a page | Any | The request is redirected to the login page. | None set. Not tested. |
| QS-03 | Security | A wrong passcode is sent to the auth route | Any | 401 with "Incorrect passcode". No cookie is set. | None set. Not tested. |
| QS-04 | Security | A medicine is added with 5 doses per day | Any | 400 with "Doses per day must be between 1 and 4". | None set. Not tested. |
| QS-05 | Usability | A medicine is removed | Any | It no longer appears in the checklist. Its earlier columns stay in past tabs. | None set. Not tested. |
| QS-06 | Maintainability | A developer changes the code | Local | Type checks and lint run with the npm scripts. | None set. No tests. |
