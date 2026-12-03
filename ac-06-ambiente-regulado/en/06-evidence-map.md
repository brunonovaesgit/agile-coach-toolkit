# Evidence map

**Goal:** show, for each step of the flow, which evidence comes out of the work itself and where audit can find it.
**When:** in the "controls in the flow" workshop (step 3) and whenever a tool changes.
**Who fills it in:** team, engineering or platform, with the second line. **Who validates it is enough:** the second line, listening to audit when possible.

## Map

| Step | Control | Evidence | Tool where it lives | How to query it (without depending on one person) | Retention | Enough? (second line) |
|---|---|---|---|---|---|---|
| Refinement | Risk triage, acceptance criteria | Item fields | | | | |
| Development | Review by someone else | Recorded approval | | | | |
| Pipeline | Tests and security scan | Logs and reports | | | | |
| Deployment | Authorization and record | What, who, when | | | | |
| Production | Monitoring | Alerts and incidents linked to the change | | | | |

## Checks
- [ ] Any piece of evidence can be found by someone outside the team in a few minutes.
- [ ] There is no side spreadsheet repeating what the tool records.
- [ ] Retention meets internal policy.
- [ ] Whoever wrote the code cannot approve their own change (segregation of duties).

---
Agile Coach Toolkit · Bruno Novaes · CC BY 4.0 · Article: "Agility in Regulated Environments: Compliance and Risk Inside the Flow"
