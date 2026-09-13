Welcome to the ecpm wiki!
# ECPM

Can a frozen LLM infer an environment's transition structure from observation
logs alone, and replan after a hidden change?

Code, environment, interface contract and conventions live in the
[repository](https://github.com/itu-itis25-bektes23/ecpm). Start with its
README.

## What this wiki is for

Two things, and nothing else.

**[Decisions](Decisions)** what was decided, when, by whom, and what it
reversed.

**[Results](Results)** every run that produced numbers, with the artifact
that holds them.

**[Rules](Rules)** standing methodological commitments: what may not be
claimed, when a verdict counts, how numbers are reported. These outlive
the meeting that set them, which is why they are not buried in one
decision entry.

## What this wiki is not for

**Nothing that describes the code.** The environment, the four probes, the six
interventions, the interface contract, the seed criteria, the conventions:
all of that is in the repository, where CI checks its links and a pull request
reviews its changes. A wiki has none of that.

The rule is simple. **If it can go out of date when the code changes, it
belongs in the repository.** A copy here would be a second version with no way
to tell which is current.

That is not hypothetical. The seed-eligibility paragraph in the methodology
document said only seeds 13 and 25 qualified. That was true before commit
`651f8d7`, after which 23 qualified. The prose and the generator disagreed for
three weeks and nobody noticed, because the prose lived somewhere the code
could not reach it.

## Where things live

| what | where |
| --- | --- |
| environment, parser, harness | repository root |
| interface contract | `docs/INTERFACE.md` |
| seed criteria and the run set | `docs/SEED_SELECTION.md` |
| proposed claim and hypotheses | `docs/PAPER_SPINE.md` |
| conventions | `CONTRIBUTING.md`, `AGENTS.md` |
| run artifacts | `runs/`, one directory per run |
| what was decided | this wiki, Decisions |
| what was measured | this wiki, Results |
| standing rules | this wiki, Rules |
