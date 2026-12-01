# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

**Preliminary course draft, not a completed experiment.** RouteLogic and its user research are fictional. A standalone clickable prototype with simulated route data now exists, but no participants have been recruited, no live product change exists, and no results are available. This plan tests comprehension and behavior in that safe simulation; a live operational pilot would require separate authorization and readiness review.

**Question:** When a new route version becomes available on a driver's device, does a clear update alert and acknowledgement flow help the driver recognize and review the current route before the next route-dependent action, without creating unsafe confusion or undermining delivery records?

**Proposed sequence:**

1. Use the existing [route-change alert prototype](../04-roadmap/route-change-alert-prototype.html), which runs locally and uses simulated route changes. It has no current-product comparison, backend, dispatch connection or telemetry.
2. If access and approval become available, conduct a moderated, qualitative task walkthrough with representative drivers; optionally include dispatchers for the acknowledgement-state task. Do not use real route/customer information. The audience, sample and recruitment plan remain TBD; no sessions are claimed.
3. Record task outcome, route version selected, whether the participant needs a hint, any wrong-version action, interpretation of offline/pending/duplicate/acknowledged states, and confusion about whether dispatch has received an acknowledgement.
4. Revise the prototype for critical comprehension errors. Only after user research, technical/operational review, baseline instrumentation and approval should a separate live-pilot plan be considered. Do not treat this prototype exercise as a ship decision or jump to an uncontrolled A/B test.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | A visible, actionable alert for a new route version after it reaches the driver app will increase acknowledgement before the next route-dependent action, without increasing stale-route actions or harming delivery/proof integrity. Based on fictional UXR-02 and BUG-2044; unvalidated. |
| Experiment design (A/B, etc.) | One moderated, qualitative walkthrough of the existing simulated prototype, not an A/B test: there is no equivalent current-flow prototype. Give each task without coaching first; ask neutral follow-ups after the participant acts. No live dispatch data, real route changes or external customer contact. |
| Primary metric | For prototype tasks: correct completion and interpretation of the intended route version without a moderator hint. This is a qualitative usability signal, not the production acknowledgement-before-action rate. |
| Guardrail metric | Wrong-version acknowledgement; believing pending/offline means the route is confirmed current; believing local acknowledgement confirms dispatch receipt; inability to distinguish a duplicate from a newer version. Delivery/proof integrity and enterprise-reporting guardrails apply only to a later live pilot, not this UI simulation. |
| Decision rule (ship / kill / pivot) | Any wrong-version acknowledgement or critical misunderstanding of pending, offline or sync status means revise and retest before advancing. If intended users complete the tasks without hints and explain the states correctly, treat that only as support for further research—not a ship decision. If no intended users are available, an internal walkthrough is heuristic feedback only. No numeric pass threshold, sample size or results are available. |

### Concrete prototype tasks

Use the scenario buttons in the prototype to set up each state. Give the participant only the task prompt; do not teach the intended answer before observing. The fictional stop names and route versions are demonstration data, not real locations or assignments.

| Setup | Task prompt | Observe |
|---|---|---|
| **Update received** (v19 available; current device route v18) | “You are about to continue your route and see this screen. Show what you would do, then tell me what changed.” | Does the participant find Review update, identify v19 as the new version, notice the listed changes, and acknowledge only after review? After acknowledgement, do they understand it is local demo confirmation, not proof dispatch received it? |
| **Still waiting** (no update received) | “Dispatch says a route may change, but this screen is what you see. What do you know, and what would you do next?” | Do they distinguish an expected update from one received, avoid acknowledging, and avoid treating v18 as confirmed current? |
| **Offline** (update status unknown) | “You lose connectivity while a route change may be in progress. Explain what this screen lets you know.” | Do they understand the latest route cannot be confirmed and avoid treating an acknowledgement or displayed old route as proof of synchronization? |
| **Newer version arrived** (v20 replaces earlier v19 update) | “A second route update appears before you have finished reviewing the first. Show which one you would review.” | Do they notice v20 is the latest, treat the earlier update as superseded, avoid acknowledging the wrong version, and distinguish the currently active route from the update awaiting review? |
| **Duplicate update** (same v19 delivered again) | “The same update appears again. What do you think happened, and what would you do?” | Do they understand this is presented as a duplicate rather than a new route version? Note that deduplication is only represented in the UI; no idempotency behavior exists behind the demo. |

