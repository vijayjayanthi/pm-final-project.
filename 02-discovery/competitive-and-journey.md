# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A three-year delivery driver who completes dozens of stops a day, often outdoors and one-handed.
- **Goal, what is this user ultimately trying to achieve?:** To confirm each delivery quickly and move to the next stop without fighting the app.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Marking a stop delivered takes three taps across three screens, in the rain, at a doorstep, with a package in hand, so he now texts his dispatcher instead (UXR-01, BUG-2055).
- **External tools, the outside platforms or tools the user is forced to use:** Arrive at the stop with a package in one hand, often in poor weather (UXR-01).
Skip the in-app flow. Marking a stop delivered takes three taps across three screens, with no single-tap completion (BUG-2055).
Text the dispatcher that the stop is done (UXR-01). The channel is described only as texting.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** Text the dispatcher that the stop is done (UXR-01). The channel is described only as texting.

The dispatcher reads the message and either updates the record manually or relies on the text as the working record.

The driver moves to the next stop, leaving the app's status for that stop unchanged.
- **Core frustration, the exact moment the process feels most “broken”:** At the doorstep, in the rain, with a package in one hand, when he has to choose between the app and his dispatcher's phone number.

In his words: "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (UXR-01, BUG-2055)

Three conditions combine at that moment:

Physical constraint: one hand is occupied, so a multi-screen flow becomes a real task.
Environmental pressure: rain and a doorstep mean he has to finish quickly.
Time-to-value gap: the system's intended path is slower than the improvised one.
- **The evidence, a specific quote or behavior from the research that proves this:** Observed behavior: he has replaced the in-app completion action with a text message to his dispatcher. This is the strongest form of evidence, because it is something he does, not just something he says.

Corroborating Evidence
Bug report (BUG-2055, High): "Mark delivered" requires 3 taps across 3 screens, with no single-tap completion. It is described as the top frontline complaint and as driving off-platform workarounds. This confirms the quote is a documented product behavior and not one driver's opinion.
Buried core actions (BUG-2079, Medium): Start Route and Mark Delivered sit 2-3 levels deep after recent feature additions, with no configurable home screen. This explains why the flow is long.
Focus group (UXR-12): all seven drivers said the speed of core actions matters more than any new feature. This shows the preference is shared.
Same pattern elsewhere (UXR-11): a six-year driver says the "start route" button used 30 times a day is now buried under features he has never touched, which suggests the friction affects the core workflow broadly.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** file:///Users/vijay.jayanthi1/Downloads/future-state-journey.html

Future-State Journey: Diego at the Doorstep
Product initiative brief, December 1, 2026

Arrive and see the next stop
Replaces buried actions
Capture proof of delivery
Replaces silent upload failures
Complete in one tap
Replaces the three-screen flow
Sync and move on
Replaces stale status
Context
Persona: A three-year delivery driver who completes dozens of stops a day, often outdoors and one-handed.

Goal: To confirm each delivery quickly and move to the next stop without fighting the app.

Friction: Marking a stop delivered takes three taps across three screens, in the rain, at a doorstep, with a package in hand, so he now texts his dispatcher instead (UXR-01, BUG-2055).

Strategy: Reclaim operational simplicity by stripping away legacy noise and ensuring the tool is the fastest for everyday work.

Value proposition: For fleet operators and last-mile delivery teams who need to coordinate drivers, dispatchers, and customers in real time, [Product] is a route management and delivery execution platform that connects dispatch decisions to the doorstep and turns every delivery into actionable operational data. Unlike generalist logistics suites that bury frontline users in features, it pairs best-in-class administrative reporting with a driver experience built around the few actions that matter most.

Journey at a glance
Stage	Name	Pain point removed
1	Arrive and see the next stop	Buried actions
2	Capture proof of delivery	Silent upload failures
3	Complete in one tap	Three-screen completion flow
4	Sync and move on	Stale status on the dispatcher board
Internal State refers to the driver’s mindset at each stage.

Stage 1: Arrive and see the next stop
User Action
Opens a lean home screen → sees the current stop instantly.
Internal State
Sees one clear next step → stays focused, not overwhelmed.
Pain Point Addressed
Core actions moved to top level → ends hunting through buried menus (BUG-2079).
Stage 2: Capture proof of delivery
User Action
Takes the photo one-handed → app queues and retries the upload automatically.
Internal State
Sees a clear “saved” confirmation → stops retaking photos out of doubt.
Pain Point Addressed
Retry queue plus confirmation → fixes silent failures on weak signal (BUG-2061).
Stage 3: Complete in one tap
User Action
Taps “Delivered” once → the stop closes without leaving the screen.
Internal State
Confident, still holding the package → no reason to text anyone.
Pain Point Addressed
Single-tap completion → replaces three taps across three screens (BUG-2055).
Stage 4: Sync and move on
User Action
Next stop appears automatically → keeps his momentum.
Internal State
Trusts the record is updated → stops double-reporting to the dispatcher.
Pain Point Addressed
Faster status sync → ends stale “in progress” stops on the board (BUG-2072).
Competitive advantages over the manual workaround (texting)
Faster than a text: One tap → beats composing and sending a message at the doorstep.
Structured record: Stop ID, timestamp, and proof captured automatically → no free-text guesswork.
No human relay: Dispatcher board updates directly → no one re-enters statuses by hand.
Caveat
This is a target state. Stages 2 and 4 depend on closing the photo-upload and sync-latency defects, and the speed advantage in stage 3 should be tested against real texting time before it appears in external messaging.
