# Strategic Discovery Map: RouteLogic Velocity

> Discovery groundwork for [`problem-hook.md`](./problem-hook.md). This map translates the stated risk—enterprise churn and coordinators working around the product—into testable opportunities. The source artifact provides qualitative problem framing, not validated prevalence or baseline metrics; treat items marked **Hypothesis** as questions to investigate, not established facts.

## Strategic outcome

**Protect enterprise retention and strengthen RouteLogic's position by making frontline delivery coordination reliably easier inside the product.**

The strategic bet is that reducing avoidable administrative effort and improving the accuracy of operational records will help coordinators complete time-critical work in RouteLogic, rather than splitting work across the product, spreadsheets, messages, or other tools.

## Discovery map

| Layer | Current understanding | What discovery must establish |
|---|---|---|
| Business risk | The problem-hook draft identifies enterprise churn and market-share loss as risks if adoption weakens. | Which accounts are at risk, how much the issue contributes to renewal decisions, and the cost of inaction. |
| Target users | Frontline fleet coordinators are the proposed primary persona; dispatchers, drivers, fleet operators, and customers are affected participants. | Which roles experience the greatest friction, who chooses/buys the platform, and how needs differ by fleet size and workflow. |
| Moment of misery | Workarounds may cause RouteLogic to miss usage or delivery information, leaving reports out of step with operational reality. | The exact workflow step where friction occurs, how often it happens, what triggers it, and which workarounds are used. |
| User need | Coordinators need to manage time-critical delivery work without excessive administrative effort, while keeping advanced tools accessible. | The highest-value job to make faster, the minimum information needed in the moment, and what must remain configurable. |
| Product opportunity | A focused coordination workspace could simplify common tasks and keep execution data connected to the workflow. | Whether a workspace addresses the root cause or merely hides complexity; validate with prototypes and workflow observation. |
| Desired outcome | More work completed in RouteLogic with records that reflect actual delivery operations. | Define measurable adoption, task-success, data-quality, and customer-retention indicators; establish baselines first. |
| Guardrails | Preserve delivery execution quality, driver usability, reporting integrity, privacy, and consent. | Confirm no gains in coordinator speed come at the expense of safety, accuracy, accessibility, or responsible data use. |

## Opportunity chain

1. **Business outcome:** reduce avoidable enterprise churn and protect competitive position.
2. **Customer outcome:** fleet operations remain coordinated and visible in one trusted system.
3. **User outcome:** frontline coordinators resolve routine and exception work with less effort and fewer tool switches.
4. **Product opportunity:** make the next best coordination action clear, capture information at the point of work, and keep advanced capabilities available without overwhelming common tasks.
5. **Evidence needed:** observe real workflows, quantify workaround frequency and effort, test solution concepts, and connect product behavior to account outcomes.

## Highest-priority discovery questions

### Understand the problem
- Walk me through the last delivery day when you had to leave RouteLogic to get work done. What happened immediately before and after?
- Which tasks require the most repeated entry, searching, or coordination? How much time and how many handoffs do they take?
- What information is captured outside RouteLogic, by whom, and why is it not captured in the system?
- When do reports diverge from operational reality, and what decisions are affected?
- How do these experiences differ between routine dispatch and exception handling?

### Understand the stakes and segment
- Which customer segments and roles encounter this friction most often?
- What evidence links the friction to lower adoption, renewal risk, or competitive displacement?
- What do coordinators, fleet operators, and buyers each consider a successful outcome?
- Which existing workflows or capabilities are essential and must not regress?

### Test the opportunity
- Does a focused workspace help coordinators find and complete common actions faster?
- Can the product capture accurate information naturally at the point of work, without extra administrative steps?
- Which advanced tools need to remain visible, configurable, or one step away?
- What is the smallest end-to-end workflow change that would eliminate a real workaround?

## Research plan

1. **Gather existing evidence:** review account feedback, renewal/churn reasons, support contacts, product usage, workflow completion, and data-quality signals. Segment results by account and user role where appropriate.
2. **Observe and interview:** shadow coordinators during routine dispatch and delivery exceptions; interview coordinators, drivers, and fleet operators. Ask for recent examples and artifacts rather than relying only on general opinions.
3. **Map the workflow:** document triggers, decisions, handoffs, system steps, workarounds, and information lost at each stage. Separate observed facts from interpretations.
4. **Prioritize opportunities:** score candidate pain points by user frequency/severity, strategic relevance, evidence confidence, reach, and delivery effort. Do not prioritize a feature solely because it appears complete or conventional.
5. **Prototype and test:** compare the current workflow with a focused-workspace concept. Measure task success, time, errors, comprehension, and whether participants still need a workaround.
6. **Validate in product:** run a limited pilot with a suitable customer cohort, agree on baseline and guardrails before launch, and evaluate behavior and customer outcomes over an appropriate period.

## Candidate measures (set baselines before targets)

- **Primary leading indicator:** share of targeted coordination tasks completed end-to-end in RouteLogic without a documented external workaround.
- **User outcome:** median time and completion rate for selected time-critical coordinator tasks.
- **Data-quality outcome:** completeness and timeliness of delivery/execution records, checked against an agreed operational source of truth.
- **Business outcome:** adoption and renewal/retention trend among exposed accounts, interpreted with customer feedback and other influencing factors.
- **Guardrails:** delivery success/on-time performance, task error or rework rate, driver burden, support contacts, and privacy/consent compliance.

These are candidate measures, not existing product metrics. Instrumentation, definitions, cohort selection, and baseline values need validation before setting a percentage target.

## Strategic prioritization

**Prioritize:** opportunities that remove a validated, recurring coordinator obstacle; improve completion in the core workflow; and preserve trustworthy execution data.

**Defer:** broad feature expansion, cosmetic changes, or advanced tooling without evidence that they address the observed friction or influence the strategic outcome.

**Privacy and consent:** treat as a non-negotiable guardrail and investigate any specific user or compliance risk. Do not present it as the primary roadmap bet unless discovery shows a direct connection to the stated problem or business risk.

## Decision gate

Proceed to a pilot only when discovery can answer:

- Who is affected, in which workflow, and how often?
- What workaround or administrative burden is being removed?
- What evidence suggests the issue matters to adoption or retention?
- What behavior should change, and how will it be measured against a baseline?
- Which guardrails must remain stable or improve?

If these remain unclear, continue discovery rather than committing to a broad solution. The strategic bet is supported only if a tested intervention improves in-product task completion and operational data quality without harming delivery outcomes or user trust.
