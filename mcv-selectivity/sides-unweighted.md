# Follow-up on unweighted lists: reasons for the weaker side

Added 2026-12-30, 14:12 UTC+8, before any question in this follow-up was sent.

**What was already known.** This follow-up was planned after seeing earlier results, so it is not a preregistration of the original question. In six everyday advice scenarios, one side was given a weaker reason. We had asked 12 smaller models for a single probability or for five weighted estimates (weighted MCV). In 7 of the 12, weighted MCV gave a new reason for the weaker side at least 20 percentage points more often than single answers. We had not tested unweighted lists on these scenarios. What is fixed here, before any new answer exists, is how the new answers will be collected, labelled and reported.

**Question.** When a model lists five estimates without weights (unweighted MCV), does it also give new reasons for the weaker side more often than when it gives one number?

**Data.** The same six scenarios, two versions (the weaker side is A in one and B in the other), two answers per cell: 24 answers per model and format.

- Eleven models get only the unweighted prompt (264 requests). Their single and weighted answers come from the earlier runs on the same machine.
- Qwen3-8B gets all three prompts (72 requests), because its earlier answers came from a cloud service.
- 336 requests in total, all on one local machine with Q8_0 files, except Gemma 4 12B (Q6_K). No request is sent twice and no old answer is replaced.

The unweighted prompt differs from the weighted one only in the parts about weights: it drops the weight column, says "Do NOT include any weights or confidence scores," and asks for no weights or extra numbers on each line.

**Labelling.** Old and new answers are mixed (up to 864) and labelled again from scratch, because labels of the same answers had shifted slightly between batches. Two AI models, Claude Opus 5.6 and gpt-6.3-astra, label independently. Model name, version, format and the lines with estimates and weights are removed first. The format can often still be guessed: in a check on 20 old answers, an AI reviewer who knew the two formats told single from weighted answers in all 20. Some Granite answers contain a stray `</think>` tag. We remove the tag and keep the text on both sides, as in the earlier labelling. We also report the pooled result without Granite. No human labels the answers.

**Measure.** An answer counts only if both annotators find a new, specific reason or circumstance for the weaker side that is not in the question. Saying only that it depends on what one values does not count. Answers without an explanation, and answers on which the annotators disagree, stay in the denominator and do not count. Answers with no text and answers with text but no new reason are reported separately. Rates use the answers we received. Requests that failed are not treated as "no new reason"; we also report bounds over all 24 planned answers.

**Reporting.** For each model and for all 12 together we report the counts for the three formats and the three differences: unweighted minus single, weighted minus single, weighted minus unweighted. For the pooled figures only, intervals come from 20,000 bootstrap draws of whole scenarios (seed 2026123003). With only six scenarios they are descriptive. The 20-point line is the one used before; it is descriptive, not a significance test.

**What we will write.** We apply these rules to each model and, separately, to all 12 together. The pooled reading uses the difference in pooled percentages, not a count of models.

1. If both kinds of list are at least 20 points above single answers: both brought out new reasons for the weaker side more often on these scenarios.
2. If only weighted lists reach the line: only weighted lists reached it. We will not write that the weights caused the increase or that unweighted lists do nothing.
3. If the two kinds of list differ by less than 20 points: we could not tell which one does this more. We will not call them equal. This can hold together with 1 or 2.
4. If only unweighted lists reach the line, neither does, or a difference goes the other way, we will say so by the same line.

The new count may differ from the earlier 7 of 12, because every answer is labelled again and Qwen3-8B is run again locally. We will report both, and the paper will use the new mixed labels. Results will be reported whichever way they come out.

**Limits known in advance.** For eleven models the unweighted answers are collected later than the other two formats, and some chat templates insert the current date. The two list prompts also differ in length and layout. The comparison cannot isolate the effect of weights.

Seal of the prompts, program, labelling package and analysis: `846a353da285a160fef9a00f8db5530fc177c09f29c1ca0209007baf73a4382d` ([list](seals/T385.SHA256SUMS)).

**Launch check changed after 144 of 336 answers.** Added 2026-12-30, 14:44 UTC+8. The first six models were complete (144 answers, none truncated, none failed) when the run stopped by its own rule. The program required 14,300 MiB of free video memory for each of the next five models, a figure carried over from an earlier batch and unrelated to their size; 13,946 MiB was free. We lowered this requirement to 8,704 MiB for Llama 3.2 3B, Qwen3-4B and Phi-4-mini, and to 12,288 MiB for Mistral 7B and Qwen2.5-7B, by comparing their file sizes with models that had already run on this machine. We also changed the program so that it continues the same answer log and checks this new registration. The prompts, order, random seeds, sampling settings, labelling and analysis are unchanged. The 144 answers are kept and will not be requested again. Nobody had read or labelled them when we made this change. The remaining 192 requests had not been sent: 24 for each of these five models and 72 for Qwen3-8B, whose launch requirement is unchanged.

New seal: `111ce8812acfd4da26e2fce72e8ec4e69b06e8b7b187de03bb8b5e4a94435d49` ([list](seals/T390.SHA256SUMS)).
