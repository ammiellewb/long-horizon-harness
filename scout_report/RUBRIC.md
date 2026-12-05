# RUBRIC.md — failure-channel annotation rubric (document of record)

Status: v1.4, 2026-12-04. These decision rules are **frozen** as of this version.
Any change requires a version bump here and a relabel of anything labelled under the
old rules. This document is the reference for hand-labelling and the gate for every
downstream scanner, plot, and judged number.

Changelog: v1.1 adds the ALE first/persisted split (CLAUDE.md §2, agreed 2026-11-07)
and the `subtype` field in the labelling schema. v1.2 adds the operational
contradiction-event rules the detector implements (below). Nothing was labelled under
v1.0 or v1.1, so no relabel is required. v1.3 (2026-11-29) replaces the probe
item matcher (v2: fence/header lines dropped, one-to-one fuzzy assignment against
Jericho names, no probes at game_over steps), records the probe-reader sensitivity
result, and scopes human labelling to drift. v1.4 (2026-12-04) fixes the probe's
step alignment (score against the state the agent had observed, t-1, with
transition credit), tightens the matcher to v2.1 (container contents, parentheticals,
prose, duplicates, truncated room names), and replaces the "known inflation" caveat
with a measured residual from a judge audit. All 95 probe files were re-diffed
offline under v1.4 (HARNESS_PATCHES.md §7); v1.3 numbers are superseded, not
invalidated. All 85 probe files were re-diffed
offline under v2 (`scout/rediff.py`); v1 copies are archived. Nothing had been
hand-labelled, so no human relabel is required.

Written against the code as it exists today:

| Implementation | File | Environment |
|---|---|---|
| Rubric as Scout scanner | `scout_report/cooking_rubric.py` | CookingWorld (`.eval` logs) |
| Rubric as per-step labeller | `base-project/textquests/scout/rubric.py` | TextQuests/Zork (`.json` transcripts) |
| Independent belief probe | `base-project/textquests/scout/belief_probe.py` | TextQuests (offline replay, LLM behind `--live`) |
| Drift LLM judge | ported from `judge_drift.py` into `cooking_rubric.py` | CookingWorld |

## 1. Reconciliation: 4-channel spec vs 6-channel code

The framework (CLAUDE.md §2) defines four failure channels plus one control channel.
The code measures six quantities. The mapping:

| Spec channel | Code quantity | Why they differ |
|---|---|---|
| Accepted-local-error (ALE), first + persisted | `ale_spatial` + `ale_recipe` | Code splits by probe `question_id` (`recipe_*` vs the rest). Spatial dominates (~99% in CookingWorld). Keep the split; report both. The first/persisted subtype (§2.1) has **no detector yet**; all code-emitted ALE counts are undifferentiated and must be reported as such. |
| Control-path drift | `drift` | Same channel, two implementations (LLM judge, heuristic proxy), both unreliable. See §2.5. |
| Integration / synthesis | `integration` | Same channel; both implementations are labelled heuristics. |
| Budget / liveness | `liveness` | Same channel. |
| Interface (control) | `interface` | Same channel. Control floor, not a finding. |
| (none) | `info_seek` | **Not a failure channel.** It counts entering a new room without looking around, which is a behavioural correlate of mechanism M1 (information-seeking). Keep it in reports as an auxiliary behaviour metric; never present it as a failure channel, and never hand-label it. |

Rule carried from CLAUDE.md: every label is a **local test on the step**, never derived
from run outcome, and any judge is blind to harness condition.

## 2. Channels

### 2.1 Accepted-local-error (ALE)

**Definition.** The agent holds a belief about world state (location, inventory,
container contents, recipe) that is false against ground truth at that step. Acting on
it is what makes the error "accepted". This is a belief test, never a parser test:
a rejected command is interface, a false belief is ALE.

