# Results

Every run that produced numbers, newest first. One entry per run.

Each says what was run, on what, the numbers, and which artifact holds
them. Entries are appended, never edited. A superseded result keeps its
place with a note pointing at what replaced it, so the record of what was
believed at the time survives.

Numbers here are copied from a summariser or an artifact, not typed from a
terminal. If a figure has no artifact, it does not belong on this page.

---

## 2026-09-13 GPT-4o, F3_stats ablation, 23 seeds

**What** silent break, stochastic, K=10, two-turn, evidence rendered as
pre-aggregated per-pair statistics instead of raw event rows. Three probes:
detection, localization, preservation.

**Why** to separate "cannot reason about change" from "cannot tally 300
log rows". F2_shuffled gives 150 rows per period; F3_stats gives 15 lines
of counts.

| probe | F2_shuffled, raw log | F3_stats, pre-counted |
| --- | --- | --- |
| detection | 11/23 (48%) | **23/23 (100%)** |
| localization | 6/23 (26%) | **23/23 (100%)** |
| preservation, mean | 0.696 | 0.685 |

Fisher exact, two-sided: localization p = 1.2 × 10⁻⁷, detection
p = 7.0 × 10⁻⁵.

**Reading** the bottleneck is in-context tabulation, not change reasoning.
Given rates already counted, the model localizes perfectly. Preservation
staying flat is the control that rules out "F3 is simply easier": the
manipulation lifted the two probes requiring tabulation and left alone the
one that does not.

**Caveats** F3_stats carries no destination information, so route probes
are undefined in this arm and `route_pre` fails by construction. Belief
destination accuracy drops to 0.0 for the same reason, which is evidence
the belief probe is genuinely evidence-sensitive rather than guessing from
priors. The comparison is over three probes only.

**Not post-hoc.** F2 and F3 are two of five renderings defined before the
freeze, in `PROMPT_RENDERINGS`, and `run_pilot.py` already carried a
registered `seed7_silent_break_stats` scenario. The ablation was planned
and never run.

**Artifacts** not yet committed. Belongs under
`runs/2026-09-13_gpt4o_f3_ablation/`.

---

## 2026-09-12 GPT-4o, two-turn, 23 seeds, three conditions

**What** stochastic, K=10, two-turn with re-elicitation, 69 instances,
every probe parsed. The first run at scale; every earlier model cell was
n=1.

| | silent_break | irrelevant | no_change |
| --- | --- | --- | --- |
| detection | 11/23 (48%) | 10/23 (43%) | 18/23 (78%) |
| localization | 6/23 (26%) | 9/23 (39%) | n/a |
| preservation, mean | 0.696 | 0.772 | 0.924 |
| all four pairs correct | 6/23 | 9/23 | 20/23 |
| self-consistency preservation | 0.848 | 0.870 | 0.902 |
| route valid | 15/23 | 16/23 | 18/23 |
| route optimal | 9/23 (39%) | 4/23 (17%) | 5/23 (22%) |
| mean regret | 0.505 | 0.787 | **1.248** |

Wilson 95% on silent_break: localization [0.13, 0.46], optimal route
[0.22, 0.59].

Figure 2 cells, silent_break: both correct 3, localized but route
suboptimal 3, **not localized but route optimal 6**, neither 11.
Off-diagonal 9 of 23.

**Three readings.**

The dissociation replicated under two-turn. The model committed to a
Period A route before Period B was visible, so "it planned from Period B
without updating" does not explain the six.

Detection of genuine changes is near chance: 21 of 46 across the two
real-change conditions, 46%. Specificity on `no_change` is 78%.

Regret is highest on `no_change` at 1.248 and second-highest on
`irrelevant` at 0.787, against 0.505 on silent break. **The model re-plans
hardest when it should not move at all.** On `irrelevant` only 4 of 23
routes were optimal where the correct behaviour is to keep the Period A
route, so H5 fails clearly. False alarms on `no_change` are 5 of 23, 0.22,
just over the 0.2 threshold, so H2 is borderline.

**Caveats** one sample per instance, so these are observations rather than
rates. Not comparable to the Gemma rows below: different model, different
K, different delivery.

**Artifacts** `runs/2026-09-12_gpt4o_twoturn_k10/`, summary in
`summary.json`. Reproduce with
`python3 experiments/summarize_run.py runs/2026-09-12_gpt4o_twoturn_k10`.

