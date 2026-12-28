# Can one MCV answer be reproduced? (questions with no correct answer)

Frozen on 2026-12-28 (UTC+8), as an addition to the [main record](README.md). It uses the same formal answers and adds no requests. Collection was still running and no formal answer had been retrieved when this file was published.

## What is compared

Each background was asked in its original form, repeated identically, and shown with one irrelevant sentence added, each in both presentation orders of A and B. A reversed-order answer is converted as 100 minus the answer. This gives eight comparisons:

- identical repeat, within each order (2);
- original order against reversed order, for the first and the repeated question (2);
- original and repeated question against the version with an irrelevant sentence, within each order (4).

## Decision rule for MCV

Two quantities are computed for every comparison, for Qwen3-8B and Ministral-3-8B and then averaged with equal weight:

- **R**, Lin's concordance across backgrounds, with the denominator floored at 50 so that answers bunched near 50 cannot pass by being nearly constant;
- **D**, the mean absolute difference in percentage points.

1. **Supported**: in all eight comparisons the lower bound of R is at least .70 and the upper bound of D is at most 10.
2. **Contradicted**: in any comparison the upper bound of R is below .70 or the lower bound of D is above 10.
3. **Inconclusive**: everything else.

Intervals use 20,000 bootstrap draws of whole backgrounds within topic, simultaneous (family-wise 95%, Bonferroni) over 32 quantities: two tables, eight comparisons, R and D. A comparison needs at least 160 backgrounds per model and 12 per topic. The main table and the table without duplicated-column answers must agree, as in the main record. The pooled result and each of the two models must also agree; a contradiction must hold for the same comparison and the same quantity in all of them. Qwen3-4B is reported separately.

## What this cannot show

- It does not test whether MCV is more consistent than a single probability. Averaging five numbers can by itself reduce variation, and the comparison with five averaged direct answers was not collected here. Direct results are listed for description only.
- A smaller difference between two answers is not evidence of better measurement if the answers are merely compressed. R, D and the spread across backgrounds are reported together.
- Being reproducible is not being correct. These questions have no correct answer.

## Fingerprint

SHA-256 of the package's `SHA256SUMS` ([list](seals/T273.SHA256SUMS)): `28d3f219755ef64282b5748a271c7dd4a39b6b51a28ff3efe099501e023bea34`

Where this summary and the sealed files differ, the sealed files take precedence.
