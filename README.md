# Long-horizon harness research

Workstreams owned here: TextQuests/Zork pipeline, Scout transcript analysis, annotation rubric, belief probe, plots A to E, results and writing. See `CLAUDE.md` for the full brief and `LOG.md` for session history.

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
- `2604.25850v4.pdf` "Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses" (arXiv 2604.25850). Coding-agent harnesses evolved from trace observability. Not yet extracted; relevance to be assessed.
- `Harness Engineering for Self-Improvement _ Lil'Log.pdf` Lilian Weng, Lil'Log blog post. Practitioner framing of harness engineering. Not yet extracted; relevance to be assessed.
- Core set referenced in `CLAUDE.md` §8 (Stellar Colosseum, HarnessBench, LIFE, CATTS, map-then-act, active epistemic control, TextQuests, Zork-Bench, TALES, Queen & Zou shelf-life): PDFs live in the shared project files, not in this repo.
