# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Completed Lab 2 materials

The preliminary draft below is preserved. The completed Builder outputs and clickable prototype are available here:

- [Final PRD Builder export](module-4-lab-2-prd-builder-export.md)
- [Completed Lab 2 Guide export](module-4-lab-2-guide-export.md)
- [Interactive route-change prototype](route-change-alert-prototype.html)

## Responses

**Preliminary PRD/course draft:** RouteLogic and all supporting research are fictional. This scope is a design hypothesis for the Module 4 lab, not an approved backlog item, engineering commitment, validated prototype, or customer-tested solution. No live dispatch or route data is available.

- **The "Now" feature I'm scoping (name + one-line core description):** **Driver route-change alert and acknowledgement** — when a newer route version reaches the driver's app, clearly show that an update is available, summarize the change, and let the driver acknowledge the version they reviewed.
- **Proposed Must-Haves for the lab (not yet validated):** Show an alert tied to an authoritative route version; distinguish a newly received update from the route currently being followed; summarize the changed assignment using only information supplied by the system; provide a clear review/acknowledgement action; record which version was acknowledged; make offline, delayed, duplicate or failed updates visibly different from a current confirmed route. Preserve existing stop completion, proof-of-delivery and enterprise-reporting workflows. No actual AI-generated PRD or personal override has been supplied; exact backend behavior and feasibility need engineering review.
- **What I demoted from Must → Should/Won't, and why:** **Should, subject to feasibility:** a push notification when a route change reaches the app; the fictional case says no notification exists, but notification delivery and interruption policy are unverified. **Won't in this slice:** fixing server-side reassignment propagation, solving dispatcher-dashboard status lag (BUG-2072), rebuilding offline route caching (BUG-2050), changing route optimization (BUG-2068), redesigning photo uploads (BUG-2061), removing enterprise features, or claiming to solve general platform complexity. These are separate problems or dependencies.
- **One thing my PRD makes explicit that a vague brief would have missed:** The experience begins only after the new route version is available on the device. It cannot itself eliminate the fictional 8–15-minute server-to-driver propagation delay (BUG-2044); server propagation and driver receipt-to-acknowledgement must be measured separately.
- **Where the prototype revealed a gap in my PRD logic (what I updated):** The standalone local prototype makes the pending, offline, duplicate and superseded states explicit, reinforcing that acknowledgement cannot imply server sync and that a pending update must not be presented as confirmed current. This is a design check only; no user test or prototype usability finding is claimed. A proposed qualitative task plan is in `05-experimentation/experimentation-plan.md`.
- **My prototype file:** [Route-change alert prototype](route-change-alert-prototype.html). This is a relative repository file link, not a hosted or shareable public URL.

## PRD snapshot

### Problem and user

Fictional dispatcher notes report route reassignments reaching drivers after 10–15 minutes (UXR-02); BUG-2044 reports 8–15 minutes and no push notification. The reported operational risk is that drivers may act on stale assignments. This PRD addresses visibility and acknowledgement of an update once the driver app receives it, not the propagation delay itself. The primary user is the delivery driver; dispatchers need confidence about which route version the driver has seen.

### User story and outcome

As a delivery driver, when a new route assignment becomes available on my device, I want to understand what changed and acknowledge the current version, so I can check my instructions before my next route-dependent action.

Proposed outcome: increase the share of received route updates acknowledged before the next route-dependent action, without increasing stale-route actions or harming delivery, proof-of-delivery or enterprise-reporting integrity. See the draft metric definitions in `03-analytics/hypothesis-and-metrics.md`.

### Scope and requirements

**Must**

- Identify the route version and visibly indicate when a newer version has reached the device.
- Let the driver review the change summary and acknowledge the version reviewed.
- Keep server propagation, device receipt and driver acknowledgement as distinct states and timestamps.
- Clearly show delayed, offline, duplicate or superseded update states; do not imply that a change is current or synchronized when it is not.
- Preserve existing stop completion, required proof-of-delivery and administrative reporting behavior.
- Log the events required to measure receipt, acknowledgement, next route-dependent action and stale-version action, subject to privacy and technical review.

**Should, subject to discovery and feasibility**

- Provide a push notification when a route update is successfully received, with a policy for urgency, quiet periods and duplicate suppression.
- Show a concise summary of changed stops or other differences, if authoritative change data is available.

**Won't in this slice**

- Reduce server-to-device propagation latency or promise a delivery time.
- Rebuild offline route access, status dashboards, route optimization or photo-upload retry behavior.
- Remove enterprise features or make claims about a named competitor.

### Low-fidelity screen concept

Assuming the product has an active-route screen, keep the current route context visible and show a distinct “New route update available” state. The card identifies that a newer version reached the device, summarizes confirmed assignment changes, and offers **Review update**. The review state shows the version being applied and a deliberate **Acknowledge this route** action. If the device is offline, the update is still pending, or the version is superseded, show that status explicitly and do not display a success confirmation. The [standalone interactive prototype](route-change-alert-prototype.html) demonstrates this proposed screen flow with simulated route data. It is not connected to a backend and has not been tested with users.

### Open questions, dependencies and risks

- What is the authoritative route-version identifier and which service owns the source of truth?
- Can the client distinguish server propagation, device receipt, persistence and acknowledgement reliably, including retries and out-of-order updates?
- What should a driver do when a route update is pending while offline or while already approaching a stop? Operations and safety owners must define behavior; the UI alone cannot make that policy.
- Which route details can be shown without exposing unnecessary customer or personal data?
- Can dispatchers see the acknowledged version, and how should that relate to their separate stale-status dashboard?
- What notification urgency and duplication policy is acceptable to drivers?
- What existing stop completion and proof-of-delivery flows must remain unchanged, and how will regression be detected?
- Engineering capacity, API/event dependencies, device support, privacy review and release constraints are unknown.
