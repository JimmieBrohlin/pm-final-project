# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Current Module 4 lab deliverable: Roadmap Builder output

This section is the **current Module 4 · Exercise 1 deliverable**, produced with the Roadmap Builder. The preliminary course draft further below is kept unchanged as earlier context.

- Interactive Now / Next / Later roadmap (open in a browser): [routelogic-velocity-now-next-later-roadmap.html](routelogic-velocity-now-next-later-roadmap.html)
- Screenshot: [routelogic-velocity-now-next-later-roadmap.png](routelogic-velocity-now-next-later-roadmap.png)
- Original, unedited Builder download: [module-4-roadmap-builder-export.md](module-4-roadmap-builder-export.md)

![RouteLogic Velocity Now / Next / Later roadmap](routelogic-velocity-now-next-later-roadmap.png)

### Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

#### Strategic anchors
- **Persona:** A delivery driver who follows assigned routes and needs to respond to changes during the workday.
- **Primary (driver) metric:** Percentage of relevant route-dependent actions performed using the latest route version available on the device after an update reaches the app. **Assumed baseline: 75%; proposed target: 85%** in a four-week pilot, and at least 10 percentage points above control. Both numbers are assumptions, not measured results.
- **Moment of misery:** Route changes can take 8–15 minutes to reach the driver’s app, with no push notification. Dispatchers report using WhatsApp as a workaround.
- **Guardrail:** Driver-reported distraction from notifications must not worsen; establish a baseline and threshold before the pilot.
- **Tension to keep visible:** The compliance outcome in the case and the selected driver metric are not fully aligned. Compliance-related features (B1, B9) are deferred or cut because they do not directly move the driver metric, not because compliance is unimportant. "Cut" means out of this pilot's scope, not "never build"; revisit this trade-off as evidence changes.

#### Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 3 | 2 | Fill-In | Later | Module 3 shows a 14.6-minute compliance step versus a 3-minute benchmark; valuable pain (a compliance form may also reduce coordinator admin), but not directly tied to the driver metric. |
| B2 Smart Daily Report Auto-Fill | 1 | 4 | Time Sinker | Cut | Report automation does not address route updates reaching or being used by drivers. |
| B3 Shift Handoff Wizard | 2 | 3 | Time Sinker | Later | Better handoffs may help coordination, but impact on current-route usage is indirect. |
| B4 Mobile-First Coordinator Dashboard | 2 | 4 | Time Sinker | Later | A broader coordinator dashboard does not directly ensure drivers use the latest route. |
| B5 Step Progress Indicator | 2 | 1 | Fill-In | Cut | Showing workflow progress does not show route version or directly prompt the driver. |
| B6 Driver Alert Notifications | 5 | 3 | Major Project | Now | Directly prompts drivers about route changes once received, but cannot shorten the 8–15-minute propagation delay. |
| B7 Contextual AI ETA Display | 1 | 3 | Time Sinker | Cut | Predictive ETA does not address late route changes or use of the latest route. |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut | Manager analytics do not directly change drivers’ route-change behavior. |
| B9 Compliance Audit Trail Export | 1 | 2 | Fill-In | Cut | Audit export may help compliance traceability, but not current-route usage. |
| B10 In-App Coordinator Training | 1 | 2 | Fill-In | Cut | Coordinator training does not address real-time driver route changes. |

