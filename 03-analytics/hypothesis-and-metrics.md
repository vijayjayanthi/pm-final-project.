# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
**Role , who you are solving for (from M2):**
- A three-year delivery driver who completes dozens of stops a day, often outdoors and one-handed.
  
**Goal , what this user is ultimately trying to achieve:**
- To confirm each delivery quickly and move to the next stop without fighting the app.
  
 **Friction / moment of misery , the specific pain blocking their goal:** 
- The frontline coordinator takes about 14 mins to dispatch a route and needs to navigate multiple screens and work around the systems to get the truck going. Compliance is missed and efficiency is lost.
  
 **Current workaround , the external tool or manual process they rely on (M2):**
- A WhatsApp group as "the real system." When a dispatcher reassigns a route, the driver doesn't see it for 10-15 minutes, so the dispatcher uses WhatsApp to reach drivers directly (UXR-02, BUG-2044). It skips the app's slow sync and is the only documented way dispatch time is cut.
- Acting on texts instead of the board. Drivers text the dispatcher that a stop is done (UXR-01), and the dispatcher board lags 20-60 minutes behind reality (UXR-09, BUG-2072). The dispatcher has to treat the text as the working record.Arrive at the stop with a package in one hand, often in poor weather (UXR-01). Skip the in-app flow. Marking a stop delivered takes three taps across three screens, with no single-tap completion (BUG-2055). Text the dispatcher that the stop is done (UXR-01). The channel is described only as texting.
  
 **Problem Hook , your one-sentence framing of the business crisis (M1):**
- A reliable routing platform and app that drivers will actually use.
  
 **Value Proposition , the outcome your initiative promised to deliver (M1):**
- For fleet operators and last-mile delivery teams who need to coordinate drivers, dispatchers, and customers in real time, [Product] is a route management and delivery execution platform that connects dispatch decisions to the doorstep and turns every delivery into actionable operational data. Unlike generalist logistics suites that bury frontline users in features, it pairs best-in-class administrative reporting with a driver experience built around the few actions that matter most.

## Read your data snapshots

**Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:**

-It doesn’t directly match the M2 moment of misery documented in the repository. The M2 summary highlights hard-to-reach delivery actions, crashes and route loss, failed proof-of-delivery uploads, and delayed synchronization—not scheduling. So treat the 42% as a separate discovery question: Are coordinators avoiding scheduling because it’s difficult or irrelevant to their daily work, or because they only need it periodically?
  
 **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:**

- The workflow data supports the coordinator’s friction, but it doesn’t confirm a specific manual workaround documented in M2. The M2 summary describes coordinators bypassing difficult or unreliable workflows, including hard-to-find compliance-related actions, but the journey-map responses for external tools and manual steps are still blank. (M2 synthesis, journey map)

- The strongest match is Compliance Checks: completion falls from 71% after route assignment to 48%, and the task takes 14.6 minutes versus a 3-minute benchmark. That is consistent with the M2 finding that administrative tasks can be hard to find and navigation complexity encourages workarounds. The drop to 31% at shift handoff and 18% at daily reporting suggests later workflow steps are also difficult or costly.

- So the data makes it plausible that the coordinator avoids parts of the digital workflow—but it doesn’t establish why they drop off or which workaround they use. To confirm that, add the specific manual steps and tools from interviews or observation to the M2 journey map.


**Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:**

- Most direct friction cell: Driver × Compliance — CSAT 2.8. While not literally proof of delivery, Compliance represents the same frontline burden: a low-trust, cumbersome administrative workflow that slows core delivery work and encourages workarounds.
- A close second: Driver × Scheduling — 1.9. This is the lowest score in the heatmap and reinforces that the driver experience becomes burdensome outside essential route execution.
- The persona mapped here is a three-year delivery driver completing stops in difficult field conditions. Its M2 moment of misery—“Mark delivered” requiring three taps across three screens—is operationally reflected by weak CSAT for Compliance and Scheduling: essential work is competing with disliked administrative features.

