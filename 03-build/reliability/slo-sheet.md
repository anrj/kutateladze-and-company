# SLO sheet

One promise. Not a list.

| | |
|---|---|
| **The promise, in our user's words** | "When I need one paper right now, I get the answer and the page it is on in under half a minute." The moment it matters is when someone is waiting: a tax inspection asking for a primary document (log 04, a 500 GEL fine when it could not be produced), an inspector asking for a service receipt (log 15), a boiler repair under warranty (log 03). A minute of waiting there is the same as searching the folder by hand. |
| **Indicator (how we measure it)** | `answer_returned.latency_ms` (server-side, so ad blockers do not affect it; defined in `03-build/analytics/event-schema.md`), read in PostHog as the share of `answer_returned` events in production with `latency_ms <= 30000`, internal users excluded. The database holds the same number in `questions.latency_ms` as a cross-check. |
| **Target and window** | 90 percent of answers returned within 30 seconds, over a rolling 28 days. |
| **Error budget** | 10 percent of answers in the window may take longer than 30 seconds: 1 in every 10 answers. For example, 30 answers in 28 days allow 3 slow ones. |
| **What we do when the budget is spent** | No new features ship until answers are back inside the target; the next sprint's first story is answer speed (model choice, number of chunks sent, fallback order). AJ decides, as owner of the engine. |
| **Today, with honest numbers** | 4 measurements recorded in production (23 Nov to 13 Dec; team/unattributed sessions): 46, 56, 58 and 282 seconds. 0 of 4 are within 30 seconds; the worst took 282 seconds. Four measurements are far too few to claim any target, and today we would miss it on every one. |
| **Known risk** | The answer model. On the free tier, Gemini can be slow or overloaded, and when the main model fails the engine tries each fallback model in turn, which is how one answer took 282 seconds. Also: the database wakes from sleep on the first request after a quiet period. |
