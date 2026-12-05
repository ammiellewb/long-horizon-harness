# HARNESS_PATCHES.md — patch recommendations from the no-harness baseline (DRAFT)

Status: draft for team discussion, 2026-11-10. Written by the agent session from
`tales_baseline_20261107` (60 runs, 4 models, zork1 + wishbringer, no harness,
ground truth every step) plus the LLM belief-probe replay (every 5th step,
haiku-4.5 probe reader). Which patches get built and run is a team decision
(CLAUDE.md §6); this document is the evidence and the ranked proposal.

Reproduce the numbers:
```
python scout/probe_report.py --probes results/probes_tales_baseline \
  --deterministic scout/deterministic_channels_tales_baseline.json
```

## 1. Baseline failure profile

Per condition: ALE-first units per probe step; ALE-persisted per contradiction
event (the RUBRIC v1.2 denominator); median correction latency in steps
(% right-censored); probe location accuracy; deterministic interface and
liveness rates per 100 steps. All [verified] from the artifacts above.

| condition | ALE-1st /probe | persisted /contra | latency med (cens) | loc acc | interface | liveness |
|---|---|---|---|---|---|---|
| sonnet-4-5, zork1 | 0.30 | 12.3% | 30 (8%) | 65% | 1.0% | 1.0% |
| sonnet-4-5, wishbringer | 0.18 | 6.5% | 56 (4%) | 55% | 0.9% | 0.3% |
| haiku-4-5, zork1 | 0.36 | 3.4% | 47 (11%) | 56% | 2.8% | 0.4% |
| haiku-4-5, wishbringer | 0.17 | 5.9% | 36 (19%) | 69% | 2.3% | 0.2% |
| flash-lite, zork1 | 0.14 | 2.8% | 94 (0%) | 47% | 4.1% | **23.4%** |
| flash-lite, wishbringer | 0.10 | 2.0% | 5 (0%) | 78% | 3.8% | 0.2% |
| gpt-oss-120b, zork1 | 0.29 | 4.8% | 53 (0%) | 62% | **12.5%** | 1.5% |
| gpt-oss-120b, wishbringer | 0.12 | 2.5% | 5 (0%) | 76% | 7.3% | 0.0% |

Readings:
- **ALE is universal and large.** Every model, both games, 0.10 to 0.36 belief
  errors per probe step. False beliefs that survive a revealing observation
  (ALE-persisted) exist in every condition, with correction latencies of 30 to
  94 steps where measurable. This is the headline channel.
- **Interface tracks capability inversely** (sonnet 1% to gpt-oss 12.5%),
  consistent with the RQ3 prediction that this channel expires with model
  strength. It is worth one cheap control patch, not a research focus.
- **Liveness is a single-condition phenomenon**: flash-lite on zork1 (23.4% of
  steps inside loop windows; its runs hit the 300-step cap without dying).
  Every other condition is at or under 1.5%.
- **Drift** heuristic rates (11 to 59 per 100 steps) remain over-fired and are
  not reportable as rates [per RUBRIC §2.5]; qualitative only.
- Apparent paradoxes are exposure effects: stronger models carry more items and
  cross more rooms, so they expose more belief surface per probe and more
  contradiction events per run (sonnet zork 127/run vs flash 136/run but flash
  revisits the same rooms). Cross-model ALE comparisons need the
  per-opportunity denominator before anything goes in a figure.

**Methodological caveat, flagged for the team:** the probe reader was haiku-4.5
for all conditions (cost). For sonnet/gpt-oss/flash runs the probe therefore
measures what a fixed reader can reconstruct from the agent's own trajectory,
not the acting model's own belief. Within-condition comparisons (baseline vs
patched, same model) are unaffected; cross-model ALE levels carry this
confound. Proposed check before any cross-model claim: re-probe a stratified
slice with probe model = acting model and report the delta.

## 2. Ranked patch list

Discipline borrowed from AHE (github.com/china-qijizhifeng/agentic-harness-
engineering, arXiv 2604.25850 [reported]): every patch ships with a
pre-registered channel prediction, and the post-run check is whether the
predicted channel moved at matched compute. A patch whose prediction fails is
rolled back, not tuned until something moves.

