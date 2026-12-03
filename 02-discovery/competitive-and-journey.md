# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** The frontline coordinator/dispatcher trying to dispatch vehicles to the driver and a three-year delivery driver who completes dozens of stops a day, often outdoors and one-handed.
- **Goal, what is this user ultimately trying to achieve?:** To confirm each delivery quickly and move to the next stop without fighting the app.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Marking a stop delivered takes three taps across three screens, in the rain, at a doorstep, with a package in hand, so he now texts his dispatcher instead (UXR-01, BUG-2055).
- **External tools, the outside platforms or tools the user is forced to use:**
  - A WhatsApp group as "the real system." When a dispatcher reassigns a route, the driver doesn't see it for 10-15 minutes, so the dispatcher uses WhatsApp to reach drivers directly (UXR-02, BUG-2044). It skips the app's slow sync and is the only documented way dispatch time is cut.
  - Acting on texts instead of the board. Drivers text the dispatcher that a stop is done (UXR-01), and the dispatcher board lags 20-60 minutes behind reality (UXR-09, BUG-2072). The dispatcher has to treat the text as the working record.
  
**The process, the 3 to 5 manual steps the user takes to get the job done:** 

 - Text the dispatcher that the stop is done (UXR-01). The channel is described only as texting.
 - The dispatcher reads the message and either updates the record manually or relies on the text as the working record.
 - The driver moves to the next stop, leaving the app's status for that stop unchanged.

 **Core frustration, the exact moment the process feels most “broken”:** 
 - Dispatchers can't rely on the app as the source of truth, in either direction. What they do in it doesn't reach drivers in time, and what drivers do doesn't reach their board in time.

** The moment it feels most broken **
- Right after reassigning a route, when the dispatcher has no way to know the driver has seen the change.

    In his words: "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system." (UXR-02, fleet dispatcher) 

**Three conditions combine at that moment:**

Physical constraint: one hand is occupied, so a multi-screen flow becomes a real task.
Environmental pressure: rain and a doorstep mean he has to finish quickly.
Time-to-value gap: the system's intended path is slower than the improvised one.

**The evidence, a specific quote or behavior from the research that proves this:**
- Observed behavior: he has replaced the in-app completion action with a text message to his dispatcher. This is the strongest form of evidence, because it is something he does, not just something he says.

** Corroborating Evidence **
- BUG-2044 (Critical): reassignments take 8-15 minutes to reach the driver app, with no push notification on route change, so drivers act on stale routes.
- UXR-09, night-shift dispatcher: "A stop shows 'in progress' when it was delivered an hour ago. I can't trust the board."
- BUG-2072 (Medium): driver status changes lag 20-60 minutes on the dispatcher dashboard.
- Behavior: the WhatsApp group is the actual coordination channel, and it is a stronger signal than the complaints, because it shows the workaround is already in daily use.


 **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** file:///Users/vijay.jayanthi1/Downloads/future-state-journey.html

