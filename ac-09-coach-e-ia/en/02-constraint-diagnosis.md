# Constraint diagnosis

**Goal:** find where the flow's constraint moved after AI adoption and choose the moves to address it.
**Basis:** Theory of Constraints (Goldratt, The Goal) and 2025 and 2026 data on AI's effect on delivery flow.
**Who:** the people from the team or teams in the flow, the tech lead, the product owner and the coach.
**Duration:** 90 minutes.

## Preparation: data before and after adoption (8 to 12 weeks on each side)

| Indicator | Before | After | Source |
|---|---|---|---|
| Time per stage (p85): specify, produce, verify, integrate | | | |
| Average change size | | | |
| Items in progress per person | | | |
| Time in review (p85) and time to first review | | | |
| Changes merged without review | | | |
| Rework and incidents per change | | | |
| Items returned as "not what we meant" | | | |

## Script

| Block | Time | What happens |
|---|---|---|
| 1. The flow line | 15 min | Draw the stages; mark where work waits today and where it waited before |
| 2. The signals | 25 min | Go through the signals table with the data on the table |
| 3. Where the constraint is now | 15 min | Silent vote, then discuss the disagreements |
| 4. Moves | 25 min | Pick up to two moves and turn each into an experiment (material 06) |
| 5. Close | 10 min | Owner, decision date and the signal that will show whether it worked |

## Signals table

| Signal | Where to look | What it usually means | Move |
|---|---|---|---|
| Time in review rising | Code platform, board | Verification became the constraint | Limit on items in review |
| Bigger changes | Average change size | Batches are growing | Maximum size, for people and agents |
| More items open per person | Board, stalled items | Starting got cheap, finishing did not | Pull reviews before new items |
| Changes with no review or a rubber-stamp review | Code platform | The queue is charging quality | Automated verification first |
| Rework and incidents per change rising | Tests, incidents | The cost arrives later | Paired indicators on the dashboard |
| Items coming back as "not what we meant" | Refinement, retrospective | Specification became the lever | Testable criteria in the definition of ready |
| Seniors only reviewing, newcomers with no learning tasks | Allocation, conversations | People development is at risk | Protected learning and pair review |

## The seven moves
1. Limit work in progress in verification, not just in development.
2. Slice before generating: maximum size per change, for people and agents.
3. Treat review as team work, inside planning and capacity.
4. Automated verification first; human review focused on risk, impact and intent.
5. Specification as input: testable criteria written first, including for agents.
6. Protected development: learning tasks, pair review, rotation of reviewers.
7. Measure flow end to end: time in review, size, items waiting and incidents next to throughput.

## Cautions
- Market numbers (Faros 2025 and 2026) come from telemetry comparing periods; use them as signals of what to look for, not as targets.
- Not every new constraint is caused by AI. Approvals, decisions and dependencies between areas also show up here.
- Repeat the diagnosis every quarter: the constraint keeps moving.

---
Agile Coach Toolkit · Bruno Novaes · CC BY 4.0 · Article: "The Coach and AI: Redesigning Work When Producing Gets Cheap"