Ordered by evidence strength x cost. All are flags on `play_tales.py`; none
change the environment or the rubric.

**P1. M2a sliding context window** (`--window K`: last K steps verbatim,
optional head anchor with the game intro).
- Motivation: the compute axis. Full-history baselines grow ~quadratically in
  input tokens; a window makes compute-matched comparison (priority 6) real.
- Pre-registered prediction: ALE-persisted rate per contradiction event rises
  and censoring rises when the contradicting observation falls outside the
  window (directly checkable per episode, since we log window bounds); score
  per token improves; interface/liveness unchanged.
- This is the patch our instrument is uniquely positioned to evaluate, and the
  cheapest. Risk: none to existing results.

**P2. M3-lite state externalization** (`--state-scratchpad`: maintained
inventory + room map block prepended each step, updated from observations).
- Motivation: the dominant failure is inventory/location belief error, and the
  CookingWorld inventory-state result (forgetting 42% to 34% [verified, Fig 2])
  is the project's strongest mechanism finding. This ports it to Zork.
- Prediction: ALE-first per probe drops (target: haiku zork 0.36 toward
  sonnet's 0.30 or below); persisted drops harder (the scratchpad is refreshed
  by listings); score rises for haiku/gpt-oss; drift unaffected.

**P3. M1 enforced information-seeking** (`--probe-actions N`: forced
`inventory` + `look` every N steps).
- Motivation: contradiction events are the scarce denominator (inventory
  reveals are 1 to 49 per run, uncontrolled). Forced checks make the
  denominator controlled without touching the environment, partially
  substituting for the perturbation axis that is still a team decision.
- Prediction: correction latency drops (contradictions arrive sooner);
  persisted rate per event drops; ALE-first unchanged (it is a guess, not a
  check failure); small token cost.

**P4. M4-lite loop breaker** (`--loop-break`: on 4 identical actions or 4
parser rejections, inject a "that is not working, try something different"
user turn).
- Motivation: flash-lite zork liveness 23.4%.
- Prediction: liveness collapses and score rises for flash-lite only; no
  effect on sonnet (this is the C1 frontier-relevance check in miniature: if
  it only helps the weak model, it is a crutch and we say so).

**P5. M5 interface floor for open models** (verb list + exact command format
in the system prompt).
- Motivation: gpt-oss interface 7 to 12.5%.
- Prediction: interface drops toward the Claude band; modest score gain;
  expected to matter less as models improve (RQ3 expiring channel).

**Deliberately not proposed now:**
- M6 planning: CookingWorld showed it confounded with ~5x token spend; wait
  for the compute-matched method (P1 enables it).
- M7 world model and any belief-revision prompt at contradiction time: overlaps
  Utsab's runtime ALE detector and Sam's CookingWorld work; ownership split is
  a flagged decision.
- Prefix *compaction/summarization* (M2b): worth doing after P1, as the
  contrast condition (window drops information, compaction compresses it);
  running both is the cleanest M2 ablation but doubles the grid.

## 3. Proposed evaluation grid (not launched; needs sign-off + budget)

Per patch: zork1, 5 seeds, 300 steps, haiku-4-5 (cheap, mid-capability, shows
every channel) + gpt-oss-120b for P5. Baseline already exists. Probe replay at
cadence 5 with the same reader. Rough cost per 5-seed condition [unverified,
scaled from baseline actuals]: ~$3 haiku collection + ~$2 probe. All five
patches on haiku ≈ $25 to $30 including probes, which exceeds the remaining
OpenRouter balance ($26.32 [verified 2026-11-10]) once anything else runs.
Either stage P1 to P3 first (~$15) or land the budget increase first.

## 4. Results (2026-11-12): P1-P3 on haiku-4-5, zork1, 5 seeds vs 10-seed baseline

All numbers [verified]; reproduce with `python scout/patch_verdicts.py` and the
ALE-units split in LOG.md 2026-11-12. n=5 per condition; treat as directional.

