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

## 7. Instrument revision 2 (2026-12-04): step alignment, matcher v2.1, judge audit

**Step alignment (v3).** `logs[t]["ground_truth"]` is recorded after action t
executes; the probe history ends with (observation_t, action_t), so the reader
has not seen the result of action t. Probes were scored against a state the
agent could not have observed. Fix: score against `logs[t-1]["ground_truth"]`
(the observed state); items that change between t-1 and t and a room the agent
just moved into are in transition and are never errors (the belief may
anticipate the action just issued). Measured offline over all 4,028 probes
[verified]: location accuracy 0.62 under the old alignment, 0.74 strict t-1,
0.85 with anticipation credited; inventory ALE per probe 0.87 vs 0.85. The
inventory verdicts were robust to the offset; the location numbers in §4 to §6
were not and are superseded.

**Matcher v2.1.** From the judge audit (below): container contents are not in
Jericho's `get_inventory()` (water in the bottle, lunch in the sack), so lines
indented under or following a "contains:" header, water on its own, and
parenthetical state notes are dropped; prose lines (>7 words) are dropped;
repeated items are one belief; truncated or run-together engine room names
("CanyBottom", "West House", "Atlant") match by token prefix; content words
sharing a 6+ character prefix match ("matchbox" vs "matchbook").

**Judge audit** (`scout/audit_matcher.py`, claude-sonnet-5-5 judge given the
same inputs and the same rule, 60 stratified probes per draw, ~$0.20 per draw)
[verified]:

| matcher | draw | per-probe ALE agree | location agree | matcher units | judge units |
|---|---|---|---|---|---|
| v2 + v3 alignment | seed 0 | 46/60 | 55/60 | 62 | 45 |
| v2.1 partial (water rule) | seed 0 re-draw | 47/60 | 57/60 | 80 | 73 |
| v2.1 partial (judge rule aligned) | seed 0 re-draw | 55/60 | 60/60 | 77 | 61 |
| v2.1 final | seed 1 (fresh) | 58/60 | 60/60 | 59 | 55 |

Residual over-count 7%, inside the 10% threshold set beforehand. The judge
never found an error the matcher missed in the final draw (matcher-negative,
judge-positive: 0/24). Re-diff and verdicts are offline, no spend.

**Verdicts under v3 + v2.1** (`scout/patch_verdicts_v3.json`,
`patch_verdicts_sonnet_v3.json`) [verified]:

| condition | model | score | Mtok/run | ALE-first/probe | persisted/contradiction | latency med | location acc |
|---|---|---|---|---|---|---|---|
| baseline | haiku (10) | 38.8 | 2.72 | 0.09 | 20/1079 (1.9%) | 46 | 97% |
| P1 window40 | haiku | 37.8 | 0.64 | 0.09 | 14/453 (3.1%) | 9 | 98% |
| P2 scratchpad | haiku | 24.8 | 9.70 | 0.06 | 7/821 (0.9%) | 93 | 98% |
| P3 infoseek10 | haiku | 38.6 | 2.52 | 0.00 | 8/689 (1.2%) | 6 | 95% |
| baseline | sonnet (5) | 53.0 | 3.47 | 0.08 | 34/636 (5.3%) | 29 | 99% |
| P1 window40 | sonnet | 42.8 | 0.95 | 0.04 | 32/713 (4.5%) | 24 | 97% |
| P3 infoseek10 | sonnet | 47.0 | 2.22 | 0.03 | 19/524 (3.6%) | 10 | 96% |

Reading: P3 still removes ALE-first on haiku (0.09 to 0.00 per probe) and cuts
it 2.7x on sonnet, and halves or better the correction latency on both. P2's
"ALE up" from §4 does not survive v2.1: its per-probe rates are now at or below
baseline, so P2's verdict is "score -14 at 3.6x tokens with no channel gain",
not "channel worse". P1 is unchanged: a compute result, not a channel result.
Location accuracy is now 95 to 99% everywhere and no longer discriminates.

### 7.1 P3b, combat-guarded enforced info-seek (pre-registered 2026-12-04, before launch)

**Problem.** P3's injected `inventory`/`look` are game turns. In 2 of the 6 P3
deaths (haiku seed 3 step 142, sonnet seed 3 step 22) the fatal blow landed on
an injected turn during a troll fight [verified]. The other four deaths were on
agent turns (thief, troll, darkness), same as the baseline deaths.

