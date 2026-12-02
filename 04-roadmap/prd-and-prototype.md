# B1 One-Click Compliance Checklist, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Fleet coordinator

## 1. The Big Picture
- **Vision:** Let a frontline coordinator finish every required compliance check on one screen with one submit tap, so compliance stops being the slowest step in dispatch.
- **Press release:** RouteLogic Velocity turns a 14.6-minute compliance chore into a one-screen task. Today, the compliance step is the longest stage of the dispatch workflow, spread across screens and retyped from data the system already holds. People under time pressure route around it, which leaves the record incomplete and the dispatcher board out of date.

With One-Click Compliance Checklist, a coordinator opens one screen, reviews values already filled from the route record, answers the few checks only a person can judge, and submits with one tap. Nothing is skipped and nothing is passed automatically, so speed does not cost accuracy. The pilot target is a compliance step under five minutes.
- **Success metric:** Coordinator end-to-end dispatch workflow completion rate in RouteLogic, tracked from route assignment through compliance, handoff, and daily report. Baseline: [not yet measured]; target: [set from the pilot baseline].
- **Guardrail:** Compliance accuracy and completeness, measured as the percentage of required checks completed correctly and on time. Baseline: [X%]; it must not fall below baseline at any point in the pilot.

## 2. The Details
### User stories
- Story 1: Finish compliance on one screen As a frontline coordinator , I want all required
- checks on one screen with known data pre-filled, so that I complete the compliance step
- in minutes instead of 14.6.
- Given an assigned route, when I open the checklist, then all 8 checks appear on one
- screen: 6 pre-filled and 2 awaiting my input.
- With no edits, I reach the confirmation screen in 3 taps or fewer (2 manual inputs plus
- submit).
- Zero screen transitions occur between opening the checklist and submitting.
- Story 2: Correct a stale value As a frontline coordinator , I want to correct a pre-filled
- value in one tap, so that outdated data is never submitted as compliant.
- T apping a pre-filled value opens an inline editor with no screen change.
- An edited value shows an "Edited" tag, and the original is kept in the submission
- summary .
- The submitted record uses the edited value.
- Story 3: Know exactly what is blocking me As a frontline coordinator , I want clear
- feedback when I cannot submit or a submit f ails, so that I never believe a check is done
- when it is not.
- With any mandatory check unresolved, submit is blocked and shows how many
- checks need input.
- A f ailed submit shows a visible f ailure state and preserves everything I entered.
- A successful submit shows a confirmation with timestamp and time taken.
### Screens to build
- Screen 1: Dispatch Home (entry point)
- Page 2 of 6
- Header:
- "T oday's routes"
- Route card: route ID , vehicle, driver , stop count
- W orkflow status row: Compliance (Not started / Done), plus Handoff and Daily report
- shown greyed and not tappable (out of scope)
- Primary button, full width, 56 px high, in the thumb zone:
- "Start compliance checklist"
- Screen 2: Compliance Checklist (feature core)
- T op bar: back arrow , route ID
- Section "Pre-filled, review" (6 rows): check label, value, source tag (for example "From
- route record"), tap-to-edit affordance,
- "Edited" tag after a change
- Section "Needs your input" (2 rows): check label, P ass / F ail segmented control (48 px
- targets); selecting F ail reveals a required note field
- Sticky footer: status text ("2 checks need input" or "Ready to submit"),
- "Submit
- checklist" button (disabled until ready)
- F ailure banner slot above the footer:
- "Not submitted. Y our entries are saved on this
- screen.
- " with a "T ry again" button
- Screen 3: Confirmation (success)
- Success icon and headline "Compliance complete"
- Summary: route ID ,
- "8 of 8 checks complete"
- , number edited, number f ailed
- Submitted timestamp and time taken
- Primary button:
- "Back to dispatch" (returns to Screen 1 with Compliance marked
- Done)
### Functional requirements
- 1.Single screen: all 8 required checks are visible on one scrollable screen, with 0
- navigation steps between opening and submitting.
- 2. Pre-fill: 6 of 8 checks are filled from the route record, each shows its source, and each
- is editable in 1 tap.
- 3. One-tap submit: from a fully resolved checklist, 1 tap submits and leads to the
- confirmation screen.
- 4. Mandatory enforcement: submit is blocked while any mandatory check is
- unresolved; the footer shows the count and tapping it scrolls to the first unresolved
- check.
- Page 3 of 6
- 5. Explicit outcome: every submit ends in a success or f ailure state within 1 second; no
- submit is ever silent.
- 6. No auto-pass: judgment checks (P ass/F ail) are never preset, and a F ail requires a note
- before submit.
- 7. T ouch targets: every interactive element is at least 48 px, and the primary actions sit
- in the bottom thumb zone.
- 8. Instrumentation: the prototype records open time, submit time, edits, and f ails in
- state, so time on task and correctness can be read from the session summary .
### Smart behaviors (Situation → Outcome)
- Coordinator opens the checklist for an
- assigned route
- 6 values fill from the route record, each
- tagged "Pre-filled" with its source
- A pre-filled value has no source data The check becomes manual and required; it
- is never left blank-as-pass
- Coordinator edits a pre-filled value Inline editor opens; the row shows "Edited"
- and keeps the original in the summary
- Any mandatory check is unresolved Submit stays disabled; footer shows "N
- checks need input"
- Coordinator taps the disabled submit Screen scrolls to the first unresolved check
- Coordinator selects F ail on a check A note field appears and becomes required
- before submit
- All checks resolved Submit enables and the label reads "Submit
- checklist"
- Submit succeeds Navigate to Screen 3 with timestamp and
- time taken
- Submit f ails (simulated) Stay on Screen 2, show the f ailure banner ,
- keep all entries, offer "T ry again"
- Coordinator taps submit twice quickly The second tap is ignored while the first is
- processing
### Technical constraints
- React with useState only: no external state libraries, no routing library (the current
- screen is a state value).
- No external APIs and no network calls; all route data is a hard-coded mock object.
- No login, accounts, or roles.
- No browser storage and no persistence; refreshing resets the prototype.
- No generative or AI features of any kind; all text is static or derived from the mock
- data.
- Submit f ailure is simulated with a visible toggle for testing, not a real error path.
- Mobile-first layout at a 390 px width.

## 3. The Logistics
### Features out
_exclusions_
### Edge cases & safety guard
_unhappy paths_
### Decision log
_scope choices_
### Evals
_success targets_

## MoSCoW scope
- **Must:** All required checks on a single screen: removes the multi-screen navigation behind the friction.; Pre-fill from data the system already holds (route, stop, vehicle, date, user): removes retyping, with every pre-filled value visible and editable.; One-tap submit for the whole checklist, with a clear success or failure state: this is the "one-click" promise, and a silent failure (as with BUG-2061) would send people back to workarounds.; Mandatory checks still enforced before submit: protects the guardrail, so speed can't lower compliance accuracy or completeness.
- **Should:** One-handed layout with thumb-reach actions and large tap targets: reflects the one-handed, outdoor conditions in the research.; Draft autosave and resume after a crash or dropped connection: guards against the data loss described in BUG-2031.; Visible flag on pre-filled values that changed since last time: reduces the risk of rubber-stamping stale data.; Retry on failed submit under weak signal: the weak-signal failures in BUG-2061 are a known pattern.
- **Could:** Learned defaults per driver or vehicle.; "N of M checks complete" progress indicator (overlaps B5).; Optional photo evidence per check.; Full offline mode with background sync.; Per-account checklist templates.; Notification to the coordinator when a checklist is completed (overlaps B6).
- **Won't (now):** AI that answers or attests checks on the user's behalf: direct guardrail risk.; Audit trail PDF export (B9): cut.; Manager analytics or dashboard work (B8): not the persona.; Mobile dashboard redesign (B4) or changes to the Mark Delivered flow: separate, larger scope.; Daily report auto-fill (B2), handoff wizard (B3), driver alerts (B6), predictive ETA (B7) and in-app training (B10): each is its own feature.; Checklist customization beyond the 3 pilot accounts' existing requirements.; Redesign of legacy screens outside the checklist.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
