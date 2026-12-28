# Follow-up on reasoning

Added 2026-12-28, 20:35 UTC+8, before any follow-up question was sent.

**Follow-up on reasoning, added after Test 1.** We added this follow-up after seeing the Test 1 results and after post hoc analyses of archived answers. Reasoning did not consistently push high answers higher and low answers lower in those analyses. Most Test 1 answers were above 50, so we switched to 120 items from the public dnli materials for *Hearsay or Fact? How Framing and Elicitation Shape LLM Probability Updates* (arXiv:2610.27745), with the prompt text unchanged. We had already seen archived answers to these items, including those from Qwen3-8B with reasoning off. We ask Qwen3-8B (Q8_0) each item with reasoning on and off, in two answer formats, twice each (960 requests, each sent at most once). All compared answers are newly collected. Before sending any follow-up question, we switched the primary grouping to the above/below-50 split from Qwen3-8B's own archived reasoning-off answers; the secondary grouping uses the average of four other models. Archived answers are used only to form groups. We fixed the prompts, groups, scoring rules, 3-point threshold, intervals, and treatment of missing answers before any follow-up question was sent. With reasoning off, the model may still write a short explanation in its answer. Results apply only to this model and these items.

Seal of the prompts, program and analysis: `c1ecee0c99d2d3f3b95d4b7f648653b014c87700fa6abd1f40848fb38fd8cda4` ([list](seals/T317.SHA256SUMS)).

**Launch check changed before any request in this follow-up was sent.** The follow-up now starts based on free GPU memory alone; GPU utilization and other compute activity are still recorded but no longer delay the start. The prompts, grouping, and analysis are unchanged (new package SHA-256: `fd3b4fe7369acd625f4cb76e7cc52922c454595257ddbe47a44753be80196259`).

Added 2026-12-28, 23:24 UTC+8, before any follow-up question was sent. Current seal: `fd3b4fe7369acd625f4cb76e7cc52922c454595257ddbe47a44753be80196259` ([list](seals/T317-r4.SHA256SUMS)).

**Connection fix before any request in this follow-up was sent.** We corrected only how the runner connects to the local inference engine; no request had been sent at that point. The prompts, grouping, and analysis are unchanged (new package SHA-256: `52905b85751769f8f9c13350da809e159c50913d8b9d464fc9a7ecc1e5f93801`).

Added 2026-12-29, 00:49 UTC+8, before any follow-up question was sent. Current seal: `52905b85751769f8f9c13350da809e159c50913d8b9d464fc9a7ecc1e5f93801` ([list](seals/T317-r5.SHA256SUMS)).
