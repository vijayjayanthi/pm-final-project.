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

