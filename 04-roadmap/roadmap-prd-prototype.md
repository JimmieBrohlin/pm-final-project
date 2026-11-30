# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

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