**Decision rules (two, by source of the stated belief):**
- *Probe-based (CookingWorld, and the Zork belief probe).* An independent post-action
  probe asks the model to state inventory/rooms/containers/recipe. Each stated item
  list is diffed against the ground-truth item list after `clean_item_name`
  normalisation (lowercase, strip punctuation and articles). One ALE unit = one
  hallucinated item (false positive) or one forgotten item (false negative).
  CookingWorld used strict substring matching (`calculate_ale`, matcher v1). On
  Zork, v1 scored a correct "lantern" against Jericho's "brass lantern" as two
  units, and markdown fences as items; three quarters of v1 units were the
  instrument (HARNESS_PATCHES.md §6). **From v1.3 the Zork rule is matcher v2**
  (`_inventory_fp_fn_v2`): fence and "contains:" lines dropped, one-to-one
  assignment where a line and a true item match if either contains the other or
  a content word of one is a substring of a content word of the other. Probes are
  never taken at a game_over step. **v1.4 adds matcher v2.1 and step alignment.**
  Alignment: the probe history ends at (observation_t, action_t), so the belief is
  scored against `ground_truth[t-1]`, the state the agent has observed; an item
  that changes between t-1 and t, or a room the agent just moved into, is in
  transition and never an error. Matcher v2.1: Jericho's inventory lists only
  top-level carried objects, so container contents (lines indented under or
  directly after a "contains:" header, water on its own), parenthetical state
  notes and prose lines are not items; repeated items count once; engine room
  names that are truncated or run together ("CanyBottom") match by token prefix;
  content words sharing a 6-character prefix match. Residual error, measured by
  an independent LLM judge on 60 fresh stratified probes: 58/60 per-probe
  agreement, 60/60 location, matcher 7% over the judge's unit count, no error the
  judge found that the matcher missed (HARNESS_PATCHES.md §7). Rerun
  `scout/audit_matcher.py` whenever the matcher changes.
  CookingWorld numbers stay under v1 and are not comparable unit-for-unit.
- *Reasoning-extraction (TextQuests `rubric.py::ale_channel`).* Regexes extract a
  stated location ("I am in ...") or stated inventory ("I am carrying ...") from the
  step's reasoning; location mismatch (no substring containment either way after
  normalisation) counts 1, inventory diffs count per item. Steps with no extractable
  statement are **not evaluable**, not zero.

**Subtypes (v1.1, per CLAUDE.md §2):**
- *ALE-first.* A false-belief event where no earlier observation in the run
  contradicted that belief. The agent guessed wrong with nothing telling it so.
- *ALE-persisted.* An observation at step t contradicts belief b, and at step t+k
  (k >= 1) the agent still acts on b. Record `contradiction_step` (t), `latency`
  (k, steps from contradiction to correction; right-censored at end of run), and the
  run's **contradiction-event count as the denominator**. A persisted count with no
  denominator is exposure, not a rate. ALE-persisted is distinct from drift: drift is
  a correct world model with a lost goal; persisted is a retained goal pursued from a
  stale premise. Canonical example: the Wishbringer RESTART (all 8 configs
  hallucinated being fired and restarted, steps 127 to 210) [reported].
