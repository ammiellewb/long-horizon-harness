# Long-horizon harness research

Workstreams owned here: TextQuests/Zork pipeline, Scout transcript analysis, annotation rubric, belief probe, plots A to E, results and writing. See `CLAUDE.md` for the full brief and `LOG.md` for session history.

## Current findings (2026-12-17)

Text games (Zork I, Wishbringer) with engine ground truth, a belief probe scored against it, 300-step runs. Numbers are from `LOG.md` and regenerate with `python scout/m1_ladder.py`, `python scout/family2_table.py` and `python scout/matched_tokens.py` in `textquests/`. Five seeds per cell unless stated, so score differences inside seed spread are reported as such.

- **Belief errors are still live on current models.** Baseline first-occurrence belief errors on Zork I are 0.08 to 0.13 per probe on deepseek-v4.1-flash, haiku-5.5 and sonnet-5.5, while score rises from 52 to 175 across those tiers.
- **First-occurrence errors are harness-fixable.** Forcing a state check every 10 steps cuts them to 0.014 to 0.017 per probe on all three models. A reminder to check closes part of the gap; models follow 17 to 37% of reminders and the stronger model does not follow more. Caveat: the probe can read the injected listing, so this is a ceiling.
- **Persisted errors are not moved by any mechanism tested.** A false belief survives a contradicting observation in 1.5 to 5.2% of contradiction events, in every arm, across seven models so far.
- **Fixing beliefs does not buy score on the tiers measured.** With engine inventory and location supplied every step (oracle upper bound), score stays inside the baseline seed range on deepseek-v4.1-flash and haiku-4.5. A 10-step window plus that state block uses 7 to 8 times fewer tokens on Zork I at similar score, but a sliding window defeats prompt caching, so the list-price cost is unchanged on haiku-4.5 (1.03x) and 0.61x on deepseek. It loses a third of the score on Wishbringer.
- **Both statements hold at matched compute.** Compared at equal tokens or equal dollars on Zork I, forced checking lowers first-occurrence errors at every budget on all four models, and no arm separates from baseline on score after accounting for the number of comparisons (5 seeds).
- **Not measured:** the oracle-state arms on a frontier model (sonnet-5.5 and haiku-5.5 are refused by a provider content filter since 2026-12-15).

Runs to date: 60 baseline (Nov), 60 death-continuing haiku-4.5 (Dec), 90 M1 ladder, 30 oracle-state.

## Layout

- `scout_report/` analysis code (`cooking_rubric.py`, `plots.py`, `report.py`), `RUBRIC.md`, plots and scan outputs
- `flash_lite_eval_20260627_09354/` CookingWorld 6-config x 10-seed `.eval` logs (zstd-compressed INSPECT logs)
- `textquests/` (submodule) fork of `centerforaisafety/textquests` with the TALES wrapper and Scout scanners
- `long-horizon/` (submodule) fork of `Utsabab/long-horizon` with the M7 world-model mechanism

## Collaborator repos

- Sam Ezeh, main framework and CookingWorld ablations: https://github.com/dignissimus/long-horizon-scaling
- Utsab Khakurel, branching simulator and runtime ALE detector: https://github.com/Utsabab/long-horizon
- TextQuests (CAIS): https://github.com/centerforaisafety/textquests

## Reference papers (PDFs at repo root)

Each entry says what the paper corroborates for this project: the broad thesis (harness design moves measured capability) or a specific sub-claim. Keep that distinction when citing.

- `2611.28298v1.pdf` Zhang, Chakraborty, Khattab (MIT CSAIL), "Language model harnesses can be Compositional Generalizers", arXiv 2611.28298, 20 Nov 2026. Argues that context-offloading harnesses with programmatic sub-calls keep each LM call locally in-distribution, so a model trained on short tasks generalizes to 2-64x longer ones (Sec 3); introduces surrogate harness training with synthetic environments (Sec 4). Relevant as a component ablation ladder (no harness, Pi, LM+REPL, RLM: Sec 2, Table 4, App. Table 8) with full token accounting (Table 5, App. C) but no compute-matched comparison; harnesses compared at fixed turn caps. Failure analysis is informal (turn-cap rate as non-termination, root-controller vs execution shift in App. D.2); no step-level belief ground truth, no typed channels. Corroborates the thesis and the "generalization gap decomposes into controller shift plus execution error" framing, which maps onto drift plus ALE. Long-context QA benchmarks, not games or coding.
- `2612.02442.pdf` Zeng, Zhao, Tian, Yang, Dai, Liu, Qiu, Zhuang, Zhu, Luo (MSRA / Xi'an Jiaotong), "Freehand: The Bitter Lesson Comes to Agent Harnesses", arXiv 2612.02442, 1 Dec 2026 [reported from the HTML, not yet read in full]. A minimal harness (bash with model-chosen timeouts, an editable transcript as memory, a cost footer) beats every first-party harness on frontier models (+5.1 pp mean over 11 settings, 95% CI +3.3 to +7.0, 49% lower cost) and loses to them on lower-tier models (difference-in-differences reversal +11 pp pooled). Five benchmarks (Terminal-Bench 4, TB-Science, Agents' Last Exam, OSWorld 2.1, AutomationBench), independent rounds rather than paired seeds, token counts and list-price cost per setting, no compute matching. Two component ablations (context self-management: accuracy flat, cost +7 to +19%; prompt plus tools: accuracy down 3 to 4 pp, cost +50 to +70%). Names three harness-induced failure mechanisms (affordance anchoring, fixed timeouts causing polling loops, heavy prompts shifting refusal boundaries) but no belief ground truth and no typed channels. **Corroborates the thesis and C1 directly**: the sign of a harness effect flips with model tier, which is our "crutch vs lever" bet stated as a difference-in-differences, and the same model moves 5 to 8 pp and 2 to 4x in cost by harness alone, so capability estimates are harness-conditional. Does not speak to any per-channel sub-claim. Its underpowered-benchmark remark (only 4 of 11 comparisons survive Holm correction on 63 to 70 binary tasks) is the same statistical problem as our 10-seed haiku grids.
- `2604.25850v4.pdf` "Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses" (arXiv 2604.25850). Coding-agent harnesses evolved from trace observability. Not yet extracted; relevance to be assessed.
- `Harness Engineering for Self-Improvement _ Lil'Log.pdf` Lilian Weng, Lil'Log blog post. Practitioner framing of harness engineering. Not yet extracted; relevance to be assessed.
- Core set referenced in `CLAUDE.md` §8 (Stellar Colosseum, HarnessBench, LIFE, CATTS, map-then-act, active epistemic control, TextQuests, Zork-Bench, TALES, Queen & Zou shelf-life): PDFs live in the shared project files, not in this repo.