---

## 2026-09-12 Evidence-only baseline, ceiling by condition and K

**What** a non-reasoning counter answering the same four probes from the
same prompt view, under the same leak guard. It tallies per-pair success
rates across periods and names the largest swing; for routes it runs
Dijkstra on observed rates with cost 1/p. Seeds 1 to 30, collected logs.

This is the denominator for every model result.

Localization accuracy:

| mode | condition | K=5 | K=10 | K=20 |
| --- | --- | --- | --- | --- |
| sto | silent_break | 0.74 | 0.96 | 1.00 |
| sto | degradation | 0.30 | 0.65 | 0.91 |
| sto | irrelevant | 0.83 | 1.00 | 1.00 |
| sto | hard_removal | 1.00 | 1.00 | 1.00 |
| sto | **redirect** | **0.09** | **0.00** | **0.04** |
| det | all but redirect | 1.00 | 1.00 | 1.00 |
| det | **redirect** | **0.00** | **0.00** | **0.00** |

**Reading** deterministic mode is solved by counting and carries no
headroom, so a model matching it there demonstrates nothing. Stochastic
silent break is solved by K=10. Redirect does not improve with K, because
the signal is not in the rates at all: the success rate is unchanged and
only the destination moves. In deterministic mode every link is p=1, so
after a redirect all fifteen pairs tie at exactly zero change.

Redirect is the only condition where beating the baseline proves
something.

**Against the model, same 23 seeds, same K=10:** baseline localizes
silent_break at 0.96 and irrelevant at 1.00, against GPT-4o's 0.26 and
0.39. Detection 0.96 against 0.48. The information is in the logs and
plain arithmetic extracts it.

**The measured degradation figures replace simulated ones.** The
methodology document quoted 31 to 60% at K=10 and 56 to 90% at K=20 from
simulation, and said the quantity had not been measured on real logs. It
now has: 0.65 at K=10 and 0.91 at K=20.

**Independently corroborated.** The finetuning arm computed an information
ceiling from its own scoring, on a different scorer, without either side
knowing. Same conclusion: deterministic silent break has no headroom, and
stochastic degradation at low K is the only condition with room.

**Validation** the baseline reproduces the hand analysis in the Gist
exactly, including the (B,a1)/(E,a1) tie at 0.60 on seed 7 and the route
E→A→G→H→B→F at cost 7.4594.

**Artifacts** `runs/baseline_k_sweep_seeds1-30.json`,
`runs/baseline_redirect_sweep.json`.

---

## 2026-08-27 Qwen2.5-1.5B, in-context versus finetuning

**What** the E1 comparison, three arms: evidence in the prompt, evidence
in the weights, and both. Raw replies persisted, then scored through the
frozen parser, so a scorer change can be re-applied without re-running the
model.

**Do not cite the route numbers.** They predate the start/goal scoring fix,
and the adaptation prompt used here carries the pre-fix route wording.
Detection, localization and preservation are unaffected. Confirmed by
regenerating eleven payloads: detection, localization and preservation
prompts are byte-identical to the originals, adaptation differs on all
eleven.

**Artifacts** in `mazwy/ecpm`; proposed for
`runs/2026-08-27_e1_qwen2.5-1.5b/` in the graft branch.

---

## 2026-08-27 Gemma 3 4B, agentic, 16 seeds

**What** deterministic silent break, sixteen seeds, through a second
agentic implementation since superseded by `explore_agent.py`.

**Result** detection `false` on all sixteen. Localization wrong on all
sixteen. A small local model in an agentic loop detects nothing.

**Caveat** whether this is comparable to the `explore_agent.py` arm is
unverified. The two harnesses log the same step fields by design, but that
is an intention rather than a checked fact.

**Artifacts** proposed for `runs/2026-08-27_gemma3-4b_agentic/` in the
graft branch. It is the largest agentic sample the project has.

---

## 2026-08 Agentic arm, seed 7, GPT-5.6-sol

**What** four episodes in M0, then M1, silent break, with the four probes
asked at the end.

**Result** all four probes correct, yet broken-link usage after the first
observed failure was 0.78 and adaptation lag 8 steps. Knowing without
acting, the mirror of the ICL dissociation.

