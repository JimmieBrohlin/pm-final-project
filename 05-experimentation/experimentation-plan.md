# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

**Preliminary course draft, not a completed experiment.** RouteLogic and its user research are fictional. No participants have been recruited, no prototype or live product change exists, and no results are available. This plan first tests comprehension and behavior in a safe, simulated prototype; a live operational pilot would require separate authorization and readiness review.

**Question:** When a new route version becomes available on a driver's device, does a clear update alert and acknowledgement flow help the driver recognize and review the current route before the next route-dependent action, without creating unsafe confusion or undermining delivery records?

**Proposed sequence:**

1. Define event semantics and a baseline for server-to-device propagation, device receipt, acknowledgement and stale-version actions. Do not treat the fictional 8–15-minute report (BUG-2044) as a baseline.
2. Build a clickable prototype of the current route-update experience and the proposed alert/review flow. Use a simulated route change; do not connect to live dispatch systems.
3. If suitable participants and approval become available, run moderated, counterbalanced task sessions with delivery drivers; optionally include dispatchers to check whether acknowledgement communicates the correct state. The sample and recruitment plan are TBD and not represented as completed.
4. If usability evidence and technical readiness justify it, design a limited operational pilot with an explicit rollback plan, pre-agreed thresholds and customer/operations approval. Do not jump directly to an uncontrolled live A/B test.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | A visible, actionable alert for a new route version after it reaches the driver app will increase acknowledgement before the next route-dependent action, without increasing stale-route actions or harming delivery/proof integrity. Based on fictional UXR-02 and BUG-2044; unvalidated. |
| Experiment design (A/B, etc.) | First: simulated, moderated usability comparison between a representative current-flow prototype and a clickable alert/review prototype; counterbalance order where practical. No live dispatch data, real route changes or customer contact in this draft. A live pilot is a later gated option, not the present design. |
| Primary metric | Share of eligible received route updates acknowledged before the next route-dependent action. Define treatment of updates without a subsequent action, eligibility, and event linkage before sessions. For prototype sessions, record task success against a simulated latest route version. |
| Guardrail metric | Stale-version actions after an update is available; incorrect acknowledgement/version; stop completion and required proof-of-delivery integrity; alert confusion/duplicate burden; enterprise reporting availability in any later live pilot. Define thresholds before testing. |
| Decision rule (ship / kill / pivot) | Set a minimum meaningful improvement, acceptable guardrail thresholds, sample sufficiency and decision window after baseline and before testing. Proceed only if the primary outcome meets the agreed threshold and no critical guardrail worsens. Otherwise investigate and revise or stop. Insufficient/poor-quality evidence is inconclusive. No thresholds or results are currently available. |

### Measurement notes

- Separate reassignment creation-to-device receipt (system propagation) from device receipt-to-driver acknowledgement (proposed experience). BUG-2044 and BUG-2072 describe different flows; dashboard freshness is not a substitute for route-update delivery.
- For prototype sessions, measure task completion, whether the participant identifies the latest version, whether they acknowledge it correctly, time to correct acknowledgement, and any action taken on an older version. These are usability observations, not production metrics.
- For any later pilot, report acknowledgement rate together with unacknowledged updates and stale-route actions; do not exclude failures or only report successful acknowledgements.
- Determine the required participant mix, sample sufficiency and observation window from actual access and a pre-test plan. No invented user count, baseline, success rate or fixed duration.
- Record deviations, device/network conditions and uncertainty. Do not describe a prototype preference as proof of operational or commercial impact.

## Findings & decision _(after running it)_

**Not run.** No prototype, participant sessions, telemetry baseline or operational pilot has been completed. Add findings and a decision only after an authorized test; include the actual sample, method, dates, measured outcomes, guardrails, limitations and decision rationale.
