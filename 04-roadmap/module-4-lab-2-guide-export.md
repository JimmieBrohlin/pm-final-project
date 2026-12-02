# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** Driver Route-Change Alert & Acknowledgement — When a newer route version reaches the driver’s app, show an alert with confirmed changes and let the driver review and acknowledge that version.
- **My finalized Must-Haves (after overriding the AI):** When the app confirms that a newer route version has arrived, show a clear alert with its version ID and only system-confirmed changes.
Let the driver review the update and acknowledge the exact route version reviewed.
Clearly distinguish received/unreviewed, acknowledged, offline/pending and superseded states; never imply an update is current or synced without confirmation.
Record the route version, receipt and acknowledgement times, and the next route-dependent action so the primary metric can be evaluated.
Preserve existing stop completion, proof-of-delivery and reporting workflows.
- **What I demoted from Must → Should/Won’t, and why:** I kept push notifications as a Should-Have until delivery feasibility and the notification-distraction guardrail are verified. I left the server-to-device delay, full route history and notification preferences, compliance alerts, and adjacent workflow redesigns out of scope so the pilot focuses on visibility and acknowledgement after the update reaches the device.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** The alert begins only after a new route version is confirmed on the driver’s device; it cannot fix the reported 8–15-minute upstream delay. It also distinguishes device receipt from driver acknowledgement.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** The prototype check made a key logic gap concrete: device receipt, driver acknowledgement, and dispatch/server sync must be treated as separate states. Acknowledgement must be blocked if the version ID or confirmed change details are missing, the device is offline, or a newer version arrives during review. I made these cases explicit in the prototype and its version-specific event log. These are scripted checks, not usability-test findings.
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** 04-roadmap/route-change-alert-prototype.html — interactive local prototype in the project repository (not a hosted preview).
