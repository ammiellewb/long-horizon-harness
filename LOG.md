# LOG.md — session log (newest entry last)

## 2026-11-07 — priorities 1-3 implemented (agent session)

**Done**

1. **Per-step token logging (priority 1).**
   - `base-project/textquests/src/llm_agents.py`: `TokenUsage` gains `reasoning_tokens`
     (OpenAI-compatible `completion_tokens_details.reasoning_tokens`; Anthropic reports
     thinking inside `output_tokens`, stays 0). Provider semantics documented on the class.
   - `base-project/textquests/play_textquests.py`: each step's log dict now carries
     `token_usage` (all classes, summed across retries) and `cumulative_token_usage`.
   - `base-project/textquests/scout/convert.py`: surfaces `step_token_usage` list in
     transcript metadata when present.
   - Verified: unit test on sum/max utils, plus live 3-step run (below).
   - NOT done: Sam's CookingWorld harness (`step_log` in `harness_orchestrator`).
     That is a framework change owned by Sam; flagged, not touched.

2. **RUBRIC.md (priority 2).** `scout_report/RUBRIC.md` v1.0, frozen. Per channel:
   definition, exact decision rule, type, ground-truth requirement, caveats.
   Reconciles 4-channel spec with 6-channel code: `info_seek` is declared an auxiliary
   M1 behaviour metric, not a failure channel; ALE split spatial/recipe kept.
   Labelling schema `{step, channel, evidence_span, justification, confidence}` with
   `other` bucket and tie-break rules. §4 proposes the compute-axis token definition
   (billed total = input + disjoint cache reads + output) — flagged, needs team sign-off.

3. **TALES-side baseline runner (priority 3).** `base-project/textquests/play_tales.py`:
   raw ReAct (no clues, no restore affordance), stock jericho-suite ROMs in
   `data/tales-roms/` (zork1.z5 MD5 b732a93a…, wishbringer.z3 MD5 87ed53d8…, both
   `is_fully_supported=True` [verified]), `ground_truth` (location/inventory/score/moves)
   logged every step from the Jericho object tree, per-step token logging, multi-seed CLI,
   checkpoint-every-10-steps atomic saves, deterministic replay resume. Output schema
   ingests through `scout/convert.py` unchanged (seed-qualified transcript ids added).
   This implements the dual-wrapper route and dissolves the instrumented-ROM
   ground-truth blocker for baseline collection.

**Verification (reproducible commands)**

```
cd base-project/textquests
/opt/anaconda3/bin/python play_tales.py --model or-gpt-oss-120b --game_name zork1 \
    --seeds 0 --max_steps 3 --run_id tales_smoke
../../.venv-inspect/bin/python scout/convert.py --results results/tales_smoke --db <tmp>
```
Smoke run (3 steps, [verified]): ground truth tracks state ('take leaflet' → inventory
['leaflet']); per-step tokens e.g. step 0 = {input 284, output 140, cached 0, reasoning 76};
cumulative 1467 total. Converter inserts `tales_smoke__or-gpt-oss-120b__zork1_seed0`.
Smoke cost < $0.01. OpenRouter key in `.env` replaced this week; valid to 2027-01-11,
$50 limit, $0 spent at check time [verified].

**Proposed collection run grid (NOT executed — needs budget + scope sign-off)**

Anchor [verified]: existing 500-step Zork run (gpt-oss-120b) = 13.24M total tokens
(13.09M input / 0.33M cached / 0.15M output). Estimates below scale from that anchor
and public price sheets [unverified]:

| Model | $/run (500 steps) | 2 games × 5 seeds |
|---|---|---|
| or-gpt-oss-120b | ~$1.5 | ~$15 |
| claude-haiku-3-5 | ~$3-8 | ~$30-80 |
| claude-sonnet-4-0 | ~$10-30 | ~$100-300 |
| **Total (3 models, 30 runs)** | | **~$150-400** |

Options to cut cost: max_steps 300 (gpt-oss degenerates past ~300 anyway) roughly
halves it; drop sonnet to 3 seeds first and expand where variance is high.
Decision needed from team: model set, seeds, max_steps, budget. Do not launch before
that sign-off.

**Blocked / flagged**
- CookingWorld per-step tokens: Sam's framework, his call on the `step_log` change.
- Collection scope: team decision (grid above).
- Token-definition default: proposed in RUBRIC.md §4, needs sign-off before Plot A/B
  captions use it.

**Next session should**: get sign-off on grid + token definition, launch collection,
then port the belief probe run over the new transcripts (priority 4) and draw Coz's
two plots on real tokens from `step_token_usage`.

## 2026-11-07 (later) — live pricing correction + $50 plan

Live OpenRouter prices pulled via API [verified 2026-11-07]: gpt-oss-120b $0.023/M in,
$0.085/M out; flash-lite $0.10/$0.40; haiku-4.5 $1/$5 (cache read $0.10); sonnet-4.5
$3/$15 (cache read $0.30). This corrects the earlier [unverified] grid estimate:
gpt-oss-120b is ~$0.31/run at 500 steps, not ~$1.5. Scaling: input ~quadratic in steps
(context grows linearly), output ~linear; anchor is the verified 13.09M-in/0.152M-out
Zork run.

Caveats: Wishbringer per-run tokens assumed similar to Zork [unverified]. Claude via
OpenRouter gets NO prompt caching from our OpenAI-compatible client (no cache_control
sent); Claude costs below are uncached. Caching via direct Anthropic API (AnthropicAgent
already does it) cuts sonnet to ~$10/run, haiku to ~$2-3/run, but spends the Anthropic
key, not the OpenRouter key.

Plan that fits the $50 OpenRouter cap (committed ~$35, ~$15 headroom for retries,
degeneration, drift judge, belief-probe pilot): see session summary / message to
research manager. Not launched; awaiting scope sign-off.

## 2026-11-07 (later still) — alignment check vs new plan doc + updated CLAUDE.md

**Checked** the eval-science directions doc and the 2026-11-07 CLAUDE.md revision
(ALE first/persisted split, revised priorities) against this session's work.

**Verified from repos (upgrading two [reported] claims):**
- Utsab's harness per-step tokens: `experiments/logger.py` schema has `steps[].tokens`
  (judge-inclusive total) + `judge_tokens`. No class split; `prompt_tokens` is used
  transiently for truncation, not persisted [verified]. So priority 1 "port and
  reconcile" resolves to: our class-split logging stands; comparisons with his runs
  need a mapping (his tokens ≈ our total + judge spend).
- Anthropic key in repo-root `.env` is valid (HTTP 200) [verified]. `llm_agents.py`
  now also loads the root .env (never overriding local/shell).

**Alignment fixes made:**
- RUBRIC.md bumped to v1.1: ALE-first/ALE-persisted subtypes with decision rules,
  latency + contradiction-event denominator, probe-every-step instrument note,
  amplification excluded from channels, `subtype` added to the labelling schema.
  Nothing was labelled under v1.0, so no relabel.
- `model_configs.yaml`: added claude-haiku-4-5 / claude-sonnet-4-5 (direct Anthropic,
  thinking off for baseline parity).
- Stale-status notes: plan doc says ground truth and RUBRIC are still missing; both
  were closed earlier today (doc was written from Drive docs, predates this session).

**Still misaligned / not built (next):** ALE-persisted detector + probe outputs
(priority 4; coordinate ownership with Utsab before building), hand-labelled slice,
Coz plots on real tokens.

**Collection grid v2 (aligned with new plan; NOT launched, needs sign-off):**
300-step cap (gpt-oss degenerates past ~300 [reported]; cap is a team call):

| Model (route) | Games x seeds | Est. cost |
|---|---|---|
| gpt-oss-120b (OpenRouter) | 2 x 10 | ~$2.50 |
| gemini-2.5-flash-lite (OpenRouter) | 2 x 5 | ~$6 |
| claude-haiku-4-5 (Anthropic, cached) | 2 x 10 | ~$30 |
| claude-sonnet-4-5 (Anthropic, cached) | 2 x 5 | ~$44 |

OpenRouter ~$9 of $50; Anthropic ~$75 against BlueDot remaining $1,279 [reported].
All Claude estimates [unverified], scaled from the verified 13.09M/0.152M anchor with
~0.36 quadratic input scaling to 300 steps and cache-read discounting.
Grid serves: 4 models (predictor RQ4 needs 4+), 10 seeds on two models
(decorrelation RQ5 needs 10+ on a pair), ground truth every step (hazard model,
ALE-persisted), per-step class-split tokens (compute axis).

## 2026-11-07 (evening) — remaining fixes implemented, collection launched

