# Wave comparison

**Purpose:** estimate how much of a change in an indicator comes from the transformation, by comparing the value stream that entered the wave with another that hasn't yet, over the same period.
**Technique:** difference in differences. The spreadsheet `07-wave-comparison.xlsx` does the calculation.
**Who:** the coach with someone from BI or analytics.

## Choosing the groups

| Field | Fill in |
|---|---|
| Indicator compared | |
| Group A (in the wave) | |
| Group B (not yet in) | |
| Start date of group A's wave | |
| Transition weeks (left out of the calculation) | |
| "After" period (already stable) | |

**Criteria for group B:** similar work, same measurement ruler, not expected to join the transformation during the compared period.

## Calculation

| | Group A | Group B |
|---|---|---|
| Average before | | |
| Average after | | |
| Change (after minus before) | | |
| **Difference in differences** (change A minus change B) | | |

## Checks before concluding
- [ ] **Trend before:** were both groups moving alike in the weeks before the wave? (The spreadsheet calculates the slope difference; close to zero is a good sign.)
- [ ] **Selection:** was group A chosen because it was better prepared? If so, note that the effect may be overestimated.
- [ ] **Spillover:** did group B adopt wave practices early?
- [ ] **Events in the period:** did anything affect only one group (new product, regulation, system change)?
- [ ] **Replication:** when group B joins the wave, does the effect repeat?

## How to communicate it
"Over the same period, indicator X changed ___ in group A and ___ in group B. The estimated contribution of the change is about ___. Confidence: high / medium / low, because ___."

## About the spreadsheet
- Fill in the yellow cells: week, group A value, group B value and period ("Before", "Transition" or "After").
- "Transition" weeks are left out, so the adjustment period doesn't mix with the stabilized result.
- The spreadsheet example is illustrative (Fictional Bank). Because it uses period averages, the result differs slightly from the end-point reading of the chart in the article.

---
Agile Coach Toolkit · Bruno Novaes · CC BY 4.0 · Article: "Measuring the Transformation by Business Outcomes"
