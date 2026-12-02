# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** A delivery driver who follows assigned routes and needs to respond to changes during the workday.
- **Primary metric:** Percentage of relevant route-dependent actions performed using the latest route version available on the device after an update reaches the app. Assumed baseline: 75%; proposed target: 85% in a four-week pilot, and at least 10 percentage points above control.
- **Moment of misery:** Route changes can take 8–15 minutes to reach the driver’s app, with no push notification. Dispatchers report using WhatsApp as a workaround.
- **Guardrail:** Driver-reported distraction from notifications must not worsen; establish a baseline and threshold before the pilot.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 3 | 2 | Fill-In | Later | A compliance form may reduce coordinator admin, but does not directly change a driver’s route-version usage. |
| B2 Smart Daily Report Auto-Fill | 1 | 4 | Time Sinker | Cut | Report automation does not address route updates reaching or being used by drivers. |
| B3 Shift Handoff Wizard | 2 | 3 | Time Sinker | Later | Better handoffs may help coordination, but impact on current-route usage is indirect. |
| B4 Mobile-First Coordinator Dashboard | 2 | 4 | Time Sinker | Later | A broader coordinator dashboard does not directly ensure drivers use the latest route. |
| B5 Step Progress Indicator | 2 | 1 | Fill-In | Cut | Showing workflow progress does not show route version or directly prompt the driver. |
| B6 Driver Alert Notifications | 5 | 3 | Major Project | Now | Directly prompts drivers about route changes once received, but cannot shorten the 8–15-minute propagation delay. |
| B7 Contextual AI ETA Display | 1 | 3 | Time Sinker | Cut | Predictive ETA does not address late route changes or use of the latest route. |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut | Manager analytics do not directly change drivers’ route-change behavior. |
| B9 Compliance Audit Trail Export | 1 | 2 | Fill-In | Cut | Audit export may help compliance traceability, but not current-route usage. |
| B10 In-App Coordinator Training | 1 | 2 | Fill-In | Cut | Coordinator training does not address real-time driver route changes. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B6 Driver Alert Notifications**, Directly prompts drivers about route changes once received, but cannot shorten the 8–15-minute propagation delay.

### NEXT, GA Release (weeks 5-8)
- _(none)_

### LATER, backlog
- **B1 One-Click Compliance Checklist**, A compliance form may reduce coordinator admin, but does not directly change a driver’s route-version usage.
- **B3 Shift Handoff Wizard**, Better handoffs may help coordination, but impact on current-route usage is indirect.
- **B4 Mobile-First Coordinator Dashboard**, A broader coordinator dashboard does not directly ensure drivers use the latest route.

### ✂ Cut List
- **B2 Smart Daily Report Auto-Fill**, Report automation does not address route updates reaching or being used by drivers.
- **B5 Step Progress Indicator**, Showing workflow progress does not show route version or directly prompt the driver.
- **B7 Contextual AI ETA Display**, Predictive ETA does not address late route changes or use of the latest route.
- **B8 Fleet Analytics Manager View**, Manager analytics do not directly change drivers’ route-change behavior.
- **B9 Compliance Audit Trail Export**, Audit export may help compliance traceability, but not current-route usage.
- **B10 In-App Coordinator Training**, Coordinator training does not address real-time driver route changes.