- The NPS collapse from +18 to −12 is a strong urgency signal for the M1 Problem Hook. It shows the problem is no longer isolated usability friction:

- Daily workaround time rose from roughly 9 to 31 minutes.
- Accounts citing complexity as a churn reason increased from 1 of 8 to 4 of 5.
- The 2.8 Compliance and 1.9 Scheduling CSAT scores show frontline dissatisfaction is measurable.
- Core dispatch remains relatively healthy at 4.3, indicating the platform can deliver value; the issue is whether drivers can complete less-visible workflows quickly and reliably.
- The “−12” result also needs to be stated consistently as Coordinator NPS fell 30 points, from +18 to −12. That trend justifies urgency because it connects a daily workaround problem to retention and enterprise churn.

## Step 3 · Craft your hypothesis

**Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:**

- The M2 synthesis reports frontline workarounds because essential actions are hard to find: “Mark delivered” takes three taps across three screens, and reporting a failed delivery is difficult to find. These are findings summarized in the repo, not verbatim interview quotes. The synthesis is frontline-focused; it does not establish that these exact comments came from coordinators specifically. (M2 synthesis)
  
**Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:**
- In the coordinator workflow snapshot, completion falls to 48% at Log Compliance Checks, 31% at Shift Handoff, and 18% at Daily Report. Compliance takes 14.6 minutes vs. a 3-minute benchmark. The account snapshot adds 31 minutes lost daily to manual workarounds and 4 of 5 accounts citing complexity as a churn reason. Coordinator NPS appears to be −12, down from +18; I’m interpreting the snapshot’s “, 12” as “−12.”
  
**Persona , role, goal, and the friction you confirmed in the reconciliation steps:**
- Frontline fleet coordinator — assigns routes, checks compliance, and hands off daily operations. They want to complete dispatch accurately and on time. The confirmed friction is the long, low-completion digital workflow—especially compliance and later handoff/reporting—against a background of M2 findings about hard-to-find actions and frontline workarounds. The specific coordinator-level cause still needs validation with coordinator interviews or observation.
  
 **Problem you are solving , one sentence describing the specific friction this initiative removes:**
- Coordinators spend too long navigating and completing compliance, handoff, and reporting steps, so many do not finish the digital workflow and operations may rely on manual workarounds.
  
 **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:**
- More coordinators complete the dispatch workflow in RouteLogic, with less time lost to manual workarounds; if that improves frontline experience and confidence, it may reduce complexity-related churn risk and support retention. Treat the retention link as a hypothesis to test, not a proven causal effect.
  
 **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:**
- Coordinator end-to-end dispatch workflow completion rate in RouteLogic, tracked from route assignment through compliance, handoff, and daily report. The snapshot reports 18% daily-report completion as the current endpoint; confirm the cohort and denominator before using it as the formal baseline.
 
 **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:**
- Compliance accuracy/completeness, measured by the percentage of required checks completed correctly and on time. This initiative must not trade faster coordinator workflows for missed, inaccurate, or falsified compliance records.
  
 **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:**
- Use one to two complete operational cycles (at least 4 weeks) with enough accounts, coordinators, and shifts to compare behavior consistently. Proceed only if end-to-end workflow completion improves materially versus baseline, compliance accuracy remains stable, and manual-workaround time does not increase.
  
 **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** 
  - Based on M2 findings that essential frontline actions are hard to find and M3 data showing compliance takes 14.6 minutes versus a 3-minute benchmark, with only 18% completing daily reporting, I believe simplifying the coordinator compliance-to-reporting workflow for frontline fleet coordinators will improve end-to-end workflow completion and reduce manual workarounds. Success would be a 5-point absolute increase in end-to-end dispatch workflow completion, measured across at least 4 weeks; I will protect compliance accuracy/completeness and make a go/no-go decision after the decision window, scaling only if accuracy is unchanged or improved.
