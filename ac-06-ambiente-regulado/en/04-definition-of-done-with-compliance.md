# Definition of Done with compliance

**Goal:** bring into the team's Done the controls that apply to every item, and write the rest as verifiable acceptance criteria.
**When:** at the Definition of Done review (every quarter or when a control changes).
**Who:** team, PO, second-line focal point and coach.
**Suggested duration:** 60 minutes.

## Template (example to adapt)

| Done item | Origin | How it is checked | Evidence produced |
|---|---|---|---|
| Acceptance criteria met and tested | Team | Item tests | Test results |
| Code reviewed by someone else, recorded in the tool | Second line (segregation of duties) | Repository approval | Review record |
| Automated tests passing in the pipeline | Team | Pipeline | Pipeline log |
| Security scan with no open critical or high vulnerability | Second line (security) | Pipeline scan | Scan report |
| No personal data in logs or test environments | Second line (privacy) | Review and scan | Check record |
| Risk triage recorded on the item | Second line | Item field | Item history |
| Deployment recorded with owner and time | Second line (change management) | Deployment tool | Automatic record |

## Verifiable acceptance criteria
Replace generic phrases with conditions someone can check.

| Generic (avoid) | Verifiable (use) |
|---|---|
| "Comply with data protection law" | "Consent is recorded with date, time and the version of the accepted terms" |
| "Be secure" | "The route requires authentication and returns 403 for profiles without permission" |
| "Be traceable" | "Every limit change records user, previous value, new value and time" |

## Regulatory calendar
- [ ] Regulations with an effective date are in the backlog and portfolio, with owner and deadline.
- [ ] The date enters planning early enough not to become an emergency.

---
Agile Coach Toolkit · Bruno Novaes · CC BY 4.0 · Article: "Agility in Regulated Environments: Compliance and Risk Inside the Flow"
