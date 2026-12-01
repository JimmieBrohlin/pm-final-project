# Problem Hook & Value Proposition: RouteLogic Velocity

> **Module 1 · ★ Deliverable 1.** Repo file `01-product-thinking/problem-hook.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 2 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Problem, Value & Hypothesis** slide of your Module 6 final deck. (Your Module 1 · Exercise 1 discovery map lands in `strategic-map.md`.)

**Case note:** RouteLogic is a fictional course scenario. The statements below describe the scenario or hypotheses, not verified real-world customer evidence.

## 1. Chosen scenario

**Path:** RouteLogic Velocity (B2B)

I chose it because it focuses on simplifying operational workflows for frontline users while retaining capabilities needed by enterprise customers.

## 2. The strategic crisis

_The big-picture business risk. If the company does nothing for 12 months, what happens to its market position?_

> If RouteLogic does nothing for 12 months, the largest enterprise account's stated renewal risk and frontline adoption concerns could deepen, weakening the customer relationship and the product's role in daily operations. The account is evaluating an unnamed competitor, but the case does not establish a lost renewal, competitor superiority, or financial impact. The customer also values RouteLogic's administrative reporting, which should not be treated as expendable.

## 3. The moment of misery

_The specific point where the product fails the user, forcing a manual workaround (Google, spreadsheets, group texts, a competitor)._

> A dispatcher reassigns a route, but the fictional case reports that the change can take 8–15 minutes to reach the driver's app and arrives without a push notification (UXR-02, BUG-2044). In time-sensitive field work, the driver may continue with stale instructions; one dispatcher reports using a WhatsApp group as the “real system” (UXR-02). This is separate from the 20–60-minute lag in driver status on the dispatcher dashboard (BUG-2072).

## 4. Problem hook

_One urgent sentence fusing the business risk and the user pain, your pitch for why this is the most important thing to work on right now._

> RouteLogic's valued enterprise reporting may not offset frontline adoption and renewal risk if drivers cannot reliably act on route changes during time-sensitive work.

## 5. Value proposition

_Who it's for, the new value, and why it's urgent to launch now._

> For delivery drivers and dispatchers, RouteLogic Velocity could make a new route version visible and acknowledgeable once it reaches the driver's app, while preserving the enterprise reporting the account values. Acting now is worth investigating because the fictional case links route-change friction with frontline adoption and renewal concerns. This concept does not by itself resolve the reported server-to-device propagation delay.

## 6. Cold-read self-review

_Read your hook back as a skeptical stakeholder. If you don't feel the urgency, that's your data._

| Question | Your answer |
|---|---|
| Is the business risk high-stakes enough to justify a new initiative? | The fictional account has renewal and frontline adoption concerns while valuing enterprise reporting; actual commercial exposure and renewal outcome are unknown (UXR-04, UXR-10). |
| Is the moment of misery systemic, or just an edge case? | UXR-02 and BUG-2044 both describe delayed reassignment updates, but prevalence, causes, and the frequency of stale-route actions need validation. |
| Does the value proposition actually remove the obstacle? | It targets driver awareness and acknowledgement after an update reaches the app; it does not fix propagation time or dashboard status lag. Measure each flow separately. |

## 7. Hypothesis draft _(finalize in Module 3)_

> Based on the fictional reports of delayed route reassignments and no push notification (UXR-02, BUG-2044), I believe that showing drivers a clear, actionable alert when a new route version reaches their app will increase the share of route changes acknowledged before the next route-dependent action, without increasing stale-route actions or harming delivery and proof-of-delivery integrity. I will compare the acknowledgement rate with a measured baseline and decide whether to proceed after a representative, instrumented pilot; the threshold and window remain to be set before testing.

## Link to full artifact

_[link to your Problem Hook Builder export]_