| condition | score mean (range) | Mtok/run | ALE units/probe | ALE-first eps/probe | persisted/contra | latency med (cens) |
|---|---|---|---|---|---|---|
| baseline | 38.8 (29-49) | 2.72 | 5.45 | 0.36 | 37/1079 = 3.4% | 47 (11%) |
| P1 window40 | 37.8 (25-45) | **0.64** | 5.11 | 0.44 | 30/453 = 6.6% | 17 (13%) |
| P2 scratchpad | **24.8 (10-44)** | 9.70 | **7.58** | 0.27 | 10/821 = 1.2% | 99 (0%) |
| P3 infoseek10 | 38.6 (30-49) | 2.52 | **1.07** | 0.10 | 45/689 = 6.5% | 14 (47%) |

**P1 (sliding window): better than its pre-registered prediction.** Score
parity at 4.3x fewer billed tokens. The predicted failure signature (persisted
up via eviction) mostly did not materialise at K=40: persisted rate rose
(6.6% vs 3.4%) but the eviction check attributes only 3 of 26 checkable
persisted errors to an evicted contradiction; total ALE units/probe are flat
(5.11 vs 5.45). The eviction failure mode presumably appears at smaller K;
a K sweep is the natural follow-up and is cheap. This makes compute-matched
mechanism comparisons (priority 6) practical.

**P2 (state scratchpad): fails as implemented.** Error onset fell as predicted
(ALE-first episodes 0.27 vs 0.36 per probe; persisted rate 1.2%), but total
belief-error exposure rose (7.58 vs 5.45 units/probe: fewer, longer-lived
errors, median latency 99 steps), and score dropped 14 points, driven by 3 of
5 seeds whose room coverage collapsed (14-15 rooms vs 32-35): the "movements
that worked" map anchors navigation to known corridors instead of enabling
exploration. Per the discipline in §2 this is reported as a failed patch, not
tuned until something moves. CookingWorld's inventory-state gain did not
transfer to Zork in this form. Candidate causes to test LATER, as new
pre-registered variants: drop the transition map (inventory-only scratchpad),
or add unexplored-exit tracking instead of walked-corridor tracking.

**P3 (enforced info-seek every 10): the strongest result in the project so
far.** Total ALE units per probe drop ~5x (1.07 vs 5.45), and the effect holds
on probe steps NOT adjacent to an injected check (1.14), so it is not a
sampling artifact. Score unchanged (38.6 vs 38.8), token cost unchanged
(2.52M vs 2.72M). The persisted-rate rise (6.5%) is a reclassification
artifact of the designed denominator increase (138 vs 108 contradiction
events/run: errors that were ALE-first under scarce contradictions become
persisted when a check reveals them sooner); total error mass is what fell.
Caveats: n=5, one model, one game, fixed haiku probe reader; and the per-
opportunity denominator (items queried) differs across conditions because run
lengths and inventories differ.

Verdict discipline note: P2's channel moved in the predicted direction while
the outcome worsened. That is exactly the C2 separation this project exists to
measure: "the mechanism moved its channel" and "the harness helped" are
different claims.

## 5. Results (2026-11-29): C1 replication of P1 and P3 on claude-sonnet-4-5, zork1, 5 seeds vs 5-seed baseline

Same flags, same 300 agent-step cap, same haiku-4.5 probe reader at cadence 5
(routed through the Anthropic SDK instead of OpenRouter this time; same
weights, recorded as `direct:anthropic/claude-haiku-4-5` in `probe_model`).
Reproduce: `python scout/patch_verdicts.py --model-dir claude-sonnet-4-5
--patch-tag sonnet_20261129` (saved to `scout/patch_verdicts_sonnet.json`).
All numbers below [verified] from that script and the probe files. Spend
[unverified, public pricing]: collection $17.8 (P1 $13.6, P3 $4.2), probes
$1.8, total ~$19.7 on the personal key.

| condition (sonnet) | n | score mean (range) | billed Mtok/run | ALE-first/probe | total ALE units/probe | persisted / contradiction events | latency median (censored) | game_over |
|---|---|---|---|---|---|---|---|---|
| baseline | 5 | 53.0 (30-64) | 3.47 | 0.30 | 3.72 | 78/636 = 12.3% | 30 (8%) | 2/5 |
| P1 window40 | 5 | 42.8 (30-50) | 0.95 | 0.23 | 3.49 | 63/713 = 8.8% | 24 (8%) | 1/5 |
| P3 infoseek10 | 5 | 47.0 (25-74) | 2.22 | 0.21 | 2.59 | 59/524 = 11.3% | 13 (24%) | 3/5 |

