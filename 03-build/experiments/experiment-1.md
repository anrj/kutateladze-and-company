# Experiment 1

Written before the first day, then frozen. The commit that adds this file is the freeze: after it, only the run log and the result sections change.

**The drop this is about:** unlogged outreach and tracking gaps (`03-build/analytics/break-readout.md`, section 3): 4 pageview-only browsers stopped before `document_uploaded`, and while the team reached 8 non-team people (2 accountants incl. log 04 via DK, 1 business owner via NT, 4 relatives + 1 friend via AJ), sessions were unlogged and 3 remaining interviewees in `sprint-2.md` (logs 11, 12, 14) have not been sent a link yet.

**Baseline, measured before any change:** 8 people outside the team were reached, with 0 sessions logged in `sprint-2.md`, 23 Nov to 13 Dec. In PostHog (SQL on `events`, 13 Dec), production recorded 1 `source_opened`, 3 browsers at `document_uploaded` (8 uploads total), and 4 pageview-only browsers. Separately, the database `source_opens` table recorded 4 rows for owners not marked `test-%` (some sessions showed up unattributed and some browser events were missed before we identified the ad-blocker and logging gaps).

## The bet

| Part | Ours |
|---|---|
| Hypothesis | If the original interviewer hands the live link directly to each of the 3 remaining interviewees (logs 11, 12, 14) on their own device in person or on a call and logs each session against database `source_opens`, at least 2 of the 3 will complete the journey. |
| Change | For 3 days, the original interviewer hands the live URL (`https://nuskha.tuxa.ge/`) to each of the 3 remaining interviewees in `sprint-2.md` (logs 11, 12, 14) on **the tester's own device**, in person or on a call, and stays (without explaining the UI) until they have uploaded one real document and asked one question. |
| Metric | Count of the 3 remaining interviewees who reach `source_opened` in production during the 3 days, verified from the database `source_opens` table (unaffected by ad blockers) cross-checked against PostHog (`internal` filter on) and the live session log so each count is attributed to a named external tester. |
| Success threshold | 2 or more of the 3 reach `source_opened`, with at least 2 sessions held. |
| Failure threshold | 0 of the 3 reach `source_opened` after at least 2 sessions held. |
| Decision rule | Success: keep handing the link over in person and recruit the next cohort the same way. Failure: stop recruiting and log each session as an interview, to find out what stopped them at which step. Fewer than 2 sessions held: too few cases; extend by 3 days with the same rule. |

**Who runs it:** GG (log 11), DK (log 12), AJ (log 14) · **Starts:** 13 Dec 2026 · **Ends:** 16 Dec 2026

**What we will not change while it runs:** the product's journey and screens, the answer prompt (`03-build/evals/prompt-v0.md`), and the three people in the list.

## Run log

One line each day it runs: what happened, any case that did not follow the plan.

- 13 Dec: Experiment frozen before outreach; messages prepared for `OfficeAdmin-1` (GG), `Director-1` (DK), and `UniAdmin-1` (AJ); 0 of 3 sessions held yet (outreach starts Mon 14 Dec).

## Result (filled in when it ends, not before)

**The metric:** Pending (experiment runs 13–16 Dec 2026; 0 of 3 sessions held as of 13 Dec) · **Which threshold it met:** Pending until 16 Dec 2026

**What we did, per the decision rule:** Pending until the experiment ends on 16 Dec 2026 (decision and `DECISIONS.md` line to be added after the run closes).