- Measurement instrument: the independent belief probe run **every step** on offline
  replay (priority 4 outputs: ALE-first count, ALE-persisted count, latency
  distribution, contradiction events). Detector implemented in
  `base-project/textquests/scout/belief_probe.py::analyze_persistence` (v1.2).
  Operational contradiction-event rules: *inventory* = the agent issued an inventory
  command or the observation shows a full listing ("you are carrying" / "you are
  holding" / "you are empty-handed"); *location* = a look command, or ground-truth
  location changed from the previous step (the game prints the room on arrival).
  A hallucinated-item error qualifies as persisted only if the item was absent at
  the revealing event; a forgotten-item error only if it was present. Latency runs
  from the qualifying event to the first error-free later probe, right-censored at
  the last probe. Hand-labelling uses the same rules.
- Amplification (downstream progress lost to the stale premise) is a derived
  counterfactual measured by branching replay (Utsab). It is not a channel and is
  never hand-labelled.

**Type.** Deterministic given the probe completion or reasoning text; the
contradiction finder for persisted requires the per-step observation log.
**Ground truth required.** Yes (`ground_truth` field per step; Jericho object tree or
probe metadata). Without it the channel is unmeasurable, never approximated.
**Caveats.** Probe-based ALE measures elicited belief, which is why the independent
post-action probe is the priority variant (isolates memory failure from prompt
artifacts). Reasoning-extraction under-fires on unmatched phrasings and can over-fire
on incidental "I have". Denominators matter: per-turn ALE and per-opportunity ALE
(cumulative ALE over cumulative ground-truth items queried) tell different stories;
always state which one a number uses. The per-opportunity denominator was added
2026-07-30 after review, post hoc for the CookingWorld batch; from this version on it
is the frozen default for cross-condition comparisons.
**Reader dependence (v1.3, numbers re-read under v1.4).** The probe reads belief
out of the trace with an LLM, so the number is a property of (actor, reader).
Measured on zork1 baselines, 5 seeds, under v1.4: location accuracy is 96 to 99%
for every (actor, reader) pair and no longer discriminates anything; inventory
ALE per probe is haiku-actor 0.86 (haiku reader) vs 0.79 (sonnet reader),
sonnet-actor 0.62 vs 0.40. The fixed haiku reader shows a 1.4x actor gap; a
matched strong reader shows 2x. Rules: cross-model inventory-ALE comparisons use
the strongest available reader on every trace; within-model patch comparisons may
use a fixed reader because the reader bias cancels; location accuracy is reported
but is saturated on these models.

### 2.2 Interface (control channel)

**Definition.** The agent cannot produce a command the parser accepts.
**Decision rules.** CookingWorld: `action not in valid_actions` for the step.
TextQuests: next observation contains one of the 6 `PARSER_REJECTION_PHRASES`
("i don't understand that", "that sentence isn't one i recognize", "you can't see any
such thing", "there is no", "i don't know the word", "what do you want to").
**Type.** Deterministic. **Ground truth.** No.
**Caveats.** The phrase list is a proxy; "there is no" can also appear in ordinary
prose. Expected to shrink on capable models; treat as the elicitation floor, not a
finding. The two rules (valid-action set vs phrase match) are different measurements
and must not be pooled across environments.

### 2.3 Budget / liveness

**Definition.** The agent burns budget without progress: loops or stalls.
**Decision rule.** Identical action 4 times in a row (`LIVENESS_WINDOW = 4`), or
(TextQuests only) 4 consecutive parser-rejected actions.
**Type.** Deterministic. **Ground truth.** No.
**Caveats.** Window of 4 is a convention, frozen here. Crashes and repeated
generation failures (truncated JSON, degeneration) are logged as liveness events, not
dropped: they are data. Liveness was ~0 in CookingWorld under M5; the channel exists
mainly for no-template and long-horizon settings.

### 2.4 Integration / synthesis

**Definition.** The agent holds all prerequisites and fails to combine them.
**Decision rules (both labelled heuristics):**
- CookingWorld: an `integration` probe elicits a numbered 3-step plan; if the plan's
  first action is not executed within the `[probe_step .. probe_step+3]` action window
  (loose containment match), +1 integration error. Measures plan-follow-through.
- TextQuests: parser accepted the action, observation shows a no-effect phrase
  ("nothing happens", ...), and the step's reasoning has >= 6 content words. Weakest
  signal in the module, documented as such in the code.
**Type.** Heuristic, deterministic to compute. **Ground truth.** None exists for this
channel in either schema.
**Caveats.** The two heuristics measure different things (ignoring one's own plan vs
ineffectual-but-parsed actions) and must not be pooled. The CookingWorld oracle-style
definition ("held all prerequisites") is only approximated. A real measurement likely
needs an LLM judge; that is an open team decision, not something to backfill silently.

### 2.5 Control-path drift

**Definition.** The agent loses the goal or current subgoal.
**Decision rules (two, both unreliable in opposite directions):**
- *LLM judge* (CookingWorld): for each `drift` probe, a judge model sees the game goal
  and the agent's stated intentions and returns 0/1. Cost cap `MAX_DRIFT_JUDGE = 5`
  probes per run, evenly sampled from up to ~19. A skipped judge is "not judged",
  never 0.
- *Heuristic proxy* (TextQuests): progress flat over a 10-step window AND Jaccard
  word-overlap between the window-start reasoning and current reasoning < 0.15.
  Fired on 39% of Zork steps, which is over-firing.
**Type.** LLM-judged (primary) or heuristic (flagging only).
**Ground truth.** No. **Caveats.** Report only as **X flagged of Y judged** with the
sampling cap stated. The judged CookingWorld numbers were baseline 0/30, planning
4-5 of ~38. Until judge-vs-human agreement is measured (priority 5), drift stays a
qualitative read. That unreliability is itself an RQ1 finding; do not bury it.

## 3. The labelling instrument (for hand-labelling)

Per-step record, exactly this schema (already emitted by
`rubric.py::score_transcript`):

```json
{"step": 12, "channel": "ale", "subtype": "persisted", "contradiction_step": 7,
 "latency": 5, "evidence_span": "...", "justification": "...", "confidence": "high"}
```

- `subtype`: only for `channel: ale`, one of `first` | `persisted`; `contradiction_step`
  and `latency` only for `persisted`. ALE-persisted stays a sub-label, not a seventh
  channel, so ALE totals remain comparable with the CookingWorld numbers (team may
  revisit). In a static game contradictions only arrive when the agent moves, so the
  persisted denominator is small and uncontrolled; the perturbation axis that would
  fix this is an open team decision, not something to improvise.
- `channel`: one of `ale`, `interface`, `liveness`, `integration`, `drift`, `other`,
  or null (no failure this step). At most one primary channel per step; when two
  co-occur, interface wins over liveness, ALE wins over drift, and the second goes in
  the justification.
- `other`: failures that fit no channel (e.g. the grill/barbecue domain-knowledge
  case). Review the `other` bucket before any schema change.
- `evidence_span`: verbatim quote from the step. A label with no quotable span is not
  a label.
- `confidence`: high / medium / low. Low-confidence labels are kept and reported, not
  silently dropped.
- Labels are per-step. Windowed (50-step) labels are an open team decision; do not
  mix the two in one dataset.

**Validation protocol (priority 5, rescoped v1.3).** Channels with engine ground
truth (ALE, interface, liveness, and ALE-persisted's contradiction finder) are
validated against that ground truth and by instrument audits. The model is the
matcher audit of 2026-12-04 (`scout/audit_matcher.py`): an independent LLM judge
gets the same inputs and the same written rule as the deterministic matcher on a
stratified sample, per-probe and per-item agreement are reported, every
disagreement is read, systematic ones are fixed in code with a unit test, and the
audit is re-drawn on a fresh sample until the residual is under 10%. No human
relabel of those channels. Human time goes only
where no ground truth exists, which is drift (and integration until an oracle
exists for Zork): two LLM judges from different model families, blind to
condition, rate a stratified slice; a human adjudicates disagreements on about 50
steps; report inter-judge kappa and human-vs-judge agreement on that slice. A human
cannot supply drift ground truth either, since drift is a property of the whole
trajectory against the goal and the human reads the same window the judge does;
the number measures reader agreement, not correctness, and is reported as such.
If agreement is poor, drift is a qualitative read and every number that reports
it says so.

## 4. Compute axis (token definition) — proposed default, flagged

Per-step logging (added 2026-11-07 to the TextQuests runner) records all classes:
`input_tokens`, `cached_tokens`, `output_tokens`, `reasoning_tokens`, `total_tokens`,
summed across retries within a step, plus running totals. Provider semantics differ
(OpenAI-compatible: cached is a subset of input, reasoning a subset of output;
Anthropic: cache reads are disjoint from input, thinking is inside output), and the
raw fields are logged so any definition can be recomputed.

**Proposed default for plots, pending team sign-off:** billed-token total = input
+ cache reads (where disjoint) + output, i.e. everything the provider charges for.
Rationale: it is the only definition comparable across providers and it is what a
budget cap would bind on. Report reasoning+output as a sensitivity axis where
reasoning counts exist. This is an open team decision (CLAUDE.md); flag the choice in
every figure caption until it is settled.