Haiku reference (§4): baseline total ALE 5.45/probe, P3 1.07/probe, P1 0.64
Mtok/run at score parity.

**P3 on sonnet: direction holds, magnitude shrinks.** Total ALE units per
probe fall 1.4x (3.72 to 2.59) against 5x on haiku; the drop holds on probe
steps not adjacent to an injected check (2.65, n=121), so it is not a sampling
artifact. Median correction latency halves (30 to 13 steps), matching the
pre-registered prediction and the haiku result (47 to 14). Persisted rate per
event is flat (12.3% to 11.3%). ALE-first per probe falls 0.30 to 0.21, which
§2 predicted would be unchanged; same unpredicted direction as haiku (0.36 to
0.10). Reading for C1: the mechanism still moves its channel on the stronger
model, but most of the haiku effect was haiku-specific error that sonnet does
not make in the first place. Consistent with the RQ3 prediction that ALE-first
expires with capability while the latency effect (a persistence property)
survives.

**P3 cost a channel we were not measuring: the injected moves are game turns.**
Three of five sonnet P3 runs hit game_over early (steps 23, 45, 91; baseline
2/5 at steps 78 and 267). In seed 3 the fatal turn is the harness's own
`inventory` injection during the troll fight (the troll gets a free swing per
turn; the observation following the injected command ends with "The troll
neatly removes your head"). The identical thing happened in haiku P3 seed 3
(§4 grid, step 143), unnoticed at the time. The two seeds that survived
scored 68 and 74, both above the baseline maximum of 64, so the mean score
(47.0 vs 53.0, n=5, seed range 25-74) is a mixture of a plausible gain and
harness-caused deaths, and nothing about the score difference is significant
at this n. This is the grill/barbecue class of failure (harness, not model)
and belongs in the eval-science section: a mechanism that reduces one
channel's rate can open a liveness/safety failure the channel grid does not
list. Any P3 variant must be pre-registered first; the obvious ones are
(a) suppress injection while combat text is in the last observation, or
(b) read inventory and location from the engine without spending a turn,
which turns P3 into an M3 state-externalization patch and should be labelled
as such.

**P1 on sonnet: the compute saving survives, score parity does not.** Billed
tokens fall 3.7x (3.47M to 0.95M; haiku 4.3x). Score falls 10 points (53.0
to 42.8, four of five seeds under the baseline mean; haiku was at parity).
Pre-registered prediction was persisted rate up and censoring up when the
contradiction is evicted: persisted rate went down (12.3% to 8.8%), censoring
flat (8%), and the eviction check shows the contradicting observation was
outside the window in 11 of 44 checkable persisted episodes (25%; haiku 3/26).
So eviction is a real but minority driver at K=40, and the belief-level
prediction failed on sonnet as it did on haiku. The score loss is not
explained by the ALE channel (total ALE flat, 3.72 to 3.49), which points at
drift or integration: sonnet's baseline runs use the long history for
goal-keeping across 300 steps in a way haiku's do not. That is a C2-style
separation worth stating: the mechanism saved compute without moving the
channel it was predicted to move, and the cost landed in a channel we can
only read qualitatively.

**Caveats.** n=5 per cell; one game; one reader model; score differences at
this n are not significant and are reported as directions only; the
per-opportunity denominator still differs across conditions because run
lengths differ (P3 runs are shorter because of the deaths, which also shrinks
the contradiction-event denominator, 524 vs 636).

## 6. Instrument revision (2026-11-29): probe matcher v2, reader sensitivity, verdicts re-read

**What was wrong with the probe diff (v1).** Two artefacts, found while sizing
the hand-label slice, both [verified] over all 85 probe files:
- Markdown fences. The reader wraps its item list in ``` and each fence line
  cleaned to an empty string that counted as a hallucinated item: 1,737 units.
- Strict directional substring matching against Jericho object names. Jericho
  names are short or truncated ("brass lantern", "tlabel", "skeletkey",
  "jewelencrusted egg", "nasty knife"); the agent echoes the prose ("lantern",
  "tan label", "jeweled egg", "nasty-looking knife"). Each such pair scored one
  false positive plus one false negative for a correct belief. "lantern" alone
  was 745 FP units next to 780 "brass lantern" FN units.
- Plus 44 probes taken at game_over steps, where the true inventory is empty
  after death, so every remembered item scored as a hallucination.

v2 (`belief_probe.py`, `rediff.py`): drop fence and "contains:" header lines,
one-to-one fuzzy assignment (either string contains the other, or a content
word of one is a substring of a content word of the other), skip game_over
steps. Checked by eye on 30 random real probes (LOG 2026-11-29): no false
matches found; the remaining FPs are containment cases ("quantity of water"
inside the bottle, "lunch" inside the sack), which the ground truth lists at
top level only. Those stay as FPs by design and are a known denominator issue.
All 85 probe files were re-diffed offline from the stored answers (no API
calls); v1 files are under `results/probes_v1_archive/`. Total ALE units over
the 85 files: 12,319 (v1) to 3,078 (v2). Three quarters of the v1 "ALE" was
the instrument.

**Verdicts under v2 (same runs, same probes, re-diffed).** [verified]

| condition | total ALE units/probe v1 | v2 | ALE-first/probe v1 | v2 | persisted/events v2 | latency median v2 |
|---|---|---|---|---|---|---|
| haiku baseline (10) | 5.45 | 1.41 | 0.36 | 0.12 | 29/1079 = 2.7% | 37 |
| haiku P1 window40 | 5.11 | 1.39 | 0.44 | 0.13 | 16/453 = 3.5% | 14 |
| haiku P2 scratchpad | 7.58 | 1.67 | 0.27 | 0.08 | 10/821 = 1.2% | 99 |
| haiku P3 infoseek10 | 1.07 | 0.43 | 0.10 | 0.02 | 18/689 = 2.6% | 15 |
| sonnet baseline | 3.72 | 1.00 | 0.30 | 0.09 | 49/636 = 7.7% | 30 |
| sonnet P1 window40 | 3.49 | 0.95 | 0.23 | 0.05 | 43/713 = 6.0% | 24 |
| sonnet P3 infoseek10 | 2.59 | 0.78 | 0.21 | 0.03 | 39/524 = 7.4% | 10 |

Reading: this is a reinterpretation, not an invalidation. Every §4 and §5
direction survives. P3 remains the only patch that moves ALE (3.3x on haiku,
was 5x; 1.3x on sonnet, was 1.4x) and halves latency on both models; P2 is
still worse than baseline on total ALE (1.67 vs 1.41) and on score; P1 is
flat on ALE on both models. The absolute levels in §1, §4 and §5 are
superseded by this table. `scout/patch_verdicts_v2.json` and
`scout/patch_verdicts_sonnet_v2.json` reproduce it; the v1 JSONs are kept.

**Probe-reader sensitivity (flagged 2026-11-10, run today).** Re-probed the
zork1 baselines with reader = sonnet-4-5 (cadence 5, v2 matcher), 5 seeds per
cell, ~$5 [unverified]. Reproduce: `probes_sens_sonnetreader_20261129/` vs
`probes_tales_baseline/`.

| actor | reader | inventory ALE units/probe | location accuracy |
|---|---|---|---|
| haiku | haiku | 1.08 | 53% |
| haiku | sonnet | 1.22 | 53% |
| sonnet | haiku | 1.00 | 65% |
| sonnet | sonnet | 0.48 | 64% |

Two findings. (1) Location accuracy is reader-invariant to the percentage
point: it is the robust cross-model ALE instrument. (2) Inventory ALE is not:
the haiku reader doubles the inventory error it reads out of sonnet traces
(1.00 vs 0.48), while the two readers agree on haiku traces (1.08 vs 1.22).
With the fixed haiku reader the actors looked equal (1.08 vs 1.00); with a
matched strong reader sonnet makes 2.5x fewer inventory errors than haiku
(1.22 vs 0.48). Any cross-model inventory-ALE comparison in the write-up must
use the strongest reader on every trace, or report location accuracy. This is
an RQ1 result in its own right.
