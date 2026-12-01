# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> This draft incorporates the completed Module 3 guide and remains subject to review against the course instructions and data snapshots.

## Status and evidence boundary

**Course exercise draft, not a validated product opportunity or experiment result.** RouteLogic and its UXR/BUG materials are fictional case inputs. The quantitative figures below are transcribed from the completed exercise guide's data-snapshot answers; they are not independently verified production telemetry or direct measures of driver route-change behavior. No live pilot, user test, customer validation, or personal learning reflection is claimed.

The exact completed guide is preserved in [`hypothesis-and-metrics-exercise3.md`](hypothesis-and-metrics-exercise3.md). The Module 2 framing is in the [Exercise 2 response](../02-discovery/competitive-and-journey-exercise2.md) and its [four-stage future-state map](../02-discovery/future-state-journey.html).

## Pre-work · Hypothesis check

- **Role:** A delivery driver who follows assigned routes and needs to respond to changes during the workday.
- **Goal:** Complete deliveries efficiently using the correct, up-to-date route.
- **Friction / moment of misery:** Route reassignments can take 8–15 minutes to reach the driver's app, with no push notification, making it difficult to act on changes in time (fictional case input; not a measured baseline).
- **Current workaround:** A dispatcher reports using a WhatsApp group to communicate route changes outside RouteLogic (UXR-02). The case does not establish who sends or receives messages or whether drivers see them.
- **Problem hook:** RouteLogic's valued enterprise reporting may not offset frontline adoption and renewal risk if drivers cannot reliably act on route changes during time-sensitive work.
- **Value proposition:** For delivery drivers and dispatchers, RouteLogic Velocity could make a new route version visible and acknowledgeable once it reaches the driver's app, while preserving the enterprise reporting the account values.

## Read your data snapshots · reconciliation

The answers below distinguish what the exercise data may suggest from what it cannot confirm about this driver-specific problem. Numbers are reproduced as provided in the completed guide, not generalized into product or customer facts.

- **Funnel data:** Not answered in the completed guide; reconcile with the actual snapshot before drawing a conclusion.
- **Retention patterns:** Not answered in the completed guide; reconcile with the actual snapshot before drawing a conclusion.
- **LTV gap and content mix:** Not answered in the completed guide; reconcile with the actual snapshot before drawing a conclusion.
- **Adoption:** The guide says drivers frequently use Dispatch and rarely use Scheduling or Reporting. Low use alone does not establish that unused tools burden drivers. Coordinator Scheduling adoption is 42%, but the persona is a driver and the data does not directly measure the reported route-update delay.
- **Workflow:** The guide reports friction in the coordinator's compliance checks and handoff. This may add context about operational complexity, but it does not explain the driver's WhatsApp workaround or confirm the cause of delayed route updates.
- **CSAT / NPS:** The guide reports driver satisfaction with Core Dispatch at 4.3/5, which does not specifically measure delayed updates. It also reports coordinator NPS declining from +18 to −12 and workaround time increasing from approximately 9 to 31 minutes per day. These may indicate broader account friction, but do not directly confirm the driver's route-change problem.

## Step 3 · Craft your hypothesis

- **Qualitative evidence (M2):** A dispatcher reports using a WhatsApp group to communicate route changes outside RouteLogic (UXR-02).
- **Quantitative context (M3):** Coordinator NPS fell from +18 to −12, while reported daily workaround time rose from approximately 9 to 31 minutes. This is broader operational context, not a direct measure of driver route-change delays.
- **Persona:** A delivery driver who needs to follow the correct, current route and respond to changes during the workday.
- **Problem to solve:** After an updated route reaches the driver's app, the driver may not notice it promptly or know which version has been reviewed.
- **Strategic outcome:** Drivers review and acknowledge more route updates before acting. This could improve frontline confidence and support retention; an effect on retention remains unproven.
- **Primary success metric:** Percentage of received route updates acknowledged before the driver's next route-dependent action.
- **Guardrail metric:** Percentage of route-dependent actions performed on an outdated route after a newer version has reached the app; this should not increase.
- **Proposed decision window and threshold:** Review after a proposed four-week pilot. Proceed only if acknowledgement improves by at least 10 percentage points versus a comparison group without worsening the guardrail; otherwise reassess. If data is insufficient, call the result inconclusive. These are proposed exercise criteria, not an approved or run experiment.

