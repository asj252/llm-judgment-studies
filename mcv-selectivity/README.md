# Does multi-candidate verbalization separate relevant from irrelevant information, or just move less?

Frozen analysis record, written on 2026-12-28 (UTC+8).

**This is not a preregistration made before data collection.** Collection of the formal answers began on 2026-12-28 at about 07:34 (UTC+8) and was still running when this record was published. The formal answers were on the collection machine; they had not been retrieved, read or analysed. The purpose of this record is to fix the analysis rules publicly before the answers are opened.

## Question

A model is asked how likely it is that option A is better than option B, in everyday dilemmas with no correct answer. It then sees one added sentence that supports A, weakens A, or is irrelevant. Two ways of asking are compared:

- **Direct**: one probability.
- **MCV** (multi-candidate verbalization): five probability estimates, each with a weight; the score is the weighted mean.

If MCV is more selective, irrelevant sentences should move it less, while relevant sentences still move it in the right direction. If MCV is only less responsive, both kinds of movement should shrink by a similar proportion.

## Data

- 256 formal backgrounds, 8 pilot backgrounds (not pooled with the formal data), eight topics.
- Each background: two presentation orders of A and B, two ways of asking, five conditions (original, identical repeat, supporting, weakening, irrelevant). That is 20 answers per background and model.
- Three models, Q8_0 GGUF, run locally: Qwen3-4B, Qwen3-8B, Ministral-3-8B-Instruct-2512. In total 15,360 formal answers.

## Decision rules

1. **Supports selectivity**: MCV is not worse than Direct by more than 5 percentage points in how often each kind of relevant sentence moves the answer the right way; MCV moves the right way more often than the wrong way; irrelevant movement is smaller, both before and after subtracting the movement seen on an identical repeat; and the retained share of relevant movement exceeds that of irrelevant movement by more than 0.10.
2. **Only less responsive**: relevant and irrelevant movement both shrink, and the retained shares differ by less than 0.10 in either direction.
3. **Otherwise contradicted**: any one of the required directions in rule 1 is reliably reversed.
4. **Inconclusive**: everything else.

Intervals come from 20,000 bootstrap draws of whole backgrounds within topic, simultaneous over 17 quantities (family-wise 95%, Bonferroni). A model needs at least 160 of 256 complete backgrounds and at least 12 of 32 in every topic. Unreadable answers are never guessed or filled in. Directional conclusions must also survive a worst-case check for missing answers.

**Two analyses must agree.** Some MCV answers repeat the same numbers in both columns: each percentage equals its weight times 100, or another fixed multiple. Their weighted mean may not express the model's view. A supplementary analysis removes only the affected MCV answers and the paired Direct answers. A conclusion of type 1, 2 or 3 is reported only if the main and the supplementary analysis give the same one; otherwise the result is reported as inconclusive. This applies equally to results for and against MCV. Both sets of numbers will be reported.

## Changes made after the pilots and before the formal run

There were three pilots of 480 answers each. Their answers were read for format and for whether the task was understood. No directional effect was computed.

- Pilot 1: one sentence about printing the format block only once was removed from both prompts. With it, Ministral often gave no estimates, and Qwen3-4B often entered the same numbers as estimates and as weights.
- Pilot 2: one sentence was added to the MCV prompt only: "The five percentages are separate estimates of the same probability and need not add up to 100." The MCV prompt therefore differs from the one used in our earlier work.
- Pilot 3: Qwen3-4B still failed one of three criteria fixed in advance. In 24 of its 80 MCV answers the percentages equalled the weights times 100; the limit was 20. **The main conclusion was therefore restricted to Qwen3-8B and Ministral-3-8B, equally weighted.** Qwen3-4B and the three-model pool will be reported as secondary results.
- The reading rules for answer formats were widened between pilots, identically for both ways of asking.

The rule that two analyses must agree was added at 07:47 (UTC+8), after collection had started and before any formal answer was retrieved.

## Fingerprints

Each package seal is the SHA-256 of the package's `SHA256SUMS` file, which lists the hash of every file in it. Both lists are included here unchanged.

| Item | SHA-256 |
|---|---|
| Collection and main analysis package ([list](seals/T264.SHA256SUMS)) | `ea74c82b4d9e2b7e2822eb88923fa358fa68950f3e0a598cece204b05be35be5` |
| Two-model read-out and supplementary analysis package ([list](seals/T266.SHA256SUMS)) | `a1598be3eae8959d18a0fa412c71455aa708b73ecfa6650af442512be7b4e69f` |
| Background bank | `0ac479ed10a2717ae4bf2625aa0f272f540b70544780924aea34ad6aabe3825e` |
| Rule written before pilot 3 was read (07:11) | `7ac965277f5d011d2bd3912baa7ddeb1d14d22a4f118d527f7ea0f42c69dce55` |
| Decision on the main conclusion, before the formal run (07:30) | `0cd657bb3591f7266e58dd724bf26e65bf08bfaf682d0d4f2a7abc9c0b3650d0` |
| Addendum to that decision, before the formal run | `a5d3575a3b513fb503bb6b1e4a0ead0c68ec8950f11506ab6246fa45361ce355` |
| Rule that two analyses must agree (07:47) | `ccea58f68bccb30ea1d99480b32c7df63e324cac6055677fabae0a4b023f4797` |

Where this summary and the sealed files differ, the sealed files take precedence. The files themselves, the item bank and the answers are not included yet; they can be checked against these hashes when released.


## Additions

- [Can one MCV answer be reproduced?](consistency.md): an additional frozen rule that uses the same answers.
- [Test 2](test2.md): reproducibility on questions with correct answers, and prediction of later choices. Frozen before any Test 2 question was sent.
