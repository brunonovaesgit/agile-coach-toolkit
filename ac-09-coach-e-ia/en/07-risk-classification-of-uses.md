# Risk classification of uses

**Goal:** answer the question "can I use AI for this?" quickly.
**Owner:** risk, privacy and security (second line). The coach helps bring the classification into refinement.
**Review:** every quarter.

| Tier | Examples | Condition | Who approves |
|---|---|---|---|
| Open | Internal text with no sensitive data, summaries of public documentation, agenda ideas, explaining code with no secrets | Review before using; no personal or confidential data | Nobody (general guidance) |
| With care | Production code, tests, customer-facing text, analysis of aggregated internal data | Recorded human review; anonymized data; item in the definition of done | The team, within its working agreement |
| Approval required | Customer personal data, decisions about people, credit decisions, automated use with no human, regulatory content | Risk assessment before starting; mind rules on automated decisions (e.g. LGPD art. 20, GDPR art. 22) | Second line and privacy |

## In refinement triage
Add one question: **"Does this item use AI? Which tier?"**
- Open: proceed.
- With care: review item in the definition of done.
- Approval required: does not enter the sprint until the assessment is done.

## References
- NIST AI Risk Management Framework (AI RMF 1.0) and its generative AI profile (NIST AI 600-1).
- ISO/IEC 42001 (AI management systems).
- Brazil, Law No. 13,709/2018 (LGPD), art. 20; EU GDPR, art. 22.

---
Agile Coach Toolkit · Bruno Novaes · CC BY 4.0 · Article: "The Coach and AI: Redesigning Work When Producing Gets Cheap"