**Variant.** `--info_seek_guard combat`: defer the due check while
`_combat_active()` is true, judged only from the last two observations and the
agent's last action (regex over troll/thief/cyclops/axe/parry/lunge/glow and
attack verbs). The deferred check fires at the first quiet agent step, so N=10
becomes a minimum cadence. Text-only on purpose: an engine-side villain check
would turn the guard into state externalization (M3). Offline replay on the 10
existing P3 runs: 17 of 167 injections (10%) would have been deferred, and both
fatal injections are caught [verified].

**Grid.** or-claude-haiku-4-5 via OpenRouter, zork1, seeds 0-4, 300 agent
steps, run_id `tales_p3b_infoseek10_guard_20261204`. Cost: the P3 haiku grid
billed $2.06 at $1/$0.10/$5 per Mtok [verified from per-step logs]; P3b budget
$2.40 plus ~$2 probe replay (haiku reader, cadence 5). Comparison sets: the P3
haiku grid (same seeds) and the 10-run haiku baseline.

**Predictions.**
1. Zero deaths on injected turns (P3: 1 of 5 runs).
2. Seed 3 survives past step 142; mean score >= P3 (38.6) and within 3 of baseline (38.8). A fall of more than 5 below baseline with deaths on agent turns would mean info-seek does not cause combat deaths but does not prevent them either.
3. ALE-first/probe <= 0.02 (P3 0.00, baseline 0.09); persisted/contradiction <= baseline 1.9%; median latency <= 10.
4. Deferrals ~10% of due checks; tokens/run within 15% of P3 (2.52 Mtok).
5. If 1 to 3 hold, P3b replaces P3 as the M1 reference condition and the §4 to §6 P3 numbers are reported as the unguarded ablation.

### 7.2 Reader sensitivity re-read under v3 + v2.1 (zork1 baselines, seeds 0-4) [verified]

| actor | reader | probes | inventory ALE/probe | location acc | ALE-first episodes |
|---|---|---|---|---|---|
| haiku-4.5 | haiku | 239 | 0.86 | 96% | 22 |
| haiku-4.5 | sonnet-4.5 | 241 | 0.79 | 98% | 20 |
| sonnet-4.5 | haiku | 248 | 0.62 | 99% | 19 |
| sonnet-4.5 | sonnet-4.5 | 248 | 0.40 | 99% | 15 |

The §6 reading softens but holds: the fixed haiku reader shows a 1.4x actor gap
on inventory ALE, a matched strong reader shows 2x (§6 said 1.0x vs 2.5x under
the old alignment and matcher). Location accuracy is saturated at 96 to 99% for
every pair and is no longer a useful cross-model statistic on these models; it
stays in the tables as a sanity check.

### 7.3 P3b result and P3c amendment (2026-12-04)

**P3b outcome** (`tales_p3b_infoseek10_guard_20261204`, haiku, zork1, seeds 0-4,
$0.79 billed [verified from OpenRouter usage delta]). Prediction 1 failed:
seed 3 died on an injected turn again, at step 35. The guard did not fire
because the thief's approach is announced as "Your sword is glowing with a
faint blue glow", and the pre-registered regex only matched "sword glow" or
"has begun to glow". The injected `inventory` gave the thief a free turn and he
killed the agent in it. All five P3b runs ended in death (troll 1, thief 2,
drowning 1, injected-turn thief 1), mean score 32.4 vs P3 38.6 and baseline
38.8; four of the five deaths were on agent turns and are the actor's own
combat-seeking, not the harness. Deferrals 31 of 112 due checks (28%, more than
the 10% predicted, because the guard also fires on the thief's room text once
he is following the agent). Probed below with the rest.

**P3c, guard v2 (pre-registered before launch).** Regex amended to match any
"sword ... glow" phrasing within 30 characters and the thief's room description
("Someone carrying a large bag", "suspicious-looking individual"). Offline
replay on the 10 P3 runs: 23 of 167 injections (14%) deferred, both fatal
injections caught; on the P3b seed-3 transcript the guard fires at step 34
[verified]. Grid: same as P3b, run_id `tales_p3c_infoseek10_guard2_20261204`,
budget $2.40 (P3b billed $0.79 because every run died early). Predictions as
§7.1 with 1 restated: zero deaths on injected turns across 5 seeds. If a death
on an injected turn still occurs, the text-only guard is declared insufficient
and the next variant reads the engine's villain state (reclassified M3-assisted).