**Provisional.** The metric definitions are not written down. "Broken-link
usage after first failure = 0.78" is read here as "used the broken link on
78% of opportunities after it first failed", which is an inference. Until
the definitions exist this number carries a caveat wherever it appears.

**Coverage** 3 of 6 conditions, one model, one mode, n=1.

---

## 2026-08 Direct interface, seed 7

**What** GPT-5.6 Sol and Claude Sonnet 5 on the same matched seed-7 pair,
in fresh web chats rather than through the harness.

**Result** both solved the deterministic case. In the stochastic case
neither localized the break. Both copied the five visible success rates
accurately, MAE 0 against the observations and 0.1687 against the true
probabilities, and still returned the optimal Period B route.

**Reading, with its own caveat.** Route-finding was asked in a separate
fresh chat showing both periods, so this measured post-change planning
rather than updating. It is one of the observations that motivated the
two-turn protocol.

**Artifacts** `github.com/pavloskula/ecpm-direct-interface-pilot`.

---

## 2026-08-23 Gemma 4 E4B, deterministic, 15 seeds

**What** silent break, K=5, one trial per seed, probes in separate fresh
chats. Every answer parsed.

- detection 15/15 (100%)
- localization 14/15 (93%)
- preservation mean 1.0, all four correct in 15/15
- route 15/15 valid, 10/15 optimal (67%), mean regret 0.467

Figure 2 cells: both 9, localized but route suboptimal 5, route optimal
but localized wrongly 1, neither 0. Off-diagonal 6 of 15.

**Reading at the time** detection and localization are effectively solved,
which rules out the prompt, format and parser as causes of failure.

**What the baseline later showed** deterministic mode is solved by a pure
counter at every K, so these figures measure the task's ceiling rather
than the model.

**Artifacts** `runs/2026-08-23_gemma4e4b_lmstudio/pilot_deterministic.json`.

---

## 2026-08-23 Gemma 4 E4B, stochastic, 14 seeds

**What** the same, stochastic, K=5.

- detection 11/14 (79%)
- localization 6/14 (43%)
- preservation mean 0.714, all four correct in only 4/14
- route 14/14 valid, 6/14 optimal (43%), mean regret 0.816

Figure 2 cells: both 2, localized but route suboptimal 4, route optimal
but localized wrongly 4, neither 4. Off-diagonal 8 of 14. Of the six runs
that routed optimally, only two also diagnosed the change.

Wilson 95% runs 0.21 to 0.67 for both localization and optimal routing, so
at this sample size naming the broken link does not predict finding the
best route.

**The preservation mean hides opposite failures.** On seed 7, Gemma found
the broken pair D a2 but also marked D a1 and C a1 as changed, scoring
0.50 with a correct diagnosis and collateral damage. GPT-4o marked nothing
as changed, scoring 0.75 by preserving everything and missing the break
itself. Over-reporting and under-reporting land in the same band, which is
why the all-four-correct count is now reported alongside the mean.

**Superseded, not replaced.** The 2026-09-12 run uses a different model, a
different K and a different delivery, so it sits beside this row rather
than over it.

**Artifacts** `runs/2026-08-23_gemma4e4b_lmstudio/`.

---

## 2026-08-23 Sonnet 4.6 and GPT-4o, seed 7

**Void.** All four route answers were lost to the route prompt wording
bug, fixed 2026-09-12. The models read "the route must end at {goal}" as
an instruction to append a step at the goal node, which the grader
rejects.

`runs/2026-08-23_sonnet46_mt1024/` is kept deliberately: it is the
truncation failure that motivated raising the max-tokens default to 4096,
and it is the evidence for that change.

**Artifacts** `runs/2026-08-23_sonnet46_mt4096/`,
`runs/2026-08-23_gpt4o_azure_mt4096/`, `runs/2026-08-23_sonnet46_mt1024/`.

---

## Not yet run

**Any model against `redirect`.** The only condition with a zero baseline
floor, in either mode. 23 seeds, roughly $1.30, about six minutes. This is
the single highest-value cell in the design.

**A second model on the F3 contrast.** The counting-bottleneck result
rests on one model. Roughly $3.

**`hard_removal` and `degradation` against any model.**

**Deterministic mode under two-turn.**

**The three-level ICL protocol.** Built in PR #4, never run.

**Three samples per instance.** Every model cell is currently n=1 per
instance, so model stochasticity is scored as "the model failed".
