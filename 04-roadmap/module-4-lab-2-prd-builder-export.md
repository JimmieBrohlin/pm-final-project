# Driver Route-Change Alert & Acknowledgement, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Delivery driver who follows assigned routes and needs to act on the latest route version available on the device.

## 1. The Big Picture
- **Vision:** Help delivery drivers act on the latest route version available on their device by making received changes clear to review and acknowledge.
- **Press release:** RouteLogic is piloting a clearer way for delivery drivers to handle route changes. When a new route version reaches the app, the driver can see its version and confirmed changes, review the update, and acknowledge the exact version.

The proposed four-week pilot will assess whether drivers’ route-dependent actions use the latest version available on their device. This feature does not fix the reported 8–15-minute delay before an update reaches the app. Push notifications remain subject to technical feasibility and the distraction guardrail.
- **Success metric:** Percentage of route-dependent actions performed using the latest route version available on the device. Baseline, event definitions, and target are not yet validated; 75% and 85% remain assumptions.
- **Guardrail:** Driver-reported distraction from notifications. Establish a baseline and acceptable threshold before the pilot; also monitor duplicate notifications.

## 2. The Details
### User stories
- As a delivery driver, when a newer route version reaches my device, I want to see its version and confirmed changes so I can review the instructions before my next route-dependent action.
- Acceptance: The alert appears only after device receipt is confirmed and shows the received version ID.
- As a delivery driver, I want to review the update and acknowledge the exact version I reviewed so it is clear which instructions I have seen.
- Acceptance: Acknowledgement is an explicit action and is recorded against that version and its timestamp.
- As a delivery driver, when an update is offline, pending or superseded, I want to see its true status so I do not mistake it for a confirmed current route.
- Acceptance: The app does not show a success, current or synced state unless that state is confirmed.
### Screens to build
- 1. Active Route (entry): Current route version, an in-app “New route update” alert, confirmed change summary and a “Review update” button.
- 2. Review Update (core): Current and new version IDs, verified changes, status indicators and an “Acknowledge this version” action.
- 3. Acknowledgement (confirmation): Confirmed version ID and acknowledgement time, with a way back to the active route. Show this only after acknowledgement succeeds.
### Functional requirements
- 1. Show one in-app alert when the device confirms receipt of a newer route version.
- 2. Show that version’s ID and only system-confirmed change details.
- 3. The review screen identifies the version being reviewed.
- 4. Require an explicit acknowledgement and record the exact version ID and time.
- 5. Show received/unreviewed, acknowledged, offline/pending and superseded states distinctly.
- 6. Never label an update current, synced or acknowledged without confirmation.
- 7. Record version receipt, acknowledgement and the next route-dependent action with version IDs and timestamps, subject to technical and privacy validation.
- 8. Leave stop completion, proof-of-delivery and reporting workflows unchanged.
### Smart behaviors (Situation → Outcome)
- If a newer version is confirmed on the device → show one unreviewed alert for that version.
- If the same version arrives again → do not create a duplicate alert.
- If a newer version arrives while an older one is being reviewed → mark the older version superseded and direct the driver to the newer one.
- If receipt or acknowledgement cannot be confirmed → show pending/unknown status; do not show success.
- If verified change details are unavailable → say so; never invent route changes.
### Technical constraints
- Standalone prototype only: no external APIs, database, login, live route data or real push notifications. Use static mock route/version data and local React state (useState). Simulate receipt, duplicate, offline, superseded and acknowledgement states; label simulated behavior clearly.

## 3. The Logistics
### Features out
- Reducing the reported 8–15-minute server-to-device delay or guaranteeing push delivery; rebuilding offline routing; changing route optimization or dispatcher dashboards; adding compliance alerts or a full notification-preferences center.
### Edge cases & safety guard
- Handle offline or unconfirmed receipt, duplicate versions, a newer version arriving during review, missing version IDs or change details, and acknowledgement failures. Never invent route changes or show a route as current, synced or acknowledged without confirmation. Do not give operational instructions when the route state is uncertain.
### Decision log
- The flow starts only after the app confirms receipt; it does not address the upstream 8–15-minute delay.
- Push notifications remain a Should-Have pending feasibility and distraction checks; the prototype simulates states and sends no real push notifications.
### Evals
- Version accuracy: 100% of scripted cases display the expected route version and supplied change details.
- Task completion: at least 4 of 5 test participants review and acknowledge the correct version within 30 seconds. This is a provisional usability target to validate, not a predicted result.
- Safety: zero false current, synced or acknowledged confirmations in offline, duplicate, superseded and missing-data cases.

## MoSCoW scope
- **Must:** When the app confirms that a newer route version has arrived, show a clear alert with its version ID and only system-confirmed changes.; Let the driver review the update and acknowledge the exact route version reviewed.; Clearly distinguish received/unreviewed, acknowledged, offline/pending and superseded states; never imply an update is current or synced without confirmation.; Record the route version, receipt and acknowledgement times, and the next route-dependent action so the primary metric can be evaluated.; Preserve existing stop completion, proof-of-delivery and reporting workflows.
- **Should:** Send a push notification after confirmed receipt, if the existing technology supports it; send at most one per version and account for the distraction guardrail.
- **Could:** Let drivers view a short history of recently acknowledged route versions.
- **Won't (now):** Fixing the reported 8–15-minute server-to-device delay.; Rebuilding offline routing.; Changing route optimization or dispatcher dashboards.; Adding compliance alerts or a full notification-preferences center.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