> Based on the dispatcher's reported WhatsApp workaround and the coordinator NPS decline from +18 to −12—which indicates broader friction rather than directly measuring route-change delays—I believe that making received route updates visible and acknowledgeable for drivers will increase the share acknowledged before the next route-dependent action. I propose a target of **10 percentage points above a comparison group**, without increasing actions on outdated routes, assessed after a **four-week pilot**; insufficient data would mean an inconclusive result.

## Success metrics and measurement plan

| Metric | Type | Proposed target / interpretation | Why it matters |
|---|---|---|---|
| Received route updates acknowledged before the next route-dependent action | Primary outcome | Proposed +10 percentage points versus a comparison group; confirm metric feasibility and meaningfulness before any pilot. | Measures whether the driver reviews and acknowledges an update before acting on the route. |
| Actions on an outdated route after a newer version is available on-device | Guardrail | Must not increase versus comparison; define an operationally acceptable threshold before testing. | Checks that the acknowledgement experience does not increase actions on superseded instructions. |
| Time from device receipt to driver acknowledgement | Diagnostic / leading indicator | Establish baseline; no target supplied. Report unacknowledged updates separately. | Measures the part of the flow the proposed UI could affect, without hiding propagation delay. |
| Delivery and proof-of-delivery integrity | Guardrail | Define event-level failure and correction signals with operations before a pilot; no baseline supplied. | Protects delivery records and required proof. |
| Enterprise reporting availability and correctness | Guardrail | Identify the reports and service measures relied on; no baseline supplied. | Protects the enterprise value explicitly retained in the value proposition. |

### Metric definitions and instrumentation to resolve

| Metric | Proposed definition | Data needed / open decision |
|---|---|---|
| Acknowledgement-before-action rate | Eligible route updates acknowledged by the driver before the next route-dependent action, divided by eligible updates successfully received by the supported app. | Route-update ID/version, device receipt time, acknowledgement time, next route-dependent action, shift/session boundary, and app/network state. Define updates with no subsequent action before shift end. |
| Outdated-route action rate | Eligible route-dependent actions performed on a superseded version after a newer version is available on-device, divided by eligible received updates. | Link route-version IDs to subsequent actions; distinguish a version still propagating from one already available on-device. |
| Receipt-to-acknowledgement time | Elapsed time from a version becoming available in the driver app to the driver's recorded acknowledgement. | Synchronized timestamps; rules for duplicate, retried, superseded, and unacknowledged updates. |
| Delivery / proof integrity | Delivery completion and required proof remain correctly associated with the intended stop and route. | Existing definitions, event coverage, baseline, and operations-approved error signals. |
| Enterprise reporting | Availability and correctness of existing administrative reports during the test. | Identify in-scope reports, service measures, and a baseline. |

Keep system propagation and the proposed on-device experience separate. BUG-2044's fictional 8–15-minute reassignment delay is not a telemetry baseline or feature target. BUG-2072's fictional 20–60-minute dispatcher-dashboard status lag is a distinct flow and is not a substitute measure for route-update delivery.

### Decision setup and open items

The **four-week pilot** and **10-percentage-point comparison target** are proposals copied from the completed guide, not finalized commitments. Before testing, confirm the comparison design, eligible population, baseline period, event instrumentation, meaningful effect, guardrail thresholds, representative operating conditions, sample sufficiency, privacy/operational review, and how updates with no next action are counted. The exercise guide does not provide these details or establish that a pilot is feasible.

**Proposed decision logic:** Proceed only if the primary metric improves by the pre-agreed meaningful amount and the guardrail does not worsen. Otherwise investigate, revise, or stop. If data quality or sample sufficiency is inadequate, classify the result as inconclusive rather than a pass. No experiment has run and no outcome is known.
