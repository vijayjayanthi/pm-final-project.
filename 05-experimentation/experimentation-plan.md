# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Hypothesis
overview
If coordinators complete compliance on one screen with pre-filled values and a single submit, median compliance time will fall from 14.6 min to 5 min or less and in-app completion will rise, without compliance accuracy dropping below baseline.

## What we are testing
Whether the one-screen checklist changes behavior (more coordinators complete compliance in-app) and speed, at no cost to accuracy. We are not testing the daily report, the handoff wizard, or anything driver-facing.

## Control and variant
- **Control:** the current compliance flow, unchanged.
- **Variant:** the one-click checklist, with 6 pre-filled values, 2 manual judgment checks (Pass/Fail), and a single submit.

## Design
- **Unit and assignment:** randomize by coordinator within each of the 3 pilot accounts, 50/50. If coordinators in an account share a shift or team and are likely to compare notes, randomize by team or shift instead to limit contamination. The number of coordinators is unknown, so [N] per arm is open.
- **Timeline:** weeks 1-2 baseline with everyone on the current flow, weeks 3-5 live experiment, and a read-out at the end of week 5.
- **Instrumentation:** timestamps for open, submit, edits, and fails in both arms. This must be built before week 1 or there is no baseline.
- **Fairness:** both arms stay subject to the same compliance requirements, so control users are never exempted from checks.

## Metrics and guardrails (thresholds are proposals)

| Role | Metric | Baseline | Target |
|---|---|---|---|
| Primary | In-app compliance completion rate | [X%] | Variant above control by [N] points |
| Secondary | Median compliance step time | 14.6 min | 5 min or less |
| Secondary | E2E dispatch workflow completion rate | [X%] | Variant above control |
| Guardrail | Compliance accuracy (required checks correct and on time) | [X%] | No worse than control by more than [2] points; never below baseline for 2 consecutive weeks |
| Guardrail | Silent submit failures | 0 | 0 |
| Early warning | Workaround rate (dispatcher-closed checklists) | [X%] | At or below control |
| Early warning | Rubber-stamp rate (all pre-filled values unedited, submit under [N] s) | [X%] | No spike |

## Shipping criteria



_____