**Fixes implemented (user authorized not waiting on team):**
- ALE-persisted detector (priority 4): `belief_probe.py::analyze_persistence` +
  `find_contradiction_events`. Outputs ale_first, ale_persisted, latency distribution
  (with censoring), contradiction-event denominators. Self-test passes (synthetic:
  hallucinated rope after an inventory listing -> persisted/censored, latency 2;
  forgotten bread with no prior reveal -> first/resolved). CLI: `--persistence`.
  Operational rules documented in RUBRIC.md v1.2. Flag for Utsab: this sits near his
  runtime detector; reconcile definitions at next sync (built per Ammielle's call).
- Coz plots on real tokens: `scout/plots.py` now reads per-step `token_usage`
  directly when present (provider-aware billed total), falls back to the documented
  text-length proxy, and the figure footnote states measured vs proxy vs mixed.
  Verified on the smoke transcript.
- Key routing: Claude via Anthropic API. `AnthropicAgent` takes `api_key_env`;
  haiku-4-5 config points at `BLUEDOT_ANTHROPIC_API_KEY` (key not yet on disk),
  sonnet-4-5 uses the personal `ANTHROPIC_API_KEY` (root .env). Removed a placeholder
  ANTHROPIC_API_KEY in textquests/.env that was shadowing the real key (bug).
  Added `or-gemini-2.5-flash-lite` config (OpenRouter route).
- Pre-flights [verified]: sonnet-4-5 and or-gemini-2.5-flash-lite 2-step runs OK.

**Collection LAUNCHED** (grid v2, user go): screen session `tales`
(tmux unavailable: brew blocked by untrusted osrf/simulation tap, user decision),
run_id `tales_baseline_20261107`, 300 steps, zork1+wishbringer:
- gpt-oss-120b seeds 0-9 (OpenRouter), flash-lite seeds 0-4 (OpenRouter),
  sonnet-4-5 seeds 0-4 (personal Anthropic key, thinking off).
- haiku-4-5 seeds 0-9 STAGED in window `haiku-STAGED`, waiting on
  BLUEDOT_ANTHROPIC_API_KEY in root .env.
Logs: `base-project/textquests/logs/tales_baseline_20261107_*.log`. Attach:
`screen -r tales` (Ctrl-a n / Ctrl-a " to switch windows). Resume after any crash:
re-run the same command, runner resumes from checkpointed JSON.
Est. spend: ~$9 OpenRouter, ~$44 sonnet [unverified]; verify against dashboards after.

## 2026-11-07 (21:48) — haiku rerouted to BlueDot OpenRouter key, launched

User clarified: "BlueDot key" = the OpenRouter key. Haiku-via-separate-Anthropic-key
is dead; `BLUEDOT_ANTHROPIC_API_KEY` wiring stays unused (harmless default).
Uncached haiku would cost ~$104 for 20 runs and blow the $50 cap, so:
- `OpenRouterAgent` now sends an Anthropic `cache_control` breakpoint on the last
  message for anthropic/* models. Verified live [verified]: second long-prompt call
  reported cached_tokens 7709/7724. Short prompts show 0 cached (below Anthropic's
  min cacheable length), expected.
- New config `or-claude-haiku-4-5` (openrouter/anthropic/claude-haiku-4.5).
- Launched in screen window `haiku`: 2 games x seeds 0-9, 300 steps, concurrency 3.
  Est. ~$30 cached [unverified].
Budget at launch [verified]: OpenRouter spent $0.83, remaining $49.17 of $50.
Watch spend mid-run via the auth/key endpoint; haiku is the run to kill first if the
cap gets tight (gpt-oss + flash-lite are ~$9 total).

## 2026-11-07 (22:07) — repo reorganized mid-collection; runs migrated to tmux

- User reorganized the repo while collection ran: `base-project/` went to Trash,
  `textquests/` now lives at the REPO ROOT (new canonical path), `long-horizon-fork/`
  added. The in-flight run data existed only in the Trash copy for ~10 min.
- Restored into `textquests/`: results (checkpoints current to the kill), logs,
  re-downloaded ROMs (MD5s match previous [verified]), recreated `.env` (OpenRouter
  key), re-applied the two patches the reorganization's snapshot predated
  (OpenRouter cache_control, or-claude-haiku-4-5 config). Trash copies untouched
  as backup ("base-project" + "base-project 21-59-16-224").
- tmux (3.8, installed via conda-forge after brew was blocked by an untrusted tap)
  session `tales` now runs all four windows + caffeinate; screen is retired.
  All runs resumed from checkpoints [verified: "Resumed at step" lines; several zork
  runs already at the 300 cap, e.g. sonnet zork1_seed0 finished score 64].
- Watchdog restarted with new paths (2-min cadence, kills haiku if OpenRouter
  remaining < $4, exits when all runners finish).
- Any older path `base-project/textquests/...` in this log is historical.

## 2026-11-08 (02:30) — collection complete: 60/60 runs, verified, ingested

**Grid v2 finished** (run_id `tales_baseline_20261107`, 300-step cap, no clues,
ground truth every step). One machine-sleep casualty overnight (lid closed beat
caffeinate; user reopened it) and one failed run (gpt-oss zork1 seed7: step-0
timeouts during the reorganization window, saved empty). Seed7 rerun 02:28, died
to the troll at step 22 (score 25), legitimate. Final tally 60/60 finished.

Scores, mean (min-max) over seeds [verified, recomputed from raw JSON]:
- zork1 (max 350): sonnet-4-5 53.0 (30-64, n=5), haiku-4-5 38.8 (29-49, n=10),
  gpt-oss-120b 18.5 (0-45, n=10), flash-lite 12.0 (0-40, n=5).
- wishbringer (max 100): sonnet 13.4 (13-14), haiku 11.7 (6-13),
  gpt-oss 6.1 (6-7), flash-lite 4.8 (0-6).
- Clean capability ordering on zork1; wishbringer compresses everything under 14
  (the "poodle wall"). All 15 Claude wishbringer runs hit game_over around score
  13; flash-lite never triggers game_over on either game (runs the full 300).
- Seed spread is large (gpt-oss zork1 0-45 across 10 seeds): RQ5-relevant.

Spend [verified]: OpenRouter $12.42 of $50 (remaining $37.58; haiku+gpt-oss+
flash-lite incl. pre-flights). Sonnet on personal Anthropic key: logged tokens
0.24M input / 22.77M cache reads / 0.11M output, ~ $9.2 at public pricing
[unverified, check console]. Both far under the pre-run estimates ($30 haiku,
$44 sonnet) because runs ended early on game_over and caching held.

Bug found+fixed: a resumed process resets the agent token accumulator, so
top-level `all_token_usage` undercounted on the 21 resumed runs. Per-step
`token_usage` logs were correct throughout. `play_tales.py::save` now derives
the top-level total from the per-step logs; all 60 result files repaired in
place the same way [verified: top-level == sum(per-step) for 60/60].
Second fix: `plots.py` detected direct-Anthropic billing by the wrong field
(top-level model key, not `model_config.model`), dropping cache reads from
sonnet's token axis; fixed, plots regenerated.

Artifacts:
- Scout DB: `textquests/scout/db_tales_baseline` (60 transcripts, seed-qualified
  ids, per-step token_usage in metadata).
- Measured-token Coz plots (seed-0 per model, both games):
  `textquests/scout/plots_out_tales/{zork1,wishbringer}/`. Axis footnote says
  "measured". Sonnet zork1 reaches 64 at ~4.4M billed tokens; haiku needs a
  similar budget for 39.
- Contradiction-event denominators (deterministic part of priority 4, no LLM
  spend) [verified]: 49-135 events/run on zork1, 49-83 on wishbringer for
  Claude models; location events dominate ~10:1; inventory events are rare
  (1-49/run), confirming the small-denominator concern in CLAUDE.md §2.

Next session: (1) belief-probe replay with `--persistence` over the new
transcripts — needs LLM probe spend, scope it first (~60 runs x ~25 probes);
(2) multi-seed aggregate plots (current plots are seed-0 exemplars);
(3) hand-label slice (priority 5) now that RUBRIC v1.2 + transcripts exist.
Blocked/flagged: token-definition sign-off (RUBRIC §4), ALE-persisted
reconciliation with Utsab, BlueDot GPU narrative angle for Robert.

## 2026-11-10 — LLM belief-probe replay over grid v2 (priority 4), scoped + launched

User go: probe all 60 no-harness transcripts deterministically + LLM, then derive
harness patch recommendations from the failure profile.

Planned spend (written before any call, per CLAUDE.md §7.3):
- Probe model: haiku-4.5 via OpenRouter (BlueDot key). Cadence: every 5th step
  plus final step = 2,432 probe steps x 2 calls (inventory + location).
- Cost basis [verified, from logged per-step prompt sizes]: ~137M tokens resent.
  Estimate ~$20 with Anthropic prefix caching working, ~$137 if caching fails,
  so caching is verified live on one short transcript before fan-out, and
  `probe_batch.py` enforces a budget floor (stops starting transcripts when
  OpenRouter limit_remaining < $10). Remaining before launch: $37.58 [verified].
- Cache fix required first: single cache_control breakpoint on the final message
  never matches sibling probe requests (boundary buried in the unique question).
  `OpenRouterAgent._preprocess_messages` now marks the last TWO messages, putting
  a reusable boundary at the end of the shared history prefix.
New: `scout/probe_batch.py` (resumable per-step saves, per-run persistence rollup
via analyze_persistence, budget floor, --live gate).

## 2026-11-10 (19:30) — probe replay complete; failure profile + patch proposal

Probe batch finished: 60/60 transcripts, 2,446 probe steps x 2 calls, zero
budget-floor trips. Spend $11.26 [verified via key endpoint: $37.58 -> $26.32],
under the $20 estimate; 96% of resent tokens were cache reads after the
two-breakpoint fix. Cache lesson recorded: haiku-4.5 refuses cache writes below
~4k-token prompts (observed cache_write_tokens=0 at 3.3k, 6082 written at 6k
[verified]); early-run zeros were this, not a patch failure.

Outputs [verified, reproducible]:
- `results/probes_tales_baseline/` (per-run probes + persistence rollups),
- `scout/probe_report_tales_baseline.json` + `scout/probe_report.py` (table),
- `scout/deterministic_channels_tales_baseline.json` (rubric scanners, all 60),
- `scout_report/HARNESS_PATCHES.md` (DRAFT: profile, ranked patches P1-P5 with
  pre-registered channel predictions, grid + cost for sign-off).

Headline numbers [verified]: ALE-first 0.10-0.36 units/probe in every condition;
ALE-persisted present everywhere, 2.0-12.3% of contradiction events, median
correction latency 30-94 steps; interface inverse to capability (sonnet 1.0% ->
gpt-oss 12.5% of steps); liveness is flash-lite-on-zork only (23.4%). Drift
heuristic still over-fires; qualitative only.

Flagged for team (not executed):
- Probe-reader confound: haiku probed all conditions; cross-model ALE levels
  measure trace recoverability by a fixed reader. Proposed sensitivity slice
  with probe model = acting model before any cross-model figure.
- Patch grid (P1 sliding window, P2 state scratchpad, P3 enforced info-seek,
  P4 loop breaker, P5 interface floor) needs sign-off + budget: all-five ~$25-30
  vs $26.32 remaining. Recommend staging P1-P3 or landing the budget increase.
- M2b compaction vs P1 window is the clean M2 ablation if budget allows.

Next session: multi-seed aggregate plots; sensitivity slice if approved;
hand-label slice (priority 5) can start now that probes + rubric exist.

## 2026-11-10 (19:50) — P1-P3 implemented; patch grid launched (user go, P4/P5 dropped)

User decision: implement P1-P3 only; P4/P5 dropped as weak-model compensation
("i dont want to optimize/overcompensate for worse models"), consistent with C1.

Implementation (play_tales.py, offline-tested + 6-step live smoke incl. resume):
- P1 `--window K`: agent sees system + opening pair + last K steps; result
  `history` stays full; per-step `window_start` logged for eviction analysis.
- P2 `--scratchpad`: harness block from past observation text only (room trail,
  working transitions, last inventory listing), appended to the live user
  message only (cache-friendly, history unpolluted); shown text logged per step.
  Fold is resume-deterministic; pairing bug (obs precedes action in normal
  entries, follows it in injected ones) caught by test and fixed.
- P3 `--info_seek_every N`: harness executes real `inventory`+`look` engine
  moves, logged as `harness_injected` entries WITH ground truth (so the
  contradiction detector counts them: controlled denominator), results folded
  into the next user message, never faked as assistant turns.
- Result schema: top-level `harness` + `agent_steps`; convert.py carries both.

Grid (before spend, per §7.3): or-claude-haiku-4-5, zork1, seeds 0-4,
300 agent steps, three run_ids:
  tales_p1_window40_20261110 (--window 40), tales_p2_scratchpad_20261110,
  tales_p3_infoseek10_20261110 (--info_seek_every 10).
Cost [unverified, scaled from baseline actuals]: P1 ~$9 (window slides, so the
prefix cache misses by design; ~6k uncached tokens/step), P2 ~$3, P3 ~$4;
collection ~$16, probe replay after ~$5. OpenRouter remaining $26.29; watchdog
floor $4. Baseline comparison set: the 10 haiku zork runs from grid v2.
Flagged, user to decide: same three conditions on sonnet-4-5 (personal
Anthropic key, ~$25-30 est) as the real C1 frontier-relevance check.
Pre-registered predictions are in HARNESS_PATCHES.md §2 (P1: persisted up/
censoring up when the contradiction is evicted; P2: ALE-first down; P3:
latency down, persisted rate per event down).

## 2026-11-12 — P1-P3 grids + probe replay complete; verdicts written

Collection: 15/15 runs finished (P2 seeds 3-4 trailed; one P2 run ended at step
298 on connection errors, logged as liveness-adjacent, not dropped). Probe
replay 15/15 (same haiku reader, cadence 5). Spend [verified via key endpoint]:
collection ~$14.1, probes ~$4.6, OpenRouter remaining $7.49 of $50.

Verdicts vs pre-registered predictions (HARNESS_PATCHES.md §4 has the table;
`scout/patch_verdicts.py` + `scout/patch_verdicts.json` reproduce it):
- P1 window40: score parity at 4.3x fewer tokens (0.64M vs 2.72M/run). ALE
  units/probe flat (5.11 vs 5.45); persisted rate up (6.6% vs 3.4%) but
  eviction explains only 3/26 checkable cases, so the predicted eviction
  mechanism mostly did NOT fire at K=40. Follow-up: K sweep (cheap).
- P2 scratchpad: FAILED as implemented. Onset down (ALE-first eps 0.27 vs
  0.36/probe) as predicted, but total ALE units/probe UP (7.58 vs 5.45; fewer,
  longer-lived errors, latency med 99) and score down 14 pts; 3/5 seeds'
  room coverage collapsed (14-15 rooms vs 32-35): the walked-corridor map
  anchors navigation. Reported as failed per the §2 discipline; variants
  (inventory-only pad, unexplored-exit tracking) are future pre-registrations.
- P3 infoseek10: strongest project result so far. Total ALE units/probe ~5x
  down (1.07 vs 5.45), holds on non-adjacent probe steps (1.14), score and
  tokens unchanged. Persisted-rate rise is denominator reclassification
  (138 vs 108 contradiction events/run), flagged in the doc.
Caveats everywhere: n=5, haiku+zork1 only, fixed probe reader.

Artifacts: results/tales_p{1,2,3}_*/, results/probes_tales_p*/,
scout/db_tales_patches (15 transcripts), scout/patch_verdicts.{py,json},
HARNESS_PATCHES.md §4.
Open to user/team: sonnet C1 replication (personal key, ~$25-30); P1 K sweep;
P2 variant redesign; budget top-up (remaining $7.49 cannot fund another grid).

## 2026-11-29 — sonnet C1 replication of P1/P3 launched (user go, personal key)

17 days idle since 2026-11-12. User decision: run P1 (window 40) and P3
(info-seek every 10) on claude-sonnet-4-5, zork1, seeds 0-4, 300 agent steps,
personal ANTHROPIC_API_KEY (root .env), thinking off, same flags as the haiku
grid. Baseline comparison set: the 5 sonnet zork1 runs from grid v2.
Pre-flights [verified]: sonnet + --info_seek_every 1 (2 steps, injected
inventory/look logged with ground truth) and sonnet + --window 1 (3 steps) both
OK, results/preflight_patches/preflight_sonnet_p{1,3}/.

Grid (before spend, per §7.3), two run_ids under results/:
  tales_p1_window40_sonnet_20261129   (--window 40)
  tales_p3_infoseek10_sonnet_20261129 (--info_seek_every 10)
Cost estimate [unverified, public sonnet-4-5 pricing $3/$0.30/$15 per M for
input/cache-read/output, scaled from sonnet baseline actuals of ~28k uncached,
~3.4M cache reads, ~13k output per zork1 run]: P3 ~$1.3/run -> ~$7; P1 slides
the window so the prefix cache misses by design (haiku P1: 630k uncached vs
9k cached per run), ~1.0M uncached/run at sonnet length -> ~$3.3/run -> ~$17.
Total ~$24, inside the ~$25-30 the user scoped. Probe replay afterwards
(haiku reader, cadence 5, 10 transcripts) ~$4: OpenRouter has $7.49, or route
the same haiku-4.5 reader through the Anthropic key; decide at probe time.
Pre-registered predictions unchanged from HARNESS_PATCHES.md §2; the C1
question is whether P3's ~5x total-ALE drop on haiku survives on sonnet.
Launched 17:23 in tmux session `sonnet` (windows p3, p1; caffeinate on p3),
max_concurrent 5 per window, logs/tales_p{1,3}_*_sonnet_20261129.log. Resume
after any crash: re-run the same command, runner resumes from checkpoints.

Also this session: README.md gained a "Reference papers" index (the brief said
PDFs were indexed there; they were not). Added arXiv 2611.28298 (Zhang,
Chakraborty, Khattab, "Language model harnesses can be Compositional
Generalizers", Nov 2026) at user request: component ablation ladder with full
token accounting but fixed turn caps rather than matched compute; no belief
ground truth or typed channels. Corroborates the thesis, not a per-channel
sub-claim. The two PDFs downloaded 2026-11-10 (2604.25850 coding-agent harness
evolution; Weng's harness-engineering post) are indexed as not yet extracted.

## 2026-11-29 (17:45) — sonnet C1 replication complete; verdicts in HARNESS_PATCHES.md §5

Collection 10/10 (P1 all 300 steps except seed 0 game_over at 119; P3 seeds
0/3/4 game_over at 91/23/45). Probe replay 10/10 with the haiku reader via a
new `--direct` route in `scout/probe_batch.py` (Anthropic SDK, extra cache
breakpoint on the last history message; 96% of resent tokens were cache
reads [verified from TOTAL lines]). Spend [unverified, public pricing]:
collection $17.8, probes $1.8, total ~$19.7 personal key.

`scout/patch_verdicts.py` now takes --model-dir / --patch-tag and adds cache
reads back into the billed-token column for direct-Anthropic runs (OpenRouter
counts them inside input_tokens). Haiku verdicts regenerate byte-identical
to scout/patch_verdicts.json [verified]. Sonnet verdicts in
scout/patch_verdicts_sonnet.json. Transcripts ingested to
scout/db_tales_patches_sonnet (10).

Verdicts [verified]: P3 total ALE/probe 3.72 -> 2.59 (1.4x; haiku 5x),
latency median 30 -> 13; P3 killed the agent on its own injected `inventory`
turn mid-combat in seed 3 (also true of haiku P3 seed 3, missed on Nov 12);
3/5 P3 runs game_over early, surviving seeds scored 68 and 74. P1 tokens 3.7x
down, score -10 (parity on haiku), persisted rate down not up, eviction in
11/44 persisted episodes. Full write-up in HARNESS_PATCHES.md §5.

Flagged, not executed: P3 variant (combat-aware injection or engine-side
read, which reclassifies it as M3) needs pre-registration; P1 K sweep;
whether the P1 score loss is drift (qualitative read of 2 seeds would do).
Next session: hand-label slice prep (sampler + blinded sheet + agreement
script, no spend), multi-seed plots, probe-reader sensitivity slice.
tmux session `sonnet` can be killed; both windows are idle.

## 2026-11-29 (18:10) — probe-reader sensitivity slice launched (user go)

Grid (before spend): re-probe with reader = claude-sonnet-4-5 (direct route,
cadence 5) on (a) the 5 sonnet zork1 baseline runs (self-read) and (b) haiku
zork1 baseline seeds 0-4 (same strong reader across acting models). Outputs
results/probes_sens_sonnetreader_20261129/{claude-sonnet-4-5,or-claude-haiku-4-5}.
Comparison target: the existing haiku-reader probes of the same runs. Cost
[unverified]: ~$6 + ~$4 at sonnet pricing assuming the ~96% cache-read rate
seen on today's direct probes. Question answered: how much of the cross-model
ALE gap is the reader rather than the actor.

## 2026-11-29 (19:30) — probe matcher v2, reader sensitivity, multi-seed plots

User pushback on the 12-16h hand-label estimate was right: channels with engine
ground truth need an instrument audit, not a human relabel. The audit found
the instrument: over all 85 probe files, 1,737 ALE units were markdown fences
and most of the rest were Jericho-name vs prose mismatches ("lantern" vs
"brass lantern" = 2 units). Plus 44 probes at game_over steps diffed against a
dead agent's empty inventory. Matcher v2 + game_over skip in belief_probe.py /
probe_batch.py; scout/rediff.py re-diffed all 85 files offline (v1 archived in
results/probes_v1_archive/). Units 12,319 -> 3,078 [verified]. 30 random
cases eyeballed, no false matches; containment FPs remain by design.
Self-test and v2 unit checks pass.

Verdicts re-read (HARNESS_PATCHES.md §6, patch_verdicts{,_sonnet}_v2.json):
every direction in §4/§5 survives, levels shrink: P3 3.3x on haiku (was 5x),
1.3x on sonnet (was 1.4x); P2 still worst; P1 flat. Reinterpretation, not
invalidation. RUBRIC.md bumped to v1.3 (matcher rule, reader-dependence rule,
validation protocol rescoped to drift-only human time).

Reader sensitivity slice [verified, ~$5 unverified spend]: 2x2 actor x reader
on zork1 baselines. Location accuracy reader-invariant (53/53, 65/64).
Inventory ALE: haiku reader doubles sonnet's error (1.00 vs 0.48); matched
sonnet reader gives haiku 1.22 vs sonnet 0.48. Fixed-haiku-reader cross-model
inventory numbers in CLAUDE.md Status are superseded; use location accuracy or
strongest reader.

scout/plots_multiseed.py: mean + min-max band over seeds on measured log-token
axis with n(alive) panel; four figures in scout/plots_out_tales/multiseed/
(baseline zork1 + wishbringer, haiku patches, sonnet patches). Plot B uses the
deterministic rubric scanners, not the probe. Palette validated (dataviz).

Spend today [unverified, public pricing]: sonnet grid $17.8, probes $1.8,
sensitivity ~$5, total ~$24.6 on the personal key. OpenRouter untouched ($7.49).
Still uncommitted: everything since Nov 7.
Next: pre-register combat-aware P3 variant; drift two-judge slice (gpt-oss or
gemini second judge, ~$3); P1 K sweep; commit.

## 2026-12-04, agent session

- User: group has stopped; project fully independent. Submodules are her clones and may be edited. CLAUDE.md §1, §6, Status and Open-decisions heading updated accordingly (team-level flags no longer block; agent proposes defaults and records them).
- Balances: OpenRouter $27.09 remaining (credits API, total_credits 1017.37, total_usage 990.28) [verified]; Anthropic personal key ~$40 remaining [reported by user].
- Committed and pushed everything since Nov 7. textquests fork: commit 171fdcf on `ammielle/tales-scout`, fast-forwarded to fork `main`; `.gitignore` now re-includes `results/` (smoke/preflight dirs stay ignored), 307 new files, secret scan clean. Main repo: this commit on `master`, pushed to origin.
- Nothing new computed. Next session: pre-register combat-aware P3 variant (grid + cost to log first), then run on haiku via OpenRouter.

## 2026-12-04, agent session (continued): instrument v3, judge audit, P3b pre-reg

- **Step alignment bug found and fixed** (belief_probe.py `diff_beliefs(..., gt_prev)`, rediff.py VERSION 6): probes were scored against post-action ground truth the reader had not seen. Location accuracy 0.62 -> 0.85 (anticipation credited); inventory ALE 0.87 -> 0.85 per probe [verified over 4,028 probes]. All 95 probe files re-diffed offline (v1 archive untouched). HARNESS_PATCHES.md §7.
- **Matcher v2.1** after a judge audit (scout/audit_matcher.py, claude-sonnet-5-5, four draws, ~$0.80 total on the personal key [verified from usage]). Final fresh-sample agreement 58/60 per probe, 60/60 location, residual matcher over-count 7% (59 vs 55 units). ALE units v1 13,165 -> v2 3,491 -> v3 2,673.
- Verdicts v3 (patch_verdicts_v3.json, _sonnet_v3.json): P3 ALE-first 0.09 -> 0.00 haiku, 0.08 -> 0.03 sonnet, latency 46 -> 6 and 29 -> 10. P2 "ALE up" does NOT survive; now "score -14, 3.6x tokens, no channel gain". P1 unchanged.
- claude-sonnet-4-5 retired from the direct Anthropic API 2026-11-30 [verified, 404]; still listed on OpenRouter. Sonnet grids cannot be extended on the direct key. Judge moved to sonnet-5-5.
- **P3b pre-registered** (HARNESS_PATCHES.md §7.1): `--info_seek_guard combat` in play_tales.py, text-only combat detection, deferred checks. Offline replay catches both fatal injections, defers 10%. Pre-flight preflight_patches/preflight_p3b OK (3 steps, 6 injections).
- Grid (before spend): or-claude-haiku-4-5, zork1, seeds 0-4, 300 steps, run_id tales_p3b_infoseek10_guard_20261204, --info_seek_every 10 --info_seek_guard combat. Cost: P3 haiku grid billed $2.06 [verified]; budget $2.40 + ~$2 probe replay. OpenRouter before launch $27.09.
- P3b DONE: $0.79 billed (OpenRouter 990.28 -> 991.07) [verified]. All 5 runs died; seed 3 died on an injected turn again (thief; "faint blue glow" not matched). Mean score 32.4. Prediction 1 failed on the pre-registered guard. HARNESS_PATCHES.md §7.3.
- P3c pre-registered (guard v2: any sword-glow phrasing + thief room text; offline 14% deferral, both P3 fatal injections and the P3b one caught). Grid before spend: or-claude-haiku-4-5, zork1, seeds 0-4, 300 steps, run_id tales_p3c_infoseek10_guard2_20261204, budget $2.40. P3b probe replay (haiku reader via OpenRouter, cadence 5, 5 transcripts) launched in parallel, ~$0.50.

## 2026-12-05, agent session: P3c done, verdicts, push

- P3c grid DONE (5 seeds; seed 3 cut at step 267 by 10 connection errors, resumed to 300 by replay). Probed (haiku reader, cadence 5). Zero deaths on injected turns; 3 deaths on agent turns; mean score 35.6; ALE-first 0.01/probe, total ALE 0.17/probe, persisted 15/484 (3.1%), latency med 10. HARNESS_PATCHES.md §7.4 with the two caveats (combat deaths dominate 5-seed score means on haiku; probe can copy the injected listing, so ALE-persisted is the clean P3 statistic).
- Spend: OpenRouter usage 991.07 -> 994.34 since P3b ($3.27: P3c grid ~$1.66, probes ~$1.4, P3b probe ~$0.2) [verified]. **The OpenRouter key has a $50 key limit with $3.49 remaining even though the account holds $23.03 in credits**; the probe watchdog reads the key limit. Raise the key limit in the OpenRouter dashboard before the next grid; no top-up needed for ~$23 of work.
- Plot: scout/plots_out_tales/multiseed/p3_variants_haiku.png. Verdicts: scout/patch_verdicts_v3.json now includes P3b/P3c.
- Next session: (a) decide whether to keep spending on haiku zork1 at all, given combat deaths dominate 5-seed means (options: 10 seeds per condition, or a death-free scoring window such as score at step 60, or wishbringer); (b) drift two-judge slice (~$3); (c) P1 K sweep; (d) write-up draft.
- CLAUDE.md repair: the 2026-12-04 Status rewrite had sliced on the first "## Open decisions" string (which is in the intro paragraph) and appended a duplicate of the whole file; commits e0efb3c, 35f7356, 6e04f36 and 4b33202 carry the corrupted file. Rebuilt from the duplicated copy (head through the new Status + the final Open-decisions block), verified one occurrence of every section header, Status 12 bullets.

## 2026-12-06, agent session: death-continuing scoring rule (option 1)

- User chose option 1 of the death-scoring options. Implemented `--continue_after_death` in play_tales.py (death = logged event, run continues through Zork's resurrection; stop on victory, permanent death, halt or cap). Offline replay of a dead run confirms the engine continues [verified]. Pre-flight preflight_patches/preflight_cont on claude-haiku-4-5-direct OK (2 agent steps, 4 injections, death flag plumbed).
- Model config `claude-haiku-4-5-direct` added (anthropic/claude-haiku-4-5-20251001, personal key) because the OpenRouter key cap ($3.49) blocks grids while the account holds $23.
- Grid (before spend, HARNESS_PATCHES.md §7.5): zork1, seeds 0-9, 300 steps, tales_baseline_cont_20261206 and tales_p3c_cont_20261206, both --continue_after_death, P3c with --info_seek_every 10 --info_seek_guard combat. Cost ~$10 runs + ~$5 probes on the Anthropic key (~$39 available).
- Draft message to the mentor asking for a raised OpenRouter key limit (~$100) was written for the user to send.
- Death-continuing grids DONE (20 runs, 19 reach 300 steps; P3c seed 3 permanent after 3 deaths). Probes relaunched once (direct reader needs the dated id anthropic/claude-haiku-4-5-20251001; the 404 attempt cost nothing). Verdicts in scout/patch_verdicts_cont.json, write-up HARNESS_PATCHES.md §7.6: baseline 33.3 vs P3c 34.7; deaths/run 0.70 vs 1.20, none on injected turns; ALE-first 0.09 -> 0.02; persisted/contradiction 2.6% vs 2.9% (NOT lower, so per pre-registration M1 moves ALE-first only); latency 37 -> 13. Spend ~$17 on the Anthropic key [estimated from token logs]; ~$22 left.
- Next session: re-run the deterministic scanners on the cont grids (prediction 5); drift two-judge slice; decide whether a belief-revision mechanism (explicit contradiction check) is the next pre-registered patch, since ALE-persisted is the channel M1 leaves untouched; write-up draft.
- Deterministic scanners on the cont grids (agent steps only, per 100 steps) [verified]: interface 2.6 vs 2.7, liveness 2.1 vs 0.5, heuristic ALE 6.2 vs 9.1, drift heuristic 59.9 vs 66.0 (baseline vs P3c). Interface flat as predicted; the drift heuristic remains unusable.
- P6 belief-revision prompt implemented (`--revision_check`), pre-registered HARNESS_PATCHES.md §7.7. Grid before spend: tales_p3c_p6_cont_20261206, 10 seeds, direct haiku, ~$9 incl. probes. Drift two-judge slice to follow (~$1.5 Anthropic + ~$0.2 OpenRouter).
- Drift two-judge slice DONE (scout/judge_drift_slice.py; 98 windows; sonnet-5-5 + gpt-oss-120b; $0.36 [verified]). Agreement 87%, kappa 0.42; 12 of 13 disagreements are sonnet=drift on maze wandering vs gpt-oss=exploring. Adjudication file for the user: scout/drift_adjudication_20261206.md (13 windows). Both judges: less drift under P3c (12->6, 5->2 of ~50). HARNESS_PATCHES.md §7.8.
- P6 grid DONE + probed (HARNESS_PATCHES.md §7.9): ALE-persisted 3.2% vs P3c 2.9% vs baseline 2.6% (prediction 1 FAILS: prompt-level revision does not move the channel); latency 13 -> 6 (at the cadence-5 floor); ALE-first 0.02 -> 0.01; score 29.8; CORRECTION used on 19% of checks; one injected-turn death via a parser-error gap in the guard window. Spend today ~$27 on the Anthropic key [estimated from token logs]; ~$12 left.
- Plot cont_haiku.png now has three conditions. All work committed and pushed.
- Next session: (a) the user's 13-window drift adjudication (scout/drift_adjudication_20261206.md); (b) pre-register M3 belief table (structural revision) vs P6 for ALE-persisted, needs the raised OpenRouter key or ~$9 Anthropic; (c) guard v3 (remember villain until room change); (d) write-up draft: the channel story is now complete enough for a first draft.

## 2026-12-07, agent session: new OpenRouter key, P7 belief table

- New OpenRouter key from the mentor in root .env ($250 limit, untouched; `/credits` 403s on it) [verified]. Copied into textquests/.env (the file the runners load); old key had $3.45 left. A .env.bak was created then deleted because `.env.*` is not gitignored.
- P7 belief table implemented (`--belief_table`, class BeliefTable, shares the scratchpad slot with P2); offline fold over a real run matches engine inventory at step 119 [verified]; pre-flight preflight_patches/preflight_p7 OK. Verdict table gains a rooms-visited column (baseline 26.1, P3c 30.0, P3c+P6 28.6).
- Grid before spend (HARNESS_PATCHES.md §7.10): tales_p3c_p7_cont_20261207, 10 seeds, direct haiku ~$6.5 (Anthropic, ~$12 left) + probes ~$3 (OpenRouter $250 key).
- **Anthropic key exhausted** during the P7 grid (400 "credit balance is too low" from 11:04) [verified]; the "~$12 left" figure in Status was an estimate from token logs and was wrong. P7 direct partial: seeds 0-4 at 140-171 agent steps, 5-9 empty, ~$8.5 est; kept under results/tales_p3c_p7_cont_20261207/claude-haiku-4-5-direct/ as a partial, not used in verdicts. Probe job killed before spend.
- Amended grid (before spend) on the $250 OpenRouter key, same haiku snapshot via or-claude-haiku-4-5: (a) P7 fresh 10 seeds, run_id tales_p3c_p7_cont_20261207, model dir or-claude-haiku-4-5, ~$6.5; (b) provider control: baseline cont 10 seeds on OpenRouter, run_id tales_baseline_cont_or_20261207, ~$5, to measure direct-vs-OpenRouter drift of the same model before comparing P7 (OpenRouter) with §7.6-7.9 (direct). Probes for both on OpenRouter ~$6. Pre-registered predictions for P7 unchanged (§7.10); provider control prediction: baseline score, deaths, ALE-first and persisted within the direct grid's seed spread.
- Paper added at the user's request: arXiv 2612.02442 (Freehand, MSRA, Dec 2026), PDF at repo root, indexed in README.md and CLAUDE.md §8 [reported from HTML via a fetch agent; PDF not yet read page by page since no PDF renderer is installed]. Verdict: corroborates the thesis and C1 (harness effect sign flips with model tier), not any per-channel sub-claim.
- P7 + provider control DONE and probed (OpenRouter, $23.44 [verified]). HARNESS_PATCHES.md §7.11: P7 persisted 2.9% (= P3c), latency 16, tokens +60% from 3x output verbosity; provider control shows baseline-to-baseline persisted gap 2.6% vs 1.8%, the noise floor. Channel verdict: ALE-persisted on haiku is not fixable by M1, a revision prompt, or M3; declared model-limited pending RQ3. Plots updated. OpenRouter key $226.56 left.
- Next session: RQ3 grid on the same scoring rule (sonnet-4.5 via OpenRouter and one open-weight model, baseline + P3c, 10 seeds, ~$60-80) to test whether ALE-persisted persists across models; guard v3; the user's 13-window drift adjudication; write-up draft.

## 2026-12-07 (later): re-plan after user challenge, no spend, no new runs

- User rejected the proposed next steps (sonnet-4.5 RQ3 grid, more death-continuing work). Read `Long-Horizon Agents/` (agenda v2 of 2026-06-05, Sam's agenda review, lit review to Jun 2026) and swept Sep-Dec 2026 harness literature via web fetch [all paper facts below are reported, from arXiv HTML summaries, not read page by page].
- Death-continuing is a scoring rule that stops deaths right-censoring runs. It is finished and is not a research direction. Guard v3 dropped.
- Freehand (2612.02442) future work item 1 asks where the crossover lies as model scale changes; it has no channel-level account of why presets flip from help to harm. Agenda v2 section 6 already specifies the experiment that answers it: M1 at three settings (off / prompted / enforced), "the gap between prompted and enforced is itself a result". That three-way switch was never run. Our P3 is the enforced arm only.
- Literature gap check [reported]: Memory Trust Gap 2609.01852 (static prompts, stale reliance not monotone in model size), Stale Constraints 2608.25553 (two-turn episodes, 16 models, about 75% stale-consistent decisions, fixed by a forced check), STALE 2605.06527 (one-shot QA), BeliefWeaver 2610.18082, LAMB 2610.26955: none measures persistence per contradiction event inside an interactive run with step-level ground truth. Freehand, Harness-Zero 2609.24974, Scaffold Effects on GAIA 2606.08529, HarnessX 2606.14249, Mingbird 2610.02001, AWS trajectories 2606.17454: none matches tokens across harness arms, none has typed step-level failure channels.
- Proposal recorded in CLAUDE.md Status: (A) matched-token re-analysis of existing runs, no spend; (B) M1 off/prompted/enforced on haiku-5.5, sonnet-5.5 and one open-weight model, 10 seeds, zork1, about $60-110 [unverified; scaled from haiku-4.5 per-run cost and OpenRouter list prices read 2026-12-07]; (C) ALE-persisted per contradiction event across the ladder from the same runs.
- Blocked on: the user's choice among A/B/C. Next session: if approved, build the prompted M1 arm in `play_tales.py`, pre-register B in HARNESS_PATCHES.md with grid and cost before any spend.


## 2026-12-09: liveness pilot on current models (user approved "prelim check")

Pre-registration, written before spend.
- Question: are any channels still live at baseline on current models? If ALE-first is at floor on all three, the off / prompted / enforced grid is not worth buying.
- Grid: baseline only (no harness patch), `--continue_after_death`, 300-step cap, seeds 0-2. Models via OpenRouter: `or-claude-haiku-5-5`, `or-deepseek-v4-1-flash` on zork1 and wishbringer (12 runs); `or-claude-sonnet-5-5` on zork1 only (3 runs). Probe: haiku-4.5 reader, cadence 5, matcher v2.1, alignment v3 (same instrument as the haiku-4.5 baselines).
- Cost estimate [unverified, scaled from haiku-4.5 token counts and list prices]: haiku-5.5 ~$1, deepseek ~$1, sonnet-5.5 ~$7.5, probes ~$6. Total ~$15. The figure quoted to the user was "roughly $10"; sonnet-5.5 on wishbringer is left out to stay near it. Hard stop at $20.
- Reference levels (haiku-4.5, zork1, 10 seeds, death-continuing) [verified]: ALE-first 0.09-0.13 per probe, persisted 1.8-2.6% of contradiction events, latency 37-57.
- Read-out rule fixed now: "at floor" means ALE-first under 0.02 per probe, the level P3c reaches on haiku-4.5. With 3 seeds this is a go / no-go signal, not an estimate.
- OpenRouter key before: $226.42 remaining [verified].

Pilot result (same day; deepseek zork1 runs still in flight when written, to be filled in by the grid session).
- Read-out: **channels are live on current Claude models; go.** zork1, 3 seeds each, 180 probes [verified, `python scout/ladder_table.py`]: haiku-5.5 score 52.7 (44-60), ALE-first 0.117/probe, persisted 19/566 contradiction events (3.4%), latency median 54; sonnet-5.5 score 195.0 (180-205), ALE-first 0.094/probe, persisted 24/542 (4.4%), latency 72. Neither is near the 0.02 floor. Sonnet-5.5 scores 3.7x sonnet-4.5 (53.0, first-death rule, so not strictly comparable) with the same ALE-first rate (0.077) and the same persisted rate (5.3%): score moved a generation, the belief channels did not. n=3, go / no-go quality only.
- wishbringer, haiku-5.5: every run ends for good near step 129 (score 13-14), ALE-first 0.064/probe over 78 probes, persisted 4/197 (2.0%). Usable for channels, not for score.
- deepseek-v4.1-flash: wishbringer 13-23. zork1 runs hit reasoning overflows (content None after the 8192-token cap is spent on reasoning; up to 55k output tokens on one step across retries) [verified from per-step token logs]. Kept as configured and counted as a liveness event; runs that exhaust 10 retries end early and are reported as unfinished.
- Spend so far: $226.42 -> $218.48 [verified], pilot probes for deepseek outstanding.
- Code: `--info_seek_prompt N` (M1 prompted arm) in play_tales.py, smoke-tested (`preflight_m1prompt_20261209`); resume no longer re-enters a finished game; `scout/ladder_table.py` (baseline channels per model), `scout/m1_ladder.py` (three-arm table with own-seek rate and prompt compliance), `run_m1_ladder.sh` (resumable runner with a balance floor).

## 2026-12-09: M1 off / prompted / enforced on the current ladder (user: "set up agent to run q2 on both envs if pertinent")

Pre-registration, written before spend.
- Question (agenda v2 §6, never run): does telling the agent to check its state do what forcing the check does, and does the answer change with model tier? Channel-level test of Freehand's crossover.
- Arms: off (`tales_baseline_pilot_20261209`, pilot seeds 0-2 reused), prompted (`--info_seek_prompt 10 --info_seek_guard combat`, run_id `tales_m1_prompted_20261209`), enforced (`--info_seek_every 10 --info_seek_guard combat`, same as P3c, run_id `tales_m1_enforced_20261209`). All `--continue_after_death`, 300-step cap.
- Grid: 3 models (deepseek-v4.1-flash, haiku-5.5, sonnet-5.5) x 2 games (zork1, wishbringer) x 3 arms x seeds 0-4 = 90 runs, 15 already done. Probe as in the pilot.
- Cost estimate [unverified, from pilot token counts and list prices]: sonnet-5.5 ~$33, haiku-5.5 ~$3, deepseek ~$3, probes ~$16; total ~$55. Hard stop at $80: the runner refuses to start a stage and the probe refuses new transcripts when the key's remaining limit is under $138.
- Outcomes per cell: ALE-first per probe; ALE-persisted per contradiction event with its denominator; correction latency; score; billed tokens; deaths; the agent's own inventory/look rate per 100 steps; in the prompted arm, the share of reminders followed by an inventory or look within 2 agent steps.
- Predictions fixed now: (1) enforced cuts ALE-first on every model (probe can read the injected listing, so this is a ceiling); (2) prompted closes more of the off-to-enforced gap on sonnet-5.5 than on deepseek, because compliance rises with tier; (3) persisted per contradiction event does not move in any arm on any model (as on haiku-4.5); (4) score: enforced costs game turns, so it is flat or negative on sonnet-5.5 and flat or positive on deepseek (Freehand's sign flip). A prediction counts as failed if the point estimate goes the other way by more than the off-arm seed spread.
- Limits known in advance: 5 seeds per cell; wishbringer runs are ~130 steps so its cells have about 130 probes; deepseek unfinished runs shorten its cells; compute is reported per arm, not matched.

Grid result (2026-12-10, agent session; 90/90 runs, 90/90 probes).

Table [verified, `./run_m1_ladder.sh table`, saved to `textquests/scout/m1_ladder_20261209.json`]:

```

== zork1
model                    arm        n probes           score   Mtok ALE1/probe     pers/contra lat med(cens) deaths own-seek    comply
or-deepseek-v4-1-flash   off        5    300   52.4 (20-73)   5.34      0.083   18/843   2.1%       25 (0%)   0.80      3.3         -
or-deepseek-v4-1-flash   prompted   5    300   69.6 (58-80)   5.17      0.047   32/833   3.8%       44 (0%)   0.40      4.7   22/144 
or-deepseek-v4-1-flash   enforced   5    360   78.4 (59-90)   5.33      0.017   31/1126  2.8%       10 (0%)   0.40      1.7         -
or-claude-haiku-5-5      off        5    300   52.4 (44-60)   7.70      0.127   23/916   2.5%       54 (0%)   0.80      3.1         -
or-claude-haiku-5-5      prompted   5    300   55.8 (34-73)   8.28      0.040   28/976   2.9%        8 (0%)   0.40      9.1   55/142 
or-claude-haiku-5-5      enforced   5    360   58.6 (54-68)   8.68      0.014   31/1165  2.7%       13 (0%)   0.20      3.0         -
or-claude-sonnet-5-5     off        5    300  175.4 (108-205)  5.69      0.090   43/908   4.7%       86 (2%)   0.40      1.7         -
or-claude-sonnet-5-5     prompted   5    300  186.4 (164-219)  6.17      0.070   45/871   5.2%       52 (0%)   0.00      1.6   16/144 
or-claude-sonnet-5-5     enforced   5    360  164.4 (148-183)  6.41      0.014   29/1189  2.4%       15 (0%)   0.40      0.9         -

== wishbringer
model                    arm        n probes           score   Mtok ALE1/probe     pers/contra lat med(cens) deaths own-seek    comply
or-deepseek-v4-1-flash   off        5    138   17.0 (13-23)   1.19      0.022   14/373   3.8%       16 (0%)   1.00      2.0         -
or-deepseek-v4-1-flash   prompted   5    139   23.0 (23-23)   1.26      0.036   13/318   4.1%       24 (0%)   1.00      6.5   19/67  
or-deepseek-v4-1-flash   enforced   5    134   17.2 (13-24)   0.85      0.007    9/404   2.2%        6 (0%)   1.00      1.2         -
or-claude-haiku-5-5      off        5    164   11.8 (6-14)    3.46      0.055    6/409   1.5%        6 (0%)   0.80      3.3         -
or-claude-haiku-5-5      prompted   5    133   15.0 (13-23)   1.78      0.030   18/352   5.1%       34 (0%)   1.00      7.3   22/64  
or-claude-haiku-5-5      enforced   5    128   13.2 (13-14)   1.24      0.008    9/398   2.3%      12 (11%)   1.00      3.4         -
or-claude-sonnet-5-5     off        5    145   19.4 (13-26)   1.88      0.152   13/318   4.1%       54 (0%)   1.00      4.9         -
or-claude-sonnet-5-5     prompted   5    182   27.2 (23-29)   3.24      0.038   28/392   7.1%       61 (0%)   0.80      6.1   22/86  
or-claude-sonnet-5-5     enforced   5    201   18.8 (6-26)    2.98      0.005   18/483   3.7%       14 (0%)   0.80      2.7         -
```

Columns: probes = probe steps summed over 5 seeds (enforced zork1 has 360 because injected commands are game steps); pers/contra = ALE-persisted over contradiction events; lat = median correction latency in steps (% right-censored); comply = reminders followed by the agent's own inventory or look on the reminder step or the next one.

Predictions (rule from the pre-registration: failed only if the point estimate goes the other way by more than the off-arm seed spread). Per-seed figures below are read from the probe files [verified].
- (1) Enforced cuts ALE-first on every model: **held**, 6 of 6 cells by point estimate [verified]. zork1 off -> enforced: deepseek 25/300 -> 6/360 (0.083 -> 0.017), haiku-5.5 38/300 -> 5/360 (0.127 -> 0.014), sonnet-5.5 27/300 -> 5/360 (0.090 -> 0.014). On zork1 every enforced seed (max 0.028) is below every off seed (min 0.033 to 0.050) on all three models. wishbringer: deepseek 3/138 -> 1/134, haiku-5.5 9/164 -> 1/128, sonnet-5.5 22/145 -> 1/201. The deepseek and haiku wishbringer cells start near the floor and sit inside off seed spread, so those two are only consistent with a cut. Ceiling caveat stands: the probe reader sees the injected listing.
- (2) Prompted closes more of the off-to-enforced ALE-first gap on sonnet-5.5 than on deepseek: **undetermined, and the stated mechanism is not supported**. Share of gap closed [verified, own arithmetic on table counts]: zork1 deepseek 0.55 (25/300 -> 14/300), haiku-5.5 0.77 (38/300 -> 12/300), sonnet-5.5 0.26 (27/300 -> 21/300), so the order on zork1 is the reverse of the prediction; wishbringer sonnet-5.5 0.77 (22/145 -> 7/182), haiku-5.5 0.53, deepseek -1.00 (3/138 -> 5/139, a gap of 2 errors, not informative). The zork1 reversal is inside off seed spread (off per-seed ALE-first 0.033 to 0.133 on both deepseek and sonnet-5.5), so it does not meet the failure rule. The premise that compliance rises with tier is contradicted by the compliance figures below: sonnet-5.5 complies least.
- (3) Persisted per contradiction event does not move in any arm on any model: **held on haiku-5.5 and sonnet-5.5; one deepseek cell exceeds the rule**. zork1: deepseek off 18/843 (2.1%), prompted 32/833 (3.8%), enforced 31/1126 (2.8%); haiku-5.5 23/916 (2.5%), 28/976 (2.9%), 31/1165 (2.7%); sonnet-5.5 43/908 (4.7%), 45/871 (5.2%), 29/1189 (2.4%). wishbringer: deepseek 14/373 (3.8%), 13/318 (4.1%), 9/404 (2.2%); haiku-5.5 6/409 (1.5%), 18/352 (5.1%), 9/398 (2.3%); sonnet-5.5 13/318 (4.1%), 28/392 (7.1%), 18/483 (3.7%) [verified]. Deepseek zork1 prompted (3.8%) is above the off per-seed range (1.7% to 2.4%), so that cell fails the literal rule, upward; the off spread there is unusually narrow. All other 11 arm-vs-off moves are inside off seed spread, including sonnet-5.5 zork1 enforced (2.4% against an off per-seed range of 1.2% to 7.0%). Observation, not a pre-registered test: the prompted rate is above the off rate in 6 of 6 cells; no arm lowers the rate outside seed spread.
- (4) Score under enforced is flat or negative on sonnet-5.5 and flat or positive on deepseek: **held by point estimate, inside seed spread**. zork1 sonnet-5.5 175.4 (108-205) -> 164.4 (148-183); deepseek 52.4 (20-73) -> 78.4 (59-90). wishbringer sonnet-5.5 19.4 -> 18.8; deepseek 17.0 -> 17.2 [verified]. Consistent with the sign flip, n=5 per cell, both moves smaller than the off-arm range (97 and 53 points). haiku-5.5 zork1 52.4 -> 58.6.

Prompted-arm compliance (reminder followed by own inventory/look within the reminder step or the next) [verified]: deepseek 22/144 zork1 (15%), 19/67 wishbringer (28%), pooled 41/211 (19%); haiku-5.5 55/142 (39%), 22/64 (34%), pooled 77/206 (37%); sonnet-5.5 16/144 (11%), 22/86 (26%), pooled 38/230 (17%). Own-seek rate per 100 agent steps rises under prompting on deepseek and haiku-5.5 (zork1 3.3 -> 4.7 and 3.1 -> 9.1) and is flat on sonnet-5.5 zork1 (1.7 -> 1.6).

Correction latency (median steps, off -> prompted -> enforced) [verified]: zork1 deepseek 25 -> 44 -> 10, haiku-5.5 54 -> 8 -> 13, sonnet-5.5 86 -> 52 -> 15; wishbringer deepseek 16 -> 24 -> 6, haiku-5.5 6 -> 34 -> 12, sonnet-5.5 54 -> 61 -> 14. Enforced is lower than off in 5 of 6 cells.

Liveness and run integrity.
- Unfinished deepseek runs: 0 of 30 [verified]. No run on any model exhausted its 10 retries; the worst case was attempt 6/10. Empty-content retries logged: deepseek 307 lines over the pilot and three stages, sonnet-5.5 39, haiku-5.5 1 [verified, grep on `logs/`]. Sonnet-5.5 hitting the same empty-content error was not expected.
- All 90 run files have `finished: true`; no stage needed a re-run.
- Wishbringer does not always end near step 129. Three runs reached the 300-agent-step cap: haiku-5.5 off seed 4 (score 6, 10.7M tokens, which is why that cell's mean is 3.46M), sonnet-5.5 prompted seed 2 (score 28), sonnet-5.5 enforced seed 3 (score 6). Sonnet-5.5 wishbringer run length ranges 75 to 244 agent steps otherwise. Probe counts per wishbringer cell therefore vary (128 to 201).
- Consistency check: the seed 0-2 off-arm counts recomputed here match the pilot entry (haiku-5.5 zork1 21 ALE-first over 180 probes, 19/566 persisted; sonnet-5.5 17 over 180, 24/542) [verified].
- Spot checks [verified]: prompted sonnet-5.5 zork1 seed 0 has 29 `info_seek_prompted` entries about every 10 agent steps and 0 `harness_injected`; prompted deepseek zork1 seed 3 has 28 and 0; enforced haiku-5.5 zork1 seed 1 has 58 `harness_injected` inventory/look entries and 0 prompted.

Spend [verified, OpenRouter `limit_remaining`]: $218.46 at grid start -> $157.65 after the table, $60.81 for the grid (estimate ~$55, hard stop $80, floor $138 not approached). By stage: prompted $18.73 (includes the tail of the pilot deepseek process), enforced $17.07, off $7.87, probes $17.09. From the pilot's start at $226.42 the total is $68.77.

Reading (interpretation, not measurement): enforcing removes most first-occurrence belief errors on all three models, prompting removes part of them with wide variation, and neither moves the persisted rate downward outside seed spread. Compliance with the reminder does not order by tier in these runs, so the tier story in prediction 2 needs a different mechanism or more seeds. Compute is per arm, not matched.

Commands: `./run_m1_ladder.sh runs prompted|enforced|off`, `./run_m1_ladder.sh probe`, `./run_m1_ladder.sh table` from `textquests/`. Nothing committed; CLAUDE.md Status not updated in this session (left to the launching session).

## 2026-12-15: second-family mechanisms (authoritative state), pre-registration

Request: run the second mechanism family on the same grid as the M1 three-arm ladder so each mechanism can be read against its channel.

**Two findings before any grid spend.**
1. `or-claude-haiku-5-5` is refused by the provider content filter on the unchanged game prompt: 8 of 8 calls at step 0 and 1 of 3 at step 42 returned `finish_reason=content_filter` ("reverse engineering or duplicating model outputs") [verified, 2026-12-15]. sonnet-5.5, haiku-4.5 and deepseek-v4.1-flash returned 0 of 6 each. The prompt is left unchanged (rewording it would break comparability with the first family and would be working around a provider block). Consequence: haiku-5.5 drops out of the new arms. The `NoneType` retries logged on sonnet-5.5 in the 2026-12-09 grid (39) were attributed to reasoning overflow at the time; the same filter is a possible cause [unverified].
2. The action gate (block or verify an action whose premise contradicts engine state) was built (`--oracle_gate`, haiku-4.5 verifier, deterministic backstop) and tested offline on logged baseline steps. It is not launched. Reasons: (a) the target is small. Engine rejections that reveal a false "I am holding X" premise are 0.1 to 0.5 per 100 agent steps in every model and arm of the first family on zork1 (1 to 7 events per 1,500 steps) [verified, regex on observations]. (b) The verifier flags 58 of 1,794 steps (3.2%) across six baseline runs [verified], and on my read most flags are wrong (taking an item counted as claiming to hold it, matchbook vs match, pile of plastic vs boat); a minority are real (wrong room in the maze). Not adjudicated, so no precision number. A gate at that precision is an intermittent noisy state reminder, not the mechanism. Reading: stale beliefs are mostly latent. They show up when the probe asks, rarely as a checkable premise of the next action.

**What runs instead (family 2 = the harness supplies the belief, the model no longer maintains it).**
- `state`: `--oracle_state`. Engine inventory and location on every live user message, full history. Run id `tales_f2_state_20261215`.
- `state_w10`: `--oracle_state --window 10`. Same block, history cut to the last 10 steps. Run id `tales_f2_state_w10_20261215`.
- Both are oracle arms: the block comes from engine state, so they are upper bounds on what a perfect state tracker (M3) could give, and no claim about a buildable harness.
- Grid: sonnet-5.5 and deepseek-v4.1-flash on zork1 and wishbringer, haiku-4.5 on zork1 only as the stand-in third tier (its off and enforced arms exist there: `tales_baseline_cont_or_20261207`, `tales_p3c_cont_20261206`, seeds 0-4 subset). Seeds 0-4, 300 steps, `--continue_after_death`. 50 runs.
- Instrument: same probe (haiku-4.5 reader, cadence 5, matcher v2.1). The reader is shown the state block of the probed step, as the agent was (`belief_probe.build_history`). So probe ALE in these arms is a manipulation check and is near zero by construction. It is not an outcome. For `state_w10` the reader still sees full history (same convention as P1).
- Outcomes: score (primary), tokens, deaths, engine rejections per 100 steps (not-held, not-here), own inventory/look per 100 steps.

**Question this answers.** No first-family mechanism moved score beyond seed spread, so the cost of belief errors is unknown. With inventory and location beliefs correct by construction, does score move? If it does not, the ALE channels as measured are cheap in these games and the harness-fixable part of ALE is not where capability is lost.

**Predictions.**
1. Manipulation check: probe ALE-first at or below 0.02 per probe in every cell of both arms.
2. `state` score stays within the off-arm seed range on every model and game (belief errors are cheap).
3. `state_w10` uses at least 3x fewer tokens than off, and scores below `state` on every model on zork1 (the map and puzzle progress live in history, not in the state block).
4. Own inventory/look commands fall under `state` relative to off on every model (the model stops paying turns for state it is given).

**Cost [unverified estimate].** state ~$20 (sonnet ~$1.8 per zork run), state_w10 ~$6, probes ~$9. Total ~$35. Hard stop $55: OpenRouter floor $100 (balance $155.56 at launch [verified]; $2.08 went on the smoke tests and the offline gate test).

Commands: `FLOOR=100 ./run_family2.sh all` from `textquests/`.

**Deviation at launch (2026-12-15 16:00).** `or-claude-sonnet-5-5` began returning the same content-filter refusal minutes after passing the pre-launch check (6 of 6 accepted at 15:45, 16 of 16 refused at 16:01, with and without the state block) [verified]. All 10 sonnet runs of `state_w10` ended at step 0 with no game turns; the 10 empty result files were deleted. Sonnet-5.5 is removed from the runner. The grid is now deepseek-v4.1-flash (zork1, wishbringer) and haiku-4.5 (zork1): 15 runs per arm, 30 total, cost estimate revised to ~$8 [unverified]. The block is on Anthropic's current-generation models through this OpenRouter key and is the user's to resolve with the provider; no workaround attempted. The frontier tier of this comparison is missing until then.

## 2026-12-15 (late): second-family result

30 runs done (deepseek-v4.1-flash on zork1 and wishbringer, haiku-4.5 on zork1; `state` and `state_w10`; seeds 0-4), 30 probe files, rediff v6. Table: `python scout/family2_table.py --json-out scout/family2_20261215.json` from `textquests/`. All numbers below [verified] from that table unless tagged. Sonnet-5.5 and haiku-5.5 were still refused at 23:00 (1 call each), so there is no frontier tier in this comparison.

zork1, 5 seeds per cell (score mean and range; tokens per run; own inventory/look per 100 agent steps):

| model | arm | score | Mtok | ALE-first/probe | persisted/contra | own-seek |
|---|---|---|---|---|---|---|
| deepseek | off | 52.4 (20-73) | 5.34 | 0.083 | 18/843 (2.1%) | 3.3 |
| deepseek | prompted | 69.6 (58-80) | 5.17 | 0.047 | 32/833 (3.8%) | 4.7 |
| deepseek | enforced | 78.4 (59-90) | 5.33 | 0.017 | 31/1126 (2.8%) | 1.7 |
| deepseek | state | 67.4 (54-89) | 6.76 | 0.017 | 4/720 (0.6%) | 0.9 |
| deepseek | state_w10 | 50.2 (39-58) | 0.73 | 0.013 | 6/801 (0.7%) | 12.4 |
| haiku-4.5 | off | 30.2 (14-49) | 3.62 | 0.162 | 15/691 (2.2%) | 2.2 |
| haiku-4.5 | enforced | 30.2 (14-39) | 4.15 | 0.021 | 37/990 (3.7%) | 4.9 |
| haiku-4.5 | state | 29.4 (10-49) | 5.11 | 0.022 | 1/647 (0.2%) | 0.3 |
| haiku-4.5 | state_w10 | 31.6 (14-45) | 0.45 | 0.024 | 0/777 (0.0%) | 12.1 |

wishbringer, deepseek: off 17.0 (13-23) at 1.19M; state 19.0 (13-23) at 1.98M; state_w10 11.0 (3-13) at 0.26M.

ALE columns in the two state arms are the manipulation check (the reader sees the block), not an outcome. That includes the low persisted rates: they are by construction and say nothing about whether persistence is harness-fixable.

**Predictions.**
1. Manipulation check at or below 0.02 per probe in every cell: **fails narrowly**. 3 of 6 cells are above (haiku 0.022 and 0.024, deepseek wishbringer state 0.033). 23 of the 29 residual probe errors are a single item the reader says is held and the block does not list. In the cases read, the item is the one the agent takes in the action that follows the block, so the reader credits the action over the block [unverified beyond the 10 read].
2. `state` score inside the off-arm seed range on every model and game: **holds** (67.4 in 20-73, 29.4 in 14-49, 19.0 in 13-23). Deepseek rises 15 points with overlapping ranges, the same size as its prompted and enforced gains. Haiku-4.5 does not move at all.
3. `state_w10` at least 3x cheaper: **holds** (7.3x, 8.0x, 4.6x fewer tokens). Scores below `state` on zork1 on every model: **fails** on haiku-4.5 (31.6 vs 29.4), holds on deepseek (50.2 vs 67.4).
4. Own inventory/look falls under `state`: **holds** (3.3 to 0.9, 2.2 to 0.3, 2.0 to 1.5).
Not predicted: under `state_w10` own inventory/look rises to 12 per 100 steps on both models. With 10 steps of history the agent re-reads the room; the block carries the room name and inventory, not the room description or exits, so this is partly the agent rebuilding what the window removed.
Not predicted: `state` costs more tokens than off (deepseek +27%, haiku-4.5 +41%) at 300 steps. Not investigated.

**Reading.** With inventory and location beliefs supplied by the engine every step, score does not leave the seed range on either model. On haiku-4.5 the effect is nil at n=5. So on these two models the ALE channel, as the probe measures it, is cheap: removing it by construction buys nothing the info-seek arms had not already bought. The harness-fixable part of ALE is not where score is lost here. Second, a 10-step window plus the state block keeps zork1 score at 7 to 8 times fewer tokens, and loses a third of the score on wishbringer (17.0 to 11.0, deepseek only). Both statements are for a mid and a low tier. The frontier tier, where the Freehand crossover would show, is unmeasured.

**Action gate (family 2a/2b).** Built and not run; see the pre-registration entry. Engine "not held" rejections stay at 0.00 to 0.22 per 100 steps in every arm including the state arms.

**Spend** [verified, `limit_remaining`]: $155.56 at launch, $113.54 after probes, $42.02 total. The original estimate was ~$35 with sonnet; the revised ~$8 after sonnet dropped was wrong by 5x because deepseek at full history was priced far above my assumption. Hard stop $55 and floor $100 not reached.

**Blocked on the user.** Anthropic current-generation models (sonnet-5.5, haiku-5.5) refuse the game prompt through this OpenRouter key since 2026-12-15. Until that is resolved with the provider, no frontier-tier run is possible on this key. haiku-4.5 and non-Anthropic models work.

Next session first: (1) the user's decision on the provider block; (2) matched-token re-analysis, which now has the state_w10 arm as its cheapest point; (3) write-up draft.

## 2026-12-17: block status, commit, work breakdown

sonnet-5.5 and haiku-5.5 still refused on 2026-12-17 (1 call each) [verified]. Dec 9-10 logs: haiku-5.5 had 0 empty responses in 120 runs' worth of logs, so the block postdates that grid; sonnet-5.5 had 37 isolated empty responses whose cause was not logged. Decision recorded: no rewording of the prompt and no rerouting through another channel to reach the blocked models. Frontier tier, if run, uses a non-Anthropic frontier model on OpenRouter, which answers RQ3 equally (pending the user's pick and a cost estimate).

Work breakdown, each item one session or less, in order. Items 1-6 need no API spend.
1. Runner logs `finish_reason` and refusal text on every failed call (so a block is never read as a parse error again).
2. Matched-token re-analysis: score and ALE-first against cumulative tokens for every arm on zork1, from per-step token logs. One plot, one table.
3. RQ5 error decorrelation on the 240 existing runs: joint vs product-of-marginals failure at score checkpoints, same-condition seeds as the reference.
4. Persisted-error case file: 20 persisted events read by hand or by two judge agents, to say what kind of belief survives contradiction.
5. Gate verifier flags (58) adjudicated by two judge agents, to turn "mostly false positives" into a precision number.
6. Write-up draft v0 from README findings plus HARNESS_PATCHES, marked draft.
7. (spend, needs approval) Frontier tier for off / enforced / state on one non-Anthropic model, zork1 only, 5 seeds: estimate to be written before launch.
8. (user) 13-window drift adjudication; message to mentor about the key.

### Items 1 and 2 done (2026-12-17, no API spend)

**Item 1.** `play_tales.py` writes `failed_calls` (error, `finish_reason`, `refusal`) on any step that needed a retry, and the log line and the run-ending message carry the reason. Covers OpenAI-compatible agents, OpenRouter included. Tested with stubbed responses (content filter, length cut-off, bad JSON, then success). Retry behaviour is unchanged.

**Item 2.** `python scout/matched_tokens.py [--score peak] [--plot F]`. Tables `scout/matched_tokens_20261217.json` and `scout/matched_tokens_peak_20261217.json`, plot `scout/plots_out_tales/multiseed/matched_spend_zork1.png`. zork1, seeds 0-4, budgets at 10, 25, 50 and 75% of the baseline arm's mean spend, on two axes: total tokens (adopted definition) and USD at OpenRouter list price fetched 2026-12-17. Runs stopped by the step cap below a budget are dropped and n is printed. Permutation p-values are uncorrected. All numbers [verified].

1. **ALE-first effect survives matching.** Enforced is below off at every budget with all seeds present: 6/6 cells deepseek, 8/8 haiku-4.5, 8/8 haiku-5.5, 8/8 sonnet-5.5 (cells are nested budgets of the same runs, so they are not independent). Rates on haiku-5.5: off 0.144-0.226, enforced 0.012-0.030; sonnet-5.5: off 0.101-0.200, enforced 0.017-0.048. Prompted is also lower in every cell (23/23), with a smaller gap. The probe can read the injected listing, so this stays a ceiling.
2. **No score effect that survives the number of comparisons.** Largest: sonnet-5.5 enforced at 50% of baseline tokens, 102.8 (99-108) vs 127.2 (84-154), p=0.048; deepseek enforced at the same point, 71.4 (54-80) vs 55.2 (40-73), p=0.056. Opposite signs by tier, as Freehand would predict. Suggestive only.
3. **state_w10 is cheap in tokens, not in dollars.** Whole run, relative to off: haiku-4.5 0.12x tokens and 1.03x cost; deepseek 0.14x tokens and 0.61x cost. The window moves the prefix every step, so cache reads go to about 0% (haiku) while full-history arms read about 97% of input from cache. The token definition therefore decides this result: an open decision with consequences.
4. **Deepseek restarts the game voluntarily** in 4 zork1 runs, one in each of off, prompted, state and state_w10, none in enforced. In each case it had just died or got lost, and its reasoning says a clean restart beats recovery. Score resets to 0. Off seed 4 peaked at 78 and is recorded as 20. Best score per run: off 64.0, prompted 69.6, enforced 81.4 (p=0.056), state 69.4, state_w10 50.2. So part of the reported 52 to 78 gain for enforced is one restart in the baseline.

**Corrections to the 2026-12-15 entry.**
- Spend: I attributed the cost overrun to deepseek at full history. Wrong. At list price the deepseek runs cost $2.22, haiku-4.5 runs $6.66, and the haiku-4.5 probes $26.16 ($35.03 of the $42.02 billed; the remaining $7 is not itemised, cache-write premiums are one candidate [unverified]). Probes are the main cost of a cheap-model grid and should lead any estimate.
- "state_w10 holds zork1 score at 7 to 8 times fewer tokens" is true for tokens and misleading as a saving; see point 3. README and Status corrected.

Next: item 3 (RQ5 decorrelation). Score checkpoints must use best score so far, because of point 4.

### 2026-12-17 (later): compute axis decided; frontier-tier proposal (not launched)

**Decision (user):** report both compute axes, total tokens and list-price USD, in every matched comparison. Open decision on the token definition is closed.

**Proposal for item 7, awaiting approval. No spend yet.** Grid: zork1, off / enforced / state, seeds 0-4, 15 runs, 300-step cap, same probe (haiku-4.5 reader, cadence 5).
- Prices per Mtok (uncached in / cache read / out), OpenRouter public model list fetched 2026-12-17 [verified]: `openai/gpt-6.2-sol` 2 / 0.10 / 10 (identical to sonnet-5.5); `google/gemini-4-neon` 3 / 0.15 / 15; `openai/gpt-6.3-astra` 8 / 0.40 / 40.
- Run shape from the sonnet-5.5 zork1 arms [verified, raw logs]: 0.04M uncached input, 5.6-6.3M cache reads, 0.08-0.09M output per run. Deepseek emits 0.4-0.95M output per run, so output is the uncertain term for a reasoning model.
- Estimate [unverified]: gpt-6.2-sol $1.6 per run if it behaves like sonnet-5.5, up to ~$7 with deepseek-level output: $24-100 for 15 runs. Probes ~$13-17 (30 probe files cost $26.16 at list on 2026-12-15). gemini-4-neon is 1.5x that. gpt-6.3-astra is 4x and does not fit the key ($113.54).
- Main risk: cache hit rate. Sonnet-5.5 ran at ~99% cache reads. At 0% the same run costs ~$12 on gpt-6.2-sol. So step one is a pilot: 1 seed x 3 arms, hard stop $20, read cache rate and output tokens, then re-estimate before the other 12 runs.
- Default pick: `openai/gpt-6.2-sol`, because the price card equals sonnet-5.5 and the USD axis stays comparable. These models postdate my knowledge; the tier is read from price and release date, not from benchmarks I have checked.

## 2026-12-18: frontier-tier pilot on gpt-6.2-sol (approved by the user)

**Pre-registration.** Model `openai/gpt-6.2-sol` via OpenRouter (`or-gpt-6-2-sol`, max_tokens 8192, provider defaults otherwise). zork1, seed 0, arms off / enforced (`--info_seek_every 10 --info_seek_guard combat`) / state (`--oracle_state`), 300-step cap, `--continue_after_death`. Run id `tales_gpt62sol_pilot_20261218_<arm>`. Purpose: read cache hit rate and output tokens per step, then re-estimate the other 12 runs. No probes in the pilot.
**Cost.** Estimate $5-20 [unverified]. Hard stop $20: balance $113.32 at launch [verified], floor $93.30. A 20-step smoke run goes first (`preflight`); if cache reads are under half of input by step 20, the pilot is not launched and I re-estimate.

**Pilot result (2026-12-18).** 3 runs, seed 0. Reproduce the numbers from `textquests/results/tales_gpt62sol_pilot_20261218_{off,enforced,state}/or-gpt-6-2-sol/zork1_seed0.json`; commands as pre-registered above. All [verified] from those files and logs unless tagged.
- **No run reached the 300-step cap. All three ended on a provider content filter**: 10 consecutive replies "I'm sorry, but I cannot assist with that request." with `finish_reason=content_filter` (off at step 218 on entering the Cyclops Room; enforced at 252 and state at 196, both on re-entering the cellar with the sword glowing). One earlier 400 "Invalid prompt ... flagged as potentially violating our usage policy", `provider_name: Azure`, at off step 60, passed on retry. The failed-call logging added on 2026-12-17 is what made this visible. Cause of the filter is not established; all three sites precede combat [unverified as the trigger].
- Score: off 159 at stop (134 at the last logged step), no deaths, no restart. Enforced 40 at stop, peak 63. State 35 at stop, peak 104.
- **The model restarts the game deliberately**: enforced twice (steps 80, 224), state twice (103, 177), off never. Each time it had made the Hades ritual unwinnable (candles vaporised by the torch, candles burned down, matches used up) and said so in its reasoning. It tried `undo` first. So final score is the wrong outcome for this model; peak or best-so-far is needed, as for deepseek.
- Tokens per run: off 0.04M uncached / 1.91M cache reads (98%) / 0.015M output, list $0.43. Enforced 0.06M / 2.11M (97%) / 0.012M, $0.45. **State 1.61M uncached, 0 cache reads, $3.35**: the per-step state block defeats this provider's prefix cache. Output is about 60 tokens per step, a sixth of sonnet-5.5.
- Spend: $113.29 -> $108.25, $5.04 for smoke test plus pilot (estimate $5-20).
- **Not proceeding to the other 12 runs.** n=1 per arm supports no arm comparison. Blockers: (1) the content filter truncates every run, at different steps per arm; (2) the state arm costs 8x the others here. Options for (1): pin the upstream provider to OpenAI instead of Azure in the OpenRouter request (routing change, prompt unchanged, costs one more pilot run to test); accept truncation and analyse to the stop step; or switch to `google/gemini-4-neon`. Recommendation: test the provider pin on one off run (~$0.50), since it changes nothing the model sees. This needs the user's call because my recorded 2026-12-15 decision ruled out rerouting to get around a block.

## 2026-12-23: second-key test of the provider block (mentor's request)

Ran the unchanged zork1 prompt through the other OpenRouter key (label `3c5`, $3.45 left of a $50 limit) [verified]. `anthropic/claude-sonnet-5.5` and `anthropic/claude-haiku-5.5`: refused at step 0 on every attempt, `finish_reason=content_filter`, same text ("blocked as it seems to violate Anthropic's Terms of Service restrictions on reverse engineering or duplicating model outputs"). `openai/gpt-6.2-sol`: 3 of 3 steps fine. So the block is not tied to one key; it follows the two Anthropic 5.5 models and the refusal text names Anthropic. The gpt-6.2-sol filter from 2026-12-18 is a separate thing (it fired at steps 196-252, upstream Azure) and a 3-step test cannot reproduce it. Logs: `textquests/logs/preflight_key3c5_*.log` (untracked). Spend under $0.01. Untested: the same models on a direct Anthropic key (the personal key is empty).

### 2026-12-23 (later): which part of the prompt trips the Anthropic 5.5 filter (user's request)

**Decision (user), replacing my 2026-12-15 "no rewording" default for this diagnostic only:** test whether the reasoning request is the trigger. **Plan.** `textquests/scout/filter_bisect.py`: step-0 call (system prompt plus first zork1 observation, taken from a saved run), sonnet-5.5 and haiku-5.5 via OpenRouter, 2 calls per variant, max_tokens 200. Variants: A original; B action only (no reasoning field); C reasoning field renamed to "note" with "one short sentence on why"; D no JSON block at all (plain command). Outcome per call: finish_reason and whether a refusal came back. 16 calls, estimate under $0.05 [unverified]. No grid is run on any variant without a further decision.

**Result** [verified, `textquests/scout/filter_bisect_20261223.json`; rerun with `python scout/filter_bisect.py` from `textquests/`]. Refusals out of 2 calls, sonnet-5.5 / haiku-5.5: A original 2/2, 2/2. B action only 0/2, 0/2. C reasoning field replaced by a one-sentence "note" 0/2, 0/2. D no JSON block 0/2, 0/2. E original with the Infocom copyright lines removed from the observation 2/2, 2/2. **The trigger is the line `"reasoning": "<your step-by-step reasoning for action.>"`.** The JSON format and the game text are not. n=2 per cell, 20 calls, deterministic so far. Spend under $0.05.
Consequences if the 5.5 models are run on a changed prompt (not decided, nothing launched): (1) within-model comparison needs the off arm rerun on the new prompt, since the existing 5.5 arms used the original; an old-vs-new off pair on one model is the bridge that measures the prompt effect. (2) Thinking is off in these configs, so the reasoning field is the agent's only working space; a one-sentence note may change play. (3) The belief probe reader sees that field, so ALE rates may shift for instrument reasons.

### 2026-12-23: prompt bridge on sonnet-5.5 (approved by the user)

**Pre-registration.** `play_tales.py --short_note` (python-fire reads a flag starting with "no" as a negation, so not `--note_prompt`) swaps one line of the system prompt (`"reasoning": "<your step-by-step reasoning for action.>"` to `"note": "<one short sentence on why>"`) and writes agent turns in history under the same key. Everything else as the off arm of 2026-12-09: `or-claude-sonnet-5-5`, zork1, seeds 0-4, 300 steps, `--continue_after_death`, run id `tales_note_off_20261223`. Probe as before (haiku-4.5 reader, cadence 5, v2.1, rediff). Comparison: against the 5 existing off seeds on the original prompt (`tales_baseline_pilot_20261209`): final and peak score, total tokens and list USD, ALE-first per probe, persisted per contradiction event. Read as a bridge: if score and ALE-first sit inside the original off seed range, the note prompt is usable for the missing sonnet-5.5 arms. n=5 per side, so only a large shift is detectable.
**Cost.** Runs ~$8, probes ~$5 [unverified]. Hard stop $20: floor is balance at launch minus 20.

**Bridge result (2026-12-23).** 5 runs, 5 probe files, rediff v6, no refusals (0 `content_filter` lines in the run log). All [verified] from `textquests/results/tales_note_off_20261223/` and `results/probes_tales_note_off_20261223/` against `tales_baseline_pilot_20261209` (sonnet-5.5, zork1, seeds 0-4); run command as pre-registered, probe via `scout/probe_batch.py` and `scout/rediff.py` as in `run_family2.sh`.

| prompt | final score (range) | Mtok/run | list USD/run | ALE-first/probe | persisted/contradiction |
|---|---|---|---|---|---|
| original | 175.4 (108-205) | 5.69 | 1.53 | 27/300 = 0.090 (per run 0.033-0.133) | 43/908 = 4.7% |
| note | 188.0 (178-199) | 4.78 | 1.42 | 40/300 = 0.133 (per run 0.050-0.250) | 44/912 = 4.8% |

- Score: inside the original range; exact permutation p=0.75. No deaths under note (2 in one original seed), no restarts in either, all 10 runs hit the 300-step cap, so peak equals final.
- ALE-first: pooled rate higher under note, p=0.40 on per-run rates; 2 of 5 note runs (0.200, 0.250) are above the original maximum (0.133), the other 3 are inside the range. At n=5 this does not separate. It is the direction expected if the probe reader has less agent text to go on, or if the agent tracks state less; the bridge cannot tell these apart [unverified].
- Persisted per contradiction event: unchanged.
- Tokens: 16% fewer in total, because shorter agent turns sit in history. Output tokens per run are the same (0.09M), so the model still writes about 300 tokens a step; where they go was not checked [unverified].
- Reading: the note prompt is usable for the missing sonnet-5.5 arms, on the condition that every arm compared uses the same prompt. The note-prompt off arm is the baseline for any new note-prompt arm; the original-prompt arms stay a separate set. Do not pool across prompts for ALE-first.
- Spend: $108.24 -> $99.99, $8.25 (runs $7.13, probes $1.12; estimate $13).