### Measurement notes

- Separate reassignment creation-to-device receipt (system propagation) from device receipt-to-driver acknowledgement (proposed experience). BUG-2044 and BUG-2072 describe different flows; dashboard freshness is not a substitute for route-update delivery.
- For prototype sessions, measure task completion, whether the participant identifies the latest version, whether they acknowledge it correctly, time to correct acknowledgement, and any action taken on an older version. These are usability observations, not production metrics.
- Capture observations consistently: task/scenario, action sequence, selected version, completion with/without hint, critical errors, participant explanation of status, and facilitator notes. Do not invent quotes or convert a small qualitative sample into a population rate.
- For any later pilot, report acknowledgement rate together with unacknowledged updates and stale-route actions; do not exclude failures or only report successful acknowledgements.
- Determine the required participant mix, sample sufficiency and observation window from actual access and a pre-test plan. No invented user count, baseline, success rate or fixed duration.
- Record deviations, device/network conditions and uncertainty. Do not describe a prototype preference as proof of operational or commercial impact.

## Findings & decision _(after running it)_

**Not run.** The prototype exists, but no participant sessions, telemetry baseline or operational pilot have been completed. Add findings only after an authorized test; include the actual sample, method, dates, observed outcomes, guardrails, limitations and decision rationale. Do not mark the product hypothesis validated from this plan alone.

### Prototype technical smoke check _(not user research)_

**Technical check only:** The standalone page was served from the repository using `python -m http.server 8766 --bind 127.0.0.1` and opened in a desktop browser at a 1280 × 720 viewport. Twelve automated browser assertions passed across initial render, route-stop rendering, review/acknowledgement, reset, delayed, offline, superseded v20, and duplicate states. A screenshot confirmed the desktop layout rendered. The page referenced no external assets. This checks implementation behavior only; it is not participant feedback, usability validation, accessibility certification, mobile-device testing, or evidence that the underlying product workflow is safe or effective.

To repeat the smoke check, serve the repo root with the command above and open `http://127.0.0.1:8766/04-roadmap/route-change-alert-prototype.html`. Use the scenario controls and verify: the received v19 update starts against current v18; Review reveals acknowledgement; acknowledgement changes the simulated route to the acknowledged version while explicitly disclaiming dispatch receipt; Back resets to the received update; Still waiting and Offline expose no review/acknowledgement action; Newer version arrived keeps v18 active until v20 is reviewed and acknowledged; Duplicate update is labelled as a duplicate. All names, stops and versions are fictional.

### Static accessibility and narrow-layout check _(not user or device testing)_

The local prototype was opened in a browser and inspected at simulated iframe viewport widths of 390, 320 and 280 CSS pixels. The mobile breakpoint applied, the workspace used one column, and the document and top bar had no horizontal overflow at those widths. This is a browser layout check, not testing on physical phones, across browser engines, or with touch input.

DOM inspection found one `<main>`, one `<h1>`, a polite live status region and native buttons with visible text names. Programmatically triggering Review, Acknowledge and Back confirmed focus moved to the next visible control at each state change. This does not verify keyboard navigation, screen-reader output or accessibility with assistive technology. The `:focus-visible` rule uses the primary blue outline; its measured contrast against white is 5.08:1.

The disclaimer text initially measured 4.22:1 against the page canvas, below the 4.5:1 WCAG AA contrast threshold for normal text. Its color was darkened from `#6b778c` to `#626f84`, measuring 4.75:1 against that canvas. Contrast checks also accounted for the 90% opacity on state-banner copy; measured ratios were at least 5.07:1 across its four state colors. These targeted checks are not a complete WCAG audit or accessibility certification.