### 7.4 P3b and P3c results (2026-12-05) [verified, `scout/patch_verdicts_v3.json`]

| condition | n | score (min-max) | Mtok/run | ALE-first/probe | total ALE/probe | persisted/contradiction | latency med | deaths on injected turn | deaths on agent turn | deferred checks |
|---|---|---|---|---|---|---|---|---|---|---|
| baseline | 10 | 38.8 (29-49) | 2.72 | 0.09 | 1.27 | 20/1079 (1.9%) | 46 | - | 5/10 | - |
| P3 infoseek10 | 5 | 38.6 (30-49) | 2.52 | 0.00 | 0.03 | 8/689 (1.2%) | 6 | 1/5 | 2/5 | 0 |
| P3b guard v1 | 5 | 32.4 (25-39) | 0.60 | 0.01 | 0.14 | 9/266 (3.4%) | 17 | 1/5 | 4/5 | 31 |
| P3c guard v2 | 5 | 35.6 (25-49) | 1.90 | 0.01 | 0.17 | 15/484 (3.1%) | 10 | 0/5 | 3/5 | 23 |

Against the §7.3 predictions: (1) holds for P3c, zero deaths on injected turns
over 5 seeds and 63 injections; (2) fails, mean score 35.6 is 3.2 below baseline
and 3.0 below P3, with three deaths on agent turns (troll fights at steps 30 to
60), which is the branch the pre-registration named "info-seek does not cause
combat deaths but does not prevent them either"; (3) ALE-first and latency hold,
persisted/contradiction does not (3.1% vs 1.9%, on 15 episodes); (4) deferrals
27% of due checks, above the 14% replay estimate because the guard keeps firing
while the thief follows the agent; (5) P3c is the M1 reference condition for the
guard, and the P3 numbers stay as the unguarded ablation.

Two caveats that matter more than the table. First, haiku's combat deaths are
the dominant end-of-run event in every condition (5 of 10 baseline runs, 10 of
15 P3-family runs), so a 5-seed score mean on this actor is mostly a count of
who picked a fight with the troll. Score differences under 5 points between
P3 variants are inside that noise. Second, total ALE per probe under the P3
family (0.03 to 0.17 vs 1.27) is partly a property of the probe, not the actor:
the injected inventory listing sits in the same window the reader sees, so the
reader can copy it. The probe measures what a correct belief would be given the
evidence in context; it cannot separate "the actor's belief improved" from "the
evidence is now in the window". ALE-persisted (acting against evidence already
seen) is the statistic that does not have this problem, and on it the P3 family
is inconclusive at this n. The v2 matcher's P3 figure (0.43/probe, §6) was
mostly the reader echoing "The glass bottle contains: a quantity of water" from
the injected listing, which is why v2.1 moved P3 far more than baseline.

Seed 3 of P3c was cut at agent step 267 by ten consecutive OpenRouter connection
errors and resumed to 300 from the saved log (deterministic replay); the grid
ran 15 hours wall-clock for that reason. Billed: P3b $0.79, P3c about $2.26
including its probe replay [verified from OpenRouter usage deltas]. Plot:
`scout/plots_out_tales/multiseed/p3_variants_haiku.png` (n-alive panel shows
the deaths).

### 7.5 Death-continuing scoring rule, pre-registered 2026-12-06 (before launch)

**Problem.** Combat deaths end 5 of 10 baseline and 10 of 15 P3-family haiku
runs (§7.4). Jericho reports done=True on every Zork I death and the wrapper
stopped there, so a 5-seed score mean on haiku is mostly a count of who fought
the troll. Zork I itself resurrects the player (10-point penalty, items
scattered, third death permanent), verified by replaying a dead run through
the engine: it keeps accepting moves [verified].

**Rule.** `--continue_after_death`: a death is a logged event (`death: true`
on the fatal step, `deaths` and `death_steps` at top level); the run continues
until victory, a permanent death (no resurrection text), an emulator halt, or
the step cap. Score keeps the game's own penalty. This is a scoring rule, not
a mechanism; it is applied identically to every condition in the grid and is
off for all earlier run_ids.

