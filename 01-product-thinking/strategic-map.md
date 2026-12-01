# Strategic Discovery Map

> **Module 1 · Lab 1.** Repo file `01-product-thinking/strategic-map.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 1 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It's the discovery groundwork behind your `problem-hook.md`.

## Responses

**Draft:** This exercise uses the water-app example, not the RouteLogic scenario. The examples below are proposed answers, not validated user research or a record of completed lab outputs.

- **Feature with no strategic answer (why is this a 12-week priority?):** Social leaderboards. We have no evidence that users want competitive motivation, that it would help them build a consistent hydration habit, or that it supports a defined business goal. I cannot justify allocating 12-week roadmap capacity to it.
- **Feature that looks "correct" but has zero strategic weight:** Customizable avatars and themes may make the app feel polished, but we have no evidence that users asked for them or that they improve hydration habits, retention, or a business outcome.
- **V3 vs your Step 1 baseline — what changed, and was it your PM knowledge that forced usefulness?:** The proposed V3 focuses on a specific user, their job and barriers, and outcomes to investigate; the baseline is mainly a generic feature list. Added context and PM framing make the output more useful by directing it toward user needs, effort versus impact, and retention. The ideas remain hypotheses, not evidence that users want these solutions.

**Key takeaway:** The PM defines whose problem matters, why it matters, which outcomes to pursue, and which assumptions need validation. AI can generate and structure options, but cannot establish customer value or justify priority without judgment and evidence.

---

## RouteLogic — strategic discovery map

> **Course-case draft for breakout-room discussion.** This is a separate RouteLogic map; the water-app exercise above is retained as-is. It uses the fictional scenario and the current AI synthesis, not real customer research, telemetry, competitive analysis, or a completed/validated lab output. Source IDs refer to fictional case materials.

### Strategic anchor

The fictional enterprise account values RouteLogic's administrative reporting, while raising frontline adoption and renewal concerns (UXR-04, UXR-10). It is evaluating an unnamed competitor; there is no evidence here of a lost renewal, competitor superiority, or quantified business impact. The strategic tension is to improve the frontline operational experience without discarding capabilities the account values.

### From user issues to strategic focus

| Map element | Case evidence and synthesis | Strategic implication | What remains unknown |
|---|---|---|---|
| **User and job** | Delivery drivers need to complete assigned stops using current route instructions; dispatchers reassign routes and monitor progress. | Focus on the handoff between a route change and the driver's next route-dependent action. | Which roles, routes, and conditions are most affected; how often this handoff fails. |
| **Moment of misery** | UXR-02 reports reassignment updates reaching drivers in 10–15 minutes; BUG-2044 reports 8–15 minutes and no push notification. A dispatcher reports using a WhatsApp group as the “real system” (UXR-02). | A driver may act on stale instructions. The case supports investigating update visibility and acknowledgement, not claiming that a notification will fix propagation. | Root cause and end-to-end frequency of delay; whether and when drivers act on a superseded route. |
| **Separate dispatcher pain** | Driver status can lag 20–60 minutes on the dispatcher dashboard (BUG-2072; UXR-09). | Treat status freshness as a separate synchronization problem and measure it separately from route reassignment delivery. | How status lag affects dispatch decisions and whether it shares any technical cause with reassignment delay. |
| **Other frontline friction** | The synthesis reports a three-screen delivery-completion flow (UXR-01, BUG-2055), unreliable offline stop lists (UXR-06, BUG-2050), and uncertain photo uploads under weak signal (UXR-07, BUG-2061). | These reinforce the broader frontline adoption concern, but are distinct user problems—not evidence that one route-change intervention solves them. | Prevalence, severity, affected users, and the relative importance of each issue. |
| **Business value to protect** | The account values administrative reporting while expressing adoption and renewal concerns (UXR-10). | Preserve reporting in the problem framing and any future solution exploration; do not assume simplification means removing enterprise capabilities. | Which reports and workflows are essential, and how frontline use connects to renewal decisions. |

### Strategic choice and boundaries

- **Problem to investigate first:** Can drivers reliably notice and acknowledge the current route version before their next route-dependent action?
- **Candidate direction, not a validated solution:** Make a route update visible and actionable after it reaches the driver's app; keep server-to-device propagation as a separately measured system flow.
- **Do not conflate:** BUG-2044's reported 8–15-minute route reassignment propagation delay is distinct from BUG-2072's reported 20–60-minute dispatcher-dashboard status lag.
- **Do not assume:** The competitor is better or has won the account; all drivers share the same workarounds; or fictional bug-report figures are real-world baselines.
- **Guard the existing value:** Enterprise reporting remains part of the customer value proposition and should not be traded away without evidence.

### Breakout-room questions

1. Is route-change visibility the strongest first problem to investigate, or does another reported friction better connect frontline needs with the account's renewal concern? What evidence supports that choice?
2. What would we need to learn from drivers and dispatchers to distinguish slow propagation from a failure to notice or act on an update?
3. Which enterprise reporting capabilities must remain intact while exploring a better frontline experience?
4. What evidence would change this map's focus, and which assumptions must be validated before proposing a solution?
