# Flow indicator catalog

**Purpose:** shared definitions for the flow indicators that connect the transformation to business outcomes.
**Use:** pick indicators during the outcome tree workshop. You don't need all of them.

| Indicator | Business question | Suggested definition | How to calculate | Frequency | Watch out |
|---|---|---|---|---|---|
| End-to-end time | How long does an idea take to reach the customer? | From request logged to use by the customer | 50th and 85th percentiles of items completed in the period | Weekly, read as a monthly trend | Measuring only development hides the waiting before and after |
| Throughput by type | How much do we deliver, and of what? | Items completed in the period, by type (feature, defect, risk, debt) | Count by type | Weekly | Don't compare teams; item size varies |
| Work distribution | Where does our capacity go? | Share of completed items by type | Items of the type / total items | Monthly | Zero debt work isn't health; it may be ignored debt |
| Flow efficiency | How much of the time is work sitting still? | Time in active stages / total time | Requires marking wait stages on the board | Monthly | Without recorded waits, the number misleads |
| Predictability | Can we trust what we promise? | Objectives delivered / objectives planned in the cycle, or range between the 50th and 85th time percentiles | Per planning cycle | Per cycle | Don't use story points |
| Delivery stability (DORA) | Do we deliver fast without breaking things? | Throughput: change lead time, deployment frequency, failed deployment recovery time. Instability: change failure rate, rework rate | Per the DORA guide (dora.dev) | Monthly | Software flows only |

## Guidelines
- **Percentiles, not averages.** "85% of requests are done within X days" is the sentence for leadership.
- **Automated collection.** Pull from the work tools. Hand-filled spreadsheets don't last.
- **Same definition across value streams.** Otherwise the portfolio view becomes impossible.
- **Story points and velocity stay out.** They serve team planning, not the conversation with the business.

## Card for each chosen indicator

| Field | Fill in |
|---|---|
| Name | |
| Question it answers | |
| Definition (start, end, what counts) | |
| Source and extraction | |
| Reading frequency | |
| Owner | |
| Pair (see file 06) | |
| Decision it supports | |

---
Agile Coach Toolkit · Bruno Novaes · CC BY 4.0 · Article: "Measuring the Transformation by Business Outcomes"