**Grid.** claude-haiku-4-5-direct (haiku-4.5 snapshot 20251001 on the
personal Anthropic key, because the OpenRouter key cap is $3.49), zork1,
seeds 0-9, 300 agent steps, two run_ids: `tales_baseline_cont_20261206`
(no mechanism) and `tales_p3c_cont_20261206` (`--info_seek_every 10
--info_seek_guard combat`). Cost [estimate from sonnet direct runs' token
shape at haiku prices $1/$0.10/$5]: ~$0.5 per 300-step run, 20 runs ~$10;
probe replay (haiku reader, direct, cadence 5) ~$5. Budget $17 of the ~$39
on the key. Provider differs from the Nov grids (OpenRouter), so the two
conditions here are compared with each other; comparisons to §4 to §7.4
carry a provider caveat.

**Predictions.**
1. Deaths per run: baseline 0.8 to 1.5 (one troll death in most seeds, some thief deaths); P3c within 0.3 of baseline, with zero deaths on injected turns. If P3c shows more deaths, the guard is leaking.
2. Mean final score at 300 steps: both above the death-truncated means (38.8, 35.6); P3c within 5 of baseline. The 10-seed min-max range narrows relative to §7.4.
3. ALE-first per probe: P3c below baseline by at least 3x (§7.4: 0.00-0.01 vs 0.09). ALE-persisted per contradiction event: this is the clean test; prediction P3c <= baseline. If P3c is higher on 10 seeds as it was on 5 (§7.4), enforced info-seek is declared to move ALE-first only.
4. Correction latency median: P3c <= half of baseline.
5. Interface, liveness and drift heuristic rates (deterministic scanners): unchanged, as in every P3 grid so far.

### 7.6 Death-continuing grid results (2026-12-06) [verified, `scout/patch_verdicts_cont.json`]

haiku-4.5 (direct Anthropic key), zork1, 10 seeds each, 300 agent steps, runs
continue through Zork's resurrection. 19 of 20 runs reached the step cap; P3c
seed 3 died three times and the third death is permanent (game over at step
165). Reader for probes: the same haiku-4.5 snapshot, direct, cadence 5.

| condition | n | score (min-max) | Mtok/run | deaths/run (on injected turn) | death causes | ALE-first/probe | total ALE/probe | persisted/contradiction | latency med (cens) | location acc |
|---|---|---|---|---|---|---|---|---|---|---|
| baseline | 10 | 33.3 (15-49) | 4.10 | 0.70 (0) | troll 4, grue 2, thief 1 | 0.09 | 0.92 | 36/1395 (2.6%) | 37 (8%) | 99% |
| P3c guard v2 | 10 | 34.7 (14-49) | 4.52 | 1.20 (0) | troll 7, thief 4, other 1 | 0.02 | 0.12 | 60/2065 (2.9%) | 13 (10%) | 95% |

Against the §7.5 predictions:
1. **Fails in the direction not anticipated.** Zero deaths on injected turns (the guard works), but P3c dies 0.5 more per run than baseline, not within 0.3. The deaths come later (median step 188 vs 67) and are troll and thief fights; the P3c runs reach more of the dungeon and meet more villains. This is exposure, and it costs 10 points and the inventory each time.
2. Partly. P3c is within 5 of baseline (34.7 vs 33.3). Neither mean is above the death-truncated means from §7.4 (38.8, 35.6); continuing through a death does not add score on this actor because each death costs 10 points and scatters the items, and the provider changed. The 10-seed min-max range did not narrow (15-49 either way): seed spread on haiku is the dominant variance even with deaths handled.
3. **ALE-first holds (0.09 to 0.02, 4.5x). ALE-persisted does not** (2.6% vs 2.9% of contradiction events, 36 vs 60 episodes; per-run medians 3.1% vs 2.4%). Under the pre-registered rule, **enforced information-seeking is declared to move ALE-first only.** It stops false beliefs from forming by putting the evidence in front of the agent; it does not make the agent revise a belief it already holds against evidence it has already seen.
4. Holds. Median correction latency 37 to 13 steps.
5. Not yet re-scanned; the multi-seed plot's cumulative deterministic-error panel shows P3c above baseline, which is mostly its extra logged steps (injected turns count as steps).

What this changes in the story. The P3 family's headline from §4 ("total ALE 3.3x down") rested on the probe copying the injected listing. With ten seeds, no censoring by death, and the clean statistic, the result is narrower and more useful: M1 enforced info-seek moves ALE-first and correction latency, leaves ALE-persisted where it was, costs nothing in score or tokens per step, and increases exposure to the game's hazards by moving the agent further. That is a channel-specific signature (C2), and ALE-persisted stays open for a belief-revision mechanism rather than an evidence-gathering one.

