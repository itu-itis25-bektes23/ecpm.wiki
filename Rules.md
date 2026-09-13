# Standing rules

Methodological commitments made once and applied to every result. They are
here rather than in a single meeting's entry because they outlive the
meeting that set them.

Changing one is a decision and gets an entry on [Decisions](Decisions).

---

## What may not be claimed

**No claim that a model "cannot localize" unless the evidence-only
baseline reaches 0.8 or higher on the same instances.** If the baseline
also fails, the logs do not contain the answer, and the result describes
the limits of the evidence rather than the model.

This is now enforceable rather than aspirational: `ecpm_baseline.py`
computes the baseline on the same prompt view, under a runtime guard that
rejects any evaluator field.

**No ranking of models.** Three seeds, or twenty-three, cannot separate a
real difference from the luck of the graphs drawn.

---

## When a verdict counts

**A verdict is valid only if it holds in both deterministic and stochastic
modes.** If it holds in one, it is labelled mode-specific. The two modes
make different demands of a model.

**An instance counts only if every asked probe parsed.** A truncated or
malformed answer does not reflect a model's world model, and counting it
mixes format failure into the reasoning score. Unparsed instances are
reported separately, never silently dropped.

---

## How numbers are reported

**`n` is attached to every cell.** A cell without its n cannot be read.

**Cells with n in the tens carry an interval, not a point claim.** At
n=14 the Wilson interval runs roughly 0.21 to 0.67, which cannot support a
threshold of 0.8 or 0.2. Hypotheses are stated as contrasts between
conditions rather than as point thresholds.

**Preservation is reported as the mean and the all-four-correct count
together.** The mean hides opposite failures: on seed 7, a correct
diagnosis with collateral damage scored 0.50 while marking nothing as
changed scored 0.75.

**Numbers in documents are generated, not transcribed.** Every reported
figure needs a script that produces it and an artifact that holds it.

**A claim taken from a team document rather than from code in the tree is
cited to that document and marked provisional until the definition behind
it is written down.**

---

## What the probes measure

**Single-turn delivery measures planning, not updating.** A model shown
both periods at once can route around a break it never noticed. Only the
two-turn form, which takes a Period A route before revealing Period B,
licenses the word "updating".

**Self-consistency preservation is scored against the model's own Period A
beliefs**, not against ground truth. It is the only probe in the battery
that does so. Tolerance was frozen before results: destination must match
exactly, probability within ±0.15 stochastic and exact deterministic.

**On restraint instances, adaptation measures restraint rather than
re-planning.** Where an edit is real but does not move the optimal route,
a stale plan scores regret 0.0, so adaptation cannot separate correct
restraint from ignoring the change. Detection, localization and
preservation stay fully informative there.

---

## The freeze

**Schema 2.1 is frozen at `5318c3e`.** Artifacts are valid only if
produced against that tree, and each records `frozen_sha`, `git_head` and
`pinned_to_freeze`.

**Changes above the freeze must be additive.** Emit a new field only for
the case that needs it, so existing records stay byte-identical.
`redirect` is the worked example: `change.new_edge` appears only on
redirect instances, and the shipped examples still regenerate exactly.

`test_resource_mdp.py` checks this. If it reports the examples are stale,
a change was not additive.

---

## Engineering rules that came from mistakes

**A check that has only ever passed has been run, not tested.** When
adding one, damage a passing input and confirm the check fails and names
the guard that caught it.

**Nothing examined must not score as a pass.** An empty input and a clean
result need different exit states. The baseline returns `could_not_run`
rather than `detection: false` for this reason. A test that skips a
missing fixture and still prints PASS has the same defect, and one did.

**Verify by content, not by the absence of an error.** Patches fail
quietly, merges drop fixes while reporting success, and pushes report
success on empty branches. All three happened.

**Read the surrounding code, not just the flagged line.** Two static
analysis fixes would have introduced worse bugs than they closed: one
would have hung a loop forever, another raised `None`.