#### Roadmap
- **NOW, Pilot (4 weeks, 3 accounts):** B6 Driver Alert Notifications.
- **NEXT, GA Release (weeks 5–8):** none committed yet; revisit after pilot learning.
- **LATER, backlog (direction, not commitment):** B1 One-Click Compliance Checklist, B3 Shift Handoff Wizard, B4 Mobile-First Coordinator Dashboard.
- **Cut list (out of this pilot's scope):** B2, B5, B7, B8, B9, B10.

> Consistency check: the Builder Markdown export and the interactive HTML agree on scores, quadrants, decisions, lane placement, metric, and assumptions. The only difference was that the HTML's B1 rationale cited the Module 3 14.6-minute vs 3-minute compliance-step evidence and the explicit metric/compliance tension note, which the export omitted; both are added above without changing any decision.

---

## Earlier preliminary draft (kept for context)

## High-level product roadmap

_Future direction, key milestones, and phased execution over time._

**Preliminary course draft, not a delivery commitment.** RouteLogic, its interviews and bug reports are fictional; no actual product telemetry, customer validation, backlog or team capacity is available. The sequencing below is an illustrative hypothesis to revisit in the Module 4 lab. Overlapping phases assume parallel work, which has not been established.

**Outcome to investigate:** Make time-sensitive frontline work more dependable and easier while preserving enterprise reporting and other valued capabilities.

| Illustrative timing | Focus and proposed scope | Evidence to collect |
|---|---|---|
| Weeks 1–2 | Establish baselines; reproduce route loss on long Android routes (BUG-2031) and delayed reassignment (BUG-2044); investigate fixes and driver visibility of changes. | Crash-free route completion; server-to-device reassignment propagation time; instances of action on stale routes. |
| Weeks 3–6 | Investigate offline stop lists (BUG-2050), photo-upload reliability (BUG-2061), and dispatcher status freshness (BUG-2072). | Offline route availability; confirmed photo-upload success; dashboard status delay. |
| Weeks 5–9 | Test ways to simplify Mark Delivered and make frequent actions easier to find (BUG-2055, BUG-2079). | Task completion time and steps; completion success; driver-reported ease. |
| Weeks 8–12 | Investigate route closures and access constraints (BUG-2068); consider a pilot while preserving enterprise reporting. | Override reasons; pilot adoption and feedback; customer confidence and reporting continuity. |

### Hypothesis backlog

These are proposed priorities to test, not an existing product backlog or approved ordering.

| Priority to test | Problem area | Fictional source | Missing evidence |
|---|---|---|---|
| P0 | Route continuity and stale reassignments | BUG-2031, BUG-2044; UXR-02, UXR-03 | Frequency, affected routes, impact, causes and feasible fixes. |
| P1 | Offline stop lists and recoverable, visible photo uploads | BUG-2050, BUG-2061; UXR-06, UXR-07 | Connectivity coverage, failure rates, data integrity and recovery requirements. |
| P1 | Faster, discoverable core tasks | BUG-2055, BUG-2079; UXR-01, UXR-08, UXR-11 | Task frequency, completion time, user needs and usability test results. |
| P2 | Dispatcher status freshness and route quality | BUG-2068, BUG-2072; UXR-05, UXR-09 | Impact of each separate flow, root causes, override frequency and constraints. |

Keep GPS drift and onboarding/help gaps (BUG-2085, BUG-2090) visible for later prioritization; their stated Low severity is fictional and should not substitute for impact assessment.

**Module 4 scope candidate:** The PRD in `prd-and-prototype.md` explores driver visibility and acknowledgement after a new route version reaches the app. It is a bounded experience slice within the route-continuity theme; it does not claim to fix backend propagation delays or route loss.

### Assumptions and open questions

| Assumption or gap | How to resolve it |
|---|---|
| The competitor trial and declining usage signal renewal risk, but neither a lost customer nor financial impact is confirmed. | Clarify the scenario and, if actual stakeholders become available, validate renewal context and commercial exposure. |
| Reported pain may extend beyond individual fictional participants; five of seven keeping paper manifests is a small fictional sample, not a prevalence estimate. | Research representative drivers, dispatchers and customer administrators; compare with appropriately defined product data. |
| SMS, WhatsApp, screenshots and paper are distinct fictional examples; spreadsheets remain an unverified initial assumption. | Ask which workarounds occur, when, why and for whom; do not generalize them to all users. |
| Strong enterprise functionality can coexist with poor frontline reliability; simplifying the experience must not remove valued capabilities. | Identify role-specific tasks and reporting needs; test proposed changes with frontline and administrative users. |
| Reassignment delay and dashboard status delay may or may not share a cause. | Trace and measure each direction independently before proposing a shared fix. |
| The fictional photo-upload issue is classified High, not Critical. | Reassess severity with agreed operational impact criteria rather than silently changing the report. |

### Measurement and validation plan

1. Define event instrumentation and measure baselines for crash-free route completion, reassignment propagation, dashboard freshness, offline stop-list availability, confirmed photo uploads and core-task completion. Record population, time window and definitions; the supplied fictional numbers are not telemetry.
2. If real users and access become available, interview drivers, dispatchers and enterprise administrators about their most time-sensitive tasks, workarounds and reporting needs; observe representative task attempts before and after proposed changes. Until then, these are research plans, not completed validation.
3. Use delivery accuracy and completion, proof-of-delivery integrity, and enterprise-reporting availability as proposed guardrails. Define measurement methods and agree thresholds after a baseline and stakeholder review; no numeric targets are set yet.
4. Reprioritize the backlog after confirming impact, technical causes and dependencies; use the remaining course labs to refine the roadmap and decisions.

### Capacity and delivery gaps

Team size, skills, availability, estimates, technical dependencies, release windows and operational constraints are unknown. No credible capacity plan or 12-week commitment can be made until these are established; the overlapping phases above may exceed available capacity.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