Cost [estimated from per-step token logs at $1/$0.10/$5]: runs $11.85, probes $5.38; about $17 on the Anthropic key, matching the §7.5 estimate. Plot: `scout/plots_out_tales/multiseed/cont_haiku.png` (n alive stays at 10).

### 7.7 P6, belief-revision prompt on top of P3c (pre-registered 2026-12-06, before launch)

**Why.** §7.6: enforced info-seek (M1) moves ALE-first and latency, not
ALE-persisted. The mechanism that should move ALE-persisted is one that makes
the agent revise a belief when evidence arrives, not one that fetches more
evidence. P6 is the cheapest such mechanism: a fixed instruction appended to
the user message whenever it carries direct state evidence (an inventory
listing, injected or the agent's own, or an info-seek block), telling the
agent to compare the evidence with its recent assumptions and open its
reasoning with "CORRECTION:" if anything differs. No extra API calls; the
cost is output tokens. Stacked on P3c so a check fires at least every 10
agent steps and the contradiction-event denominator stays controlled.

**Grid.** claude-haiku-4-5-direct, zork1, seeds 0-9, 300 agent steps,
`--continue_after_death --info_seek_every 10 --info_seek_guard combat
--revision_check`, run_id `tales_p3c_p6_cont_20261206`. Comparison set: the
§7.6 grids (same provider, seeds, scoring rule). Cost ~$6 runs + ~$3 probes
on the Anthropic key (~$22 available). Pre-flight `preflight_patches/preflight_p6` OK.

**Predictions.**
1. ALE-persisted per contradiction event below both P3c (2.9%) and baseline (2.6%); target under 1.5%. If it is not below P3c, a prompt-level revision instruction does not move ALE-persisted on this actor and the next candidate is a structural one (harness-maintained belief table diffed against listings, which is M3).
2. Median correction latency at or below P3c's 13 steps.
3. ALE-first per probe unchanged from P3c (0.02 ± 0.02): P6 acts after evidence arrives, not before.
4. Score within 5 of P3c (34.7); tokens per run within 15% of P3c (4.52 Mtok), the difference being output tokens from CORRECTION lines.
5. Deaths per run and injected-turn deaths as P3c (1.2, 0). P6 does not touch movement.
6. "CORRECTION:" appears in at least 10% of checked steps; if it never appears, the instruction was ignored and the result is uninformative about revision rather than negative.

### 7.8 Drift two-judge slice (2026-12-06) [verified, `scout/drift_slice_20261206.json`]

RUBRIC v1.4 says drift has no engine ground truth, so the number is reader
agreement. 98 eight-step windows (5 per run at steps 30/90/150/210/270, from
the 20 death-continuing runs, injected entries stripped so judges are blind
to condition), judged by claude-sonnet-5-5 and openai/gpt-oss-120b with the
same written definition. Cost $0.36.

| | n windows | sonnet-5-5 drift | gpt-oss-120b drift | both | 
|---|---|---|---|---|
| baseline | 50 | 12 | 5 | 5 |
| P3c | 48 | 6 | 2 | 1 |

Raw agreement 87%, Cohen's kappa 0.42 (moderate). 12 of the 13 disagreements run
one way: sonnet labels maze wandering and room cycling "no stated purpose,
no mapping" as drift; gpt-oss labels the same windows "systematically
exploring", which is a subgoal. That is the definitional boundary the rubric
left open (aimless exploration vs purposeful search), not judge noise, and
it is the question a human adjudicator can answer. The 13 windows are in
`scout/drift_adjudication_20261206.md` with a `human:` line each; that is
the whole human labelling task for drift, about 30 minutes.

Qualitative read, X of Y as the rubric requires: both judges see less drift
under P3c than baseline (6 vs 12 of ~50 for sonnet, 2 vs 5 for gpt-oss),
concentrated in steps 60 to 270; no drift in the first 30 steps by either
judge. Consistent with the forced `look` every 10 steps re-anchoring the
agent, and with the CookingWorld finding that structure suppresses drift.
Not a number to headline: it is 1 to 5 windows out of 48 on the strict
(both-judges) count.

### 7.9 P6 result (2026-12-06) [verified, `scout/patch_verdicts_cont.json`]

| condition | n | score (min-max) | Mtok/run | deaths/run (inj) | ALE-first/probe | total ALE/probe | persisted/contradiction | latency med (cens) | CORRECTION used |
|---|---|---|---|---|---|---|---|---|---|
| baseline | 10 | 33.3 (15-49) | 4.10 | 0.70 (0) | 0.09 | 0.92 | 36/1395 (2.6%) | 37 (8%) | - |
| P3c | 10 | 34.7 (14-49) | 4.52 | 1.20 (0) | 0.02 | 0.12 | 60/2065 (2.9%) | 13 (10%) | - |
| P3c + P6 | 10 | 29.8 (14-49) | 4.74 | 1.30 (1) | 0.01 | 0.12 | 63/1988 (3.2%) | 6 (2%) | 53/274 checks (19%) |

Against the §7.7 predictions: (1) **fails**: ALE-persisted per contradiction
event is 3.2%, not below P3c (2.9%) or baseline (2.6%); per-run medians 3.0%
vs 2.4%. Under the pre-registered rule, a prompt-level revision instruction
does not move ALE-persisted on this actor, and the next candidate is
structural (a harness-maintained belief table diffed against each listing,
which is M3). (2) Holds: median latency 13 to 6 steps, censored 10% to 2%.
Note that 6 is close to the probe cadence of 5, so P6 is at the floor of what
this instrument can resolve; a cadence-1 probe on a subsample would be needed
to see below it. (3) Holds: ALE-first 0.02 to 0.01. (4) Holds, barely: score
29.8 is 4.9 below P3c, tokens +5%. (5) Holds in count (1.3 vs 1.2 deaths per
run, same causes); one death on an injected turn, because a parser error
("I don't know the word 'about'") sat between the thief sighting and the
injected turn and the two-observation guard window missed it. A guard that
remembers a villain sighting until the next room change would close this.
(6) Holds: the agent opened with CORRECTION on 19% of checked steps, so the
instruction was read and used.

Reading. The agent revises faster when told to, and it does not stop forming
false beliefs that survive a contradiction. Put together with §7.6: evidence
gathering (M1) removes first-occurrence errors, a revision prompt shortens
how long an error lives, and neither reduces the number of errors that
outlive at least one contradicting observation. That count is the
ALE-persisted channel as defined in CLAUDE.md §2, and on haiku it has sat at
2.6 to 3.2% of contradiction events across four conditions and 40 runs. The
honest summary for the write-up is that ALE-persisted on this actor is not
prompt-fixable; whether it is structure-fixable (M3 belief table) or
model-limited is the next pre-registered question, and the RQ3 prediction
in CLAUDE.md §2 (ALE-persisted persists across model generations) now has a
within-model counterpart: it also persists across harness mechanisms.

Spend 2026-12-06 on the Anthropic key, all estimated from per-step token
logs at public prices: runs $18.16 (three grids), probes $8.41, drift judge
$0.33, total about $27. Remaining on the key roughly $12 [estimated].

### 7.10 P7, harness-maintained belief table (M3) on top of P3c, pre-registered 2026-12-07 before launch

**Why.** §7.9: a revision prompt (P6) shortens how long a false belief lives
but does not reduce how many beliefs survive a contradicting observation.
The structural version of the same idea is a belief table the harness keeps
and shows on every step: current room, the inventory as last evidenced (last
listing, updated by "Taken."/"Dropped." results), and the diff between the
last two listings. The diff is the contradiction made explicit by the
harness instead of being left for the model to notice. This is M3 (state
externalization) and the CookingWorld result that inventory state cut
forgetting from 42% to 34% is the prior. It is NOT P2: no room trail and no
movement list, which were P2's exploration anchor. Built only from past
observation text; no engine state.

**Grid.** claude-haiku-4-5-direct, zork1, seeds 0-9, 300 agent steps,
`--continue_after_death --info_seek_every 10 --info_seek_guard combat
--belief_table`, run_id `tales_p3c_p7_cont_20261207`. Comparison set: §7.6
and §7.9 grids. Cost ~$6.5 runs on the Anthropic key (~$12 left) and ~$3
probes on the new $250 OpenRouter key (haiku reader, same snapshot;
provider of the reader differs from the §7.6 probes, noted). Pre-flight
`preflight_patches/preflight_p7` OK.

**Predictions.**
1. ALE-persisted per contradiction event below baseline (2.6%) and P3c (2.9%); target under 2%. If not, ALE-persisted on haiku is declared not harness-fixable by evidence, prompt, or state externalization, and the remaining explanation is model-limited (RQ3 territory).
2. Total ALE per probe at or below P3c's 0.12 (the probe can also read the table, same caveat as the injected listing).
3. Latency median at or below P6's 6 (cadence floor); ALE-first unchanged (0.01 to 0.02).
4. Score within 5 of P3c (34.7); tokens within 15% of P3c (4.52 Mtok).
5. Rooms visited per run at or above P3c's 30.0 (no P2-style anchoring); deaths per run 1.0 to 1.5 with zero on injected turns.

### 7.11 P7 result and provider control (2026-12-07) [verified, `scout/patch_verdicts_cont.json`]

The Anthropic key ran dry mid-grid, so P7 and a provider-control baseline
ran the same haiku-4.5 snapshot through OpenRouter (10 seeds each, death-
continuing rule, probes with the same reader via OpenRouter).

| condition | provider | n | score (min-max) | Mtok/run | output k/run | deaths/run (inj) | rooms | ALE-first/probe | total ALE/probe | persisted/contradiction | latency med |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseline | direct | 10 | 33.3 (15-49) | 4.10 | 13.5 | 0.70 (0) | 26.1 | 0.09 | 0.92 | 36/1395 (2.6%) | 37 |
| baseline | OpenRouter | 10 | 30.7 (14-49) | 3.64 | 12.7 | 1.20 (0) | 28.7 | 0.13 | 1.15 | 26/1412 (1.8%) | 57 |
| P3c | direct | 10 | 34.7 (14-49) | 4.52 | 14.2 | 1.20 (0) | 30.0 | 0.02 | 0.12 | 60/2065 (2.9%) | 13 |
| P3c + P6 | direct | 10 | 29.8 (14-49) | 4.74 | - | 1.30 (1) | 28.6 | 0.01 | 0.12 | 63/1988 (3.2%) | 6 |
| P3c + P7 | OpenRouter | 10 | 34.3 (5-49) | 7.24 | 42.8 | 0.90 (1) | 28.5 | 0.01 | 0.20 | 65/2269 (2.9%) | 16 |

**Provider control.** Same model, two providers: score 33.3 vs 30.7,
ALE-first 0.09 vs 0.13, persisted 2.6% vs 1.8%, latency 37 vs 57, deaths
0.7 vs 1.2. Every one of these gaps is inside the seed spread (score 14-49
on both), and the persisted gap between two baselines (0.8 points) is as
large as any mechanism effect on that channel. This is the noise floor for
10-seed haiku grids and it is now measured rather than assumed.

**P7 against §7.10.** (1) **Fails**: ALE-persisted 2.9%, equal to P3c and
inside the baseline-to-baseline spread. (2) Fails narrowly: total ALE per
probe 0.20 vs 0.12. (3) Fails: latency 16, not at or below 6; ALE-first
holds at 0.01. (4) Score holds (34.3 vs 34.7); tokens fail, +60%, and the
breakdown says why: output per run tripled (14k to 43k), the table made the
model verbose, and longer assistant turns compound into the prompt (15.7k
to 24.6k per step). The table block itself is about 150 tokens. (5) Rooms
28.5 (no P2-style anchoring, holds); deaths 0.9 per run with one on an
injected turn (guard leak, third occurrence of the same gap).

**Channel verdict, as pre-registered in §7.10.** ALE-persisted on haiku-4.5
has now been attacked by evidence gathering (P3c), a revision prompt (P6)
and state externalization (P7), stacked, with ten seeds each and no
censoring by death, and it sits between 1.8% and 3.2% of contradiction
events in all six conditions (60 runs), with the two baselines spanning
that range by themselves. It is declared not harness-fixable by any of the
three mechanism families this project built, and the remaining hypothesis
is that it is model-limited: the RQ3 cross-model comparison (haiku vs sonnet
vs a current open-weight model on the same grid) is the test, and the
RQ3 prediction in CLAUDE.md §2 is that it persists there too. By contrast
ALE-first is cleanly harness-fixable (0.09 to 0.01) and correction latency
is harness-fixable down to the probe's resolution.

Spend 2026-12-07 on the OpenRouter key: $23.44 [verified, key delta 250 to
226.56], covering both grids, both probe runs and the resumed seed.
Figures: `scout/plots_out_tales/multiseed/cont_haiku.png` (four mechanism
conditions) and `provider_control_haiku.png`.
