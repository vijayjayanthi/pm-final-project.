# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | One click Complaince checklist for Frontline coordinator |
| Goal | Conversion |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Conversion, Currently there is partial adoption of the app and with this launch , we make more users adopt the tool and bring back the compliance metric to good value
- **Target audience:** Frontline coordinators, Drivers

## Launch Tier
- **M, Targeted**, Target Audinece are established and needs a targeted comms /trainings

## Channels
1. **Owned: onboarding and training activities**
2. **Earned: _(not filled in)_**
3. **Paid: _(not filled in)_**

## Enablement & Assets
_(not filled in)_

## Ownership, Budget & Timeline
- **Ownership & budget:** PM owns the content. Comms manager is responsible for launch communications, demo videos and training materials. Engineering is responsible for support
- **Timeline:** Week 1 : cooms and awareness
Week 2: demos and trainings
Week 3: rollout
Week 3-5: Hypercare

## Success Metrics
- **Metrics:** Time for E2E dispathc
- **Bad signal to watch for:** Dispathc time increases, Workarounds, loop holes being emplyed
- **Likely post-launch decision:** iterate

## Go-to-market summary

Launch Plan Pressure Test: One-Click Compliance Checklist
RouteLogic Velocity · Tier M targeted launch · Pilot: 3 accounts, 4 weeks
Pressure Test
1. Does the audience follow from the goal? Partly.
• The goal is conversion, so the real audience is the coordinators who are not yet using the checklist (non-users and partial users), not "frontline coordinators" as a block. Week 1 "comms and awareness" is the awareness default, aimed at people who may already know the product.
• Drivers are the weak link. The feature as scoped (B1, PRD) is coordinator-facing, so a driver audience dilutes the message unless drivers have a task in it.
• The plan is missing the people who make adoption stick: the dispatch supervisors or ops leads at each account who set the team's habits.
• The pilot is 3 accounts over 4 weeks, so the audience is those accounts only, not coordinators generally.
2. Is tier M honest? Probably right for reach, undefined for impact.
Three known accounts is a small reach. Revenue exposure is the open question: the research names one renewal at risk (UXR-10) and one enterprise account evaluating a competitor (UXR-04). If either is a pilot account, M undersizes the stakes. Tier on users reached × revenue at stake, and add an explicit re-tier gate before GA (weeks 5-8).
3. Do the channels reach this audience?
• Owned onboarding and training: reaches coordinators if sessions fit their shift. It misses drivers, who are outdoors and one-handed and keep paper backups. Reach them through a dispatcher or team-lead cascade, a pre-shift huddle, or a short video dropped into the WhatsApp group they already run (UXR-02).
• Earned [channel 2]: won't work. PR or press doesn't reach 3 established accounts. Replace it with customer champions who give peer proof inside their own teams.
• Paid [channel 3]: won't work. Ads can't target 3 named accounts, so drop it and its budget line. The CS lead's direct account contact is the right third channel.
4. Does every activity have an owner, and are gaps surfaced? No.
• The CS lead on the team has no role, though someone has to run the sessions (the comms manager produces materials but doesn't deliver them).
• Nobody owns metric monitoring or the go/no-go call.
• Engineering "support" has no named person, response time, or hypercare rota, and the same two engineers are building the feature.
• Instrumentation is unowned, and the PRD needs it to measure anything.
• [enablement] is blank, and no budget is stated at all.
• Roles are named but not people.
• Timeline conflict: rollout in week 3 only works if the build is done and tested by the end of week 2.
5. Do the metrics match the goal? No.
• "Time for E2E dispatch" is a speed metric. The goal is adoption plus compliance, so it is a supporting metric, not the primary one.
• The compliance guardrail is missing, so a fast but sloppy rollout would look like success.
• Both bad signals are unactionable as written. "Dispatch time increases" has no threshold, and "workarounds and loopholes" has no measurement.
Rewritten Plan
Goal: By end of week 5, [N]% of coordinators at the 3 pilot accounts complete compliance in-app (baseline [X]%). Median compliance step is 5 min or less (baseline 14.6, proposed target), and compliance accuracy stays at or above baseline.
Audience:
• Primary: coordinators at the 3 pilot accounts, segmented into non-users and partial users.
• Multiplier: each account's dispatch supervisor or ops lead.
• Drivers: a heads-up only, assuming no driver action is required.
Tier: M for the pilot, with a re-tier decision at the GA gate.
Channels
Channel
Reaches
Owner
When
Account announcement and supervisor briefing
Supervisors
CS lead
Week 1
Live demo plus short demo video
Coordinators
Comms manager (assets), CS lead (delivery)
Week 2
Video in the account's existing WhatsApp group and pre-shift huddle
Drivers
CS lead via supervisors
Week 2-3
Customer champion at each account
Peers
CS lead
Week 3-5
Hypercare office hours
Coordinators
CS lead, with engineering triage
Week 3-5
Timeline and Exit Criteria
• Week 1: announce and capture baselines before launch.
• Week 2: demos and training, with the build tested.
• Week 3: rollout.
• Weeks 3-5: hypercare, with a PM go/no-go review at the end of week 5.


Decisions Still Needed
1.  Names for each role, and the CS lead's formal role.
2.  Pilot account details (size, renewal status) to settle the tier.
3.  Budget, even if it is zero.
4.  Engineering hypercare response time and who is on call.
5.  Who builds the instrumentation, and by when.
6.  The baseline figures in brackets.
_____

## Success dashboard



| KPI | Type | Baseline | Target | Measurement window |
|---|---|---|---|---|
| In-app compliance completion rate | Primary | [X%] | [N%] by end of week 5 | Baseline in week 1; weekly, weeks 3-5 |
| E2E dispatch workflow completion rate (assignment to compliance, handoff, daily report) | Primary | [X%] | [N%], set from baseline | Weekly, weeks 3-5; final read at week 5 go/no-go |
| Median compliance step time | Supporting | 14.6 min | 5 min or less (proposed) | Weekly, weeks 3-5; trigger if more than 10% above baseline in any week |
| Median E2E dispatch time | Supporting | [X min] | At or below baseline | Weekly, weeks 3-5 |
| Compliance accuracy (required checks correct and on time) | Guardrail | [X%] | At or above baseline, every week | Weekly, weeks 3-5; any drop pauses expansion |
| Workaround rate (checklists closed by a dispatcher instead of the coordinator) | Early warning | [X%] | At or below baseline and falling week over week | Weekly, weeks 3-5 |
| Rubber-stamp rate (submits with all pre-filled values unedited in under [N] s) | Early warning | [X%] | No spike versus first week after rollout | Weekly, weeks 3-5 |
| Coordinators with at least one in-app checklist | Adoption breadth | [X of N] | [N%] of pilot-account coordinators | End of week 3, then end of week 5 |
