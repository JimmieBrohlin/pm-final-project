# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Provisional product hypothesis _(finalize in Module 3 lab)_

**Preliminary course draft:** The RouteLogic scenario, interviews and bug reports are fictional; no real telemetry, customer validation or experiment results are available. This narrows the Module 1 problem framing using the more specific driver/dispatcher reports in Module 2. It is a hypothesis to test, not a proven product opportunity.

**Module 2 handoff:** The driver/route-change framing is captured in the [Exercise 2 response](../02-discovery/competitive-and-journey-exercise2.md) and its [four-stage future-state map](../02-discovery/future-state-journey.html). Treat the map as a proposed experience, not user-tested evidence. The alert concept starts after device receipt; it does not claim to reduce BUG-2044's reported propagation delay or resolve BUG-2072's separate dashboard-status lag.

> Based on fictional reports that route reassignments reach drivers late and have no push notification (UXR-02, BUG-2044), I believe that showing drivers a clear, actionable alert when a new route version reaches their app will increase the share of route changes acknowledged before the next route-dependent action. I will protect delivery and proof-of-delivery integrity, stale-route action rate, and enterprise reporting availability. I will compare results with a measured baseline and make a go/no-go decision after a representative, instrumented pilot; the minimum meaningful improvement, guardrail thresholds and pilot window must be agreed before testing.

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Route changes acknowledged before next route-dependent action | Primary outcome | Establish baseline; set a minimum meaningful improvement before the pilot. No numeric target is established. | Tests whether drivers see and acknowledge the new assignment before acting on the route. |
| Time from route version received by driver app to acknowledgement | Leading indicator | Baseline and target TBD | Measures the time in the feature's control; does not conceal server-side propagation delay. |
| Stale-route actions after the new version is available | Guardrail | Must not worsen versus baseline; define an acceptable threshold before testing. | Checks that acknowledgement UX does not increase actions on superseded instructions. |

### Metric definitions and decision setup

| Metric | Proposed definition | Baseline / instrumentation needed |
|---|---|---|
| Acknowledgement-before-action rate | Numerator: eligible route updates acknowledged by the driver before the next route-dependent action. Denominator: route updates successfully received by the supported driver app during the measurement period. Define how updates with no subsequent action before shift end are counted before analysis. | Capture route-update ID/version, device receipt time, acknowledgement time, next route-dependent action, shift/session boundary and app/network state. |
| Receipt-to-acknowledgement time | Elapsed time from the updated route version becoming available in the driver app to the driver's recorded acknowledgement. Report distribution and unacknowledged updates separately; do not report only acknowledged cases. | Synchronized event timestamps and a rule for duplicate, retried or superseded updates. |
| Stale-route action rate | Eligible route-dependent actions made against a superseded route after a newer version is available on the device, divided by eligible route updates received. | Link route-version IDs to subsequent actions; distinguish a route still being propagated from one already available on-device. |
| Delivery and proof integrity | Delivery completion and required proof remain correctly associated with the intended stop and route. Define event-level failure and correction signals with operations before a pilot. | Existing definitions, event coverage and an agreed baseline; none are supplied in the fictional case. |
| Enterprise reporting availability | Availability and correctness of existing administrative reports during the pilot. | Identify the reports and service measures customers rely on; no baseline is supplied. |

The reported 8–15-minute reassignment delay (BUG-2044) is fictional case input, not a telemetry baseline or feature target. It is distinct from the 20–60-minute dispatcher-dashboard status delay (BUG-2072). Measure server propagation separately from the proposed on-device receipt-to-acknowledgement experience.

**Decision window:** Use a baseline period and a pilot period that cover representative operating shifts and route conditions. Set durations, eligible population, minimum meaningful effect, guardrail thresholds and sample sufficiency before testing, based on actual data access and stakeholder agreement. No numeric thresholds or fixed duration are available yet.

**Decision logic:** Proceed only if the primary metric improves by the pre-agreed meaningful amount and no critical guardrail worsens; otherwise investigate the failure mode and revise or stop. If data quality or sample sufficiency is inadequate, the result is inconclusive rather than a pass. These are proposed rules, not a completed decision.
