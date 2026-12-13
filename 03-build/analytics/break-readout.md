# Field-week readout

One page on what real people did between Lab 7 and Lab 8. Counts, never percentages.

**Our state:** B: live at https://nuskha.tuxa.ge/; the team reached 8 people outside the team — 4 relatives and 1 friend (AJ), 2 accountants via link (DK), and 1 business owner (NT) — though those sessions were not logged in `sprint-2.md`. Some sessions showed up in telemetry without per-person attribution and some client events did not reach PostHog before we identified the ad-blocker and tracking gaps; the database recorded 4 `source_opened` rows for owners not marked `test-%`.

> [!WARNING]
> **Ad blockers hide `source_opened` (our north star) from PostHog.**
> `source_opened` and `question_asked` are fired from the browser. Browser ad blockers and privacy extensions block requests to PostHog, so for anyone using one, these two events never reach PostHog, even when the person completes the journey. We saw this in our own test on 26 Nov: the server events (`document_uploaded`, `document_indexed`, `answer_returned`) arrived, while the same browser sent no browser events at all, not even a page view.
> **What this means for the numbers below:** the PostHog count of `source_opened` is a floor, not the true count. The `source_opens` table in the database records every open regardless of ad blockers, so it is the count we trust, and the reconcile in section 1 will show PostHog lower by the number of blocked opens. Server events are not affected. Fix planned: route PostHog through our own domain (reverse proxy on `nuskha.tuxa.ge`) so blockers cannot tell the requests apart.

Window for every count below: 23 Nov 2026 (first production deploy) to 13 Dec 2026, production events only (`environment = production`), read with SQL on the PostHog `events` table on 13 Dec.

## 1. Is it real?

| Source   | Count of `source_opened`              | Window           | How it was counted                                                                                   |
| -------- | ------------------------------------- | ---------------- | ---------------------------------------------------------------------------------------------------- |
| PostHog  | 1 (our own test, 26 Nov 14:37 UTC)    | 23 Nov to 13 Dec | `SELECT count() FROM events WHERE event = 'source_opened' AND properties.environment = 'production'` |
| Database | 4 rows for owners not marked `test-%` | same             | `SELECT count(*) FROM source_opens WHERE owner_id NOT LIKE 'test-%';`                                |

**Reconcile:** PostHog recorded 1 `source_opened` event (our 26 Nov test), while the database recorded 4 `source_opens` rows for non-`test-%` owners. Some sessions showed up without per-person attribution and some browser events did not reach PostHog due to ad blockers before we found the causes. Separately, one test journey fired all five events in order, `document_uploaded` → `document_indexed` → `answer_returned` → `question_asked` → `source_opened`, with the same `question_id` on the last three.

## 2. Prediction against reality

**Our prediction, pasted from `sprint-2.md` exactly as committed:** "By Lab 8: 12 `source_opened` events from real people, not our team. Also: 4 people reach `document_indexed` with status `ready`. We are wrong if: fewer than 4 `source_opened` events happen across the entire week, or more than `50%` of real uploads hit `document_indexed` with `status = failed` (because users mostly upload scanned/image PDFs without text)."

| What we predicted                   | Predicted | Actual (recorded telemetry; 8 non-team people reached)                               |
| ----------------------------------- | --------: | ------------------------------------------------------------------------------------ |
| `source_opened` events              |        12 | PostHog: 1 event; database: 4 non-`test-%` rows (unattributed)                       |
| Members reaching `document_indexed` |         4 | PostHog: 3 browsers (8 uploads total; team/external attribution not separated)       |

**Did "we are wrong if" fire?** The first condition did not fire on the database count: `source_opens` has 4 rows for owners not marked `test-%`, meeting the floor of 4, and the team reached 8 non-team people (5 via AJ, 2 accountants via link from DK, 1 business owner via NT). We still missed the 12-event target in recorded telemetry, where some sessions showed up unattributed and some browser events were missed before we identified the ad-blocker and logging gaps. The failed-indexing condition cannot be assessed from this readout because total `document_indexed` event count vs. the 8 uploads was not broken out here.

## 3. Where people stop

State B: the team reached 8 people outside the team — 4 relatives and 1 friend (AJ), 2 accountants via link (DK), and 1 business owner (NT) — though none of those sessions were logged in `sprint-2.md`. In PostHog, 7 browsers opened the page (3 browsers went past `$pageview` and 4 were pageview-only). Separately, the database records 4 `source_opened` rows for owners not marked `test-%`; browser-to-owner and unique-person counts are unavailable.

| Journey step (event name, pasted) | Observed count               | Attribution / notes                                                                             |
| --------------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------- |
| Shown / link shared               | 8 people (team-reported)     | 4 relatives + 1 friend (AJ), 2 accountants via link (DK), 1 business owner (NT); unlogged       |
| Opened the page (`$pageview`)     | 7 browsers                   | 3 browsers continued past pageview; 4 pageview-only browsers; some blocked by ad blockers       |
| `document_uploaded`               | 3 browsers (8 uploads total) | Attribution not separated per person; 4 pageview-only browsers stopped before uploading         |
| `document_indexed`                | 3 browsers                   | Attribution not separated per person                                                            |
| `answer_returned`                 | 3 browsers                   | Attribution not separated per person                                                            |
| `source_opened`                   | PostHog: 1; database: 4 rows | PostHog missed ad-blocked client events; 4 non-`test-%` DB rows (unique people unknown)         |

**Widest drop:** unlogged outreach and tracking gaps (some of the 8 sessions showed up unattributed and some browser events were blocked before we found the causes), plus 4 pageview-only browsers that stopped before uploading and 3 named interviewees in `sprint-2.md` not yet sent a tracked link.

## 4. Who is standing at the drop

**The known gap:** the team reached 8 non-team people, but sessions were not logged in `sprint-2.md`, some events were missed by PostHog before we identified the ad-blocker gap, and 4 pageview-only browsers stopped before uploading.

| Person or group (code names)                 | What reached them                                | What they did                          | What they did not do                                    |
| -------------------------------------------- | ------------------------------------------------ | -------------------------------------- | ------------------------------------------------------- |
| 2 accountants, incl. log 04 (via DK)         | Live link (`https://nuskha.tuxa.ge/`) sent by DK | Opened and tried the app via link      | Not logged in `sprint-2.md`; PostHog missed client events |
| 1 business owner (via NT)                    | Shown live by NT                                 | Walked through the live app            | Not logged in `sprint-2.md`                             |
| Relatives (4) & friend (1) (via AJ)          | Shown and tested live with AJ                    | Walked through the live app in person  | Not logged individually in `sprint-2.md`                |
| Office admin (log 11)                        | Not sent yet                                     | —                                      | Did not receive a tracked link session yet              |
| Small-company director (log 12)              | Not sent yet                                     | —                                      | Did not receive a tracked link session yet              |
| University admin (log 14)                    | Not sent yet                                     | —                                      | Did not receive a tracked link session yet              |
| 4 unknown browsers (26 Nov, 1 Dec)           | The page loaded (`$pageview`)                    | Opened `https://nuskha.tuxa.ge/` once   | Did not upload a document                               |

**One timing or count that sizes the drop, and the query or insight it came from:** the 4 answers produced in production took 46, 56, 58 and 282 seconds (`answer_returned.latency_ms`: 46110, 55700, 58160, 281968; SQL on `events`, 13 Dec). If a real person does reach the question step, a wait of about a minute is the next thing standing between them and the north star.

## 5. What the data refuses to say

| Question                                                                                                             | Who we ask (code name)          | Asked by, and by when |
| -------------------------------------------------------------------------------------------------------------------- | ------------------------------- | --------------------- |
| Would they upload a real work document to a student's website at all, or does trust stop them before the first step? | Office admin (log 11)           | GG, 14 Dec            |
| Is a one-minute wait for an answer acceptable when the alternative is searching folders by hand?                     | Relative, accountant (log 04)   | DK, 14 Dec            |
| Are their real files mostly text documents we can read, or scans and photos we cannot read yet?                      | Small-company director (log 12) | DK, 15 Dec            |

Every conversation is logged in `01-discovery/interview-logs/`, numbered on from 16 (`15-pharmacy-owner.md` is already used).

## 6. Claims

**Direction (two claims our counts support):**

1. The production pipe works end to end: one journey fired all five events in order, with matching IDs.
2. Outreach reached 8 non-team people (2 accountants via link from DK, 1 business owner via NT, 4 relatives and 1 friend via AJ), and the database recorded 4 non-`test-%` `source_opens` rows, while PostHog recorded 1 `source_opened` and 4 pageview-only browsers; some events showed up unattributed and some were missed before we identified the ad-blocker and logging gaps.

**Not yet (one claim we are tempted to make, and who we must ask first):** "Answers are too slow for ICP users." Four answers recorded in production took 46 to 282 seconds, and we have not yet run a timed, logged follow-up asking whether that wait is acceptable. Ask the accountant (log 04) during follow-up.

## 7. What changes

**Comes off the plan:** unlogged demos and PostHog-only browser tracking without a reverse proxy. Count: 8 non-team people reached, 0 logged in `sprint-2.md`, 1 PostHog `source_opened`, 4 non-`test-%` DB `source_opens` rows, and 4 pageview-only browsers.

**Goes on:** (1) handing the live link directly to the 3 remaining interviewees from `sprint-2.md` (logs 11, 12, 14) on their own device, staying through the first upload, and logging each session against `source_opens` (Experiment 1), and (2) proxying PostHog through `nuskha.tuxa.ge` so ad blockers stop hiding client events. Count: 3 remaining interviewees not sent yet.

Add to `DECISIONS.md`:

`Wk8 · Field-week read: predicted 12 source opens; team reached 8 non-team people (2 accountants via link from DK, 1 business owner via NT, 4 relatives and 1 friend via AJ), while telemetry recorded 1 PostHog source_opened, 4 non-test-% DB source_opens rows, and 4 pageview-only browsers (some events unattributed or blocked before we found the causes); unlogged demos and PostHog-only tracking come off, tracked own-device handoffs to the 3 remaining interviewees and PostHog reverse proxy go on · evidence: 03-build/analytics/break-readout.md · owner: AJ`

## 8. Who is next

**Our field table as a funnel:** reached 8 non-team people (2 accountants incl. log 04 via DK, 1 business owner via NT, 4 relatives + 1 friend via AJ; unlogged) · opened 7 PostHog browsers (3 continued past pageview, 4 pageview-only) · first step (`document_uploaded`) 3 browsers (8 uploads total) · north star (`source_opened`) 4 database rows for owners not marked `test-%` (PostHog: 1)

| Next person (code name, role)         | Channel, and our evidence for it                                                                           | Sent by | Sent in the lab? |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ------- | ---------------- |
| Office admin (`OfficeAdmin-1`)        | Clinic visit or WhatsApp/Messenger via GG (log 11 Asker: GG; uses WhatsApp, Messenger, email daily)        | GG      | No               |
| Small-company director (`Director-1`) | In-person follow-up visit via DK (log 12 Asker: DK; commitment: "allowed us to visit him for a follow-up") | DK      | No               |
| University admin (`UniAdmin-1`)       | In-person follow-up at dean's office via AJ (log 14 Asker: AJ; agreed we can come back with something)     | AJ      | No               |

**The exact message to send:**  გამარჯობა, X ვარ KIU-დან, ვისაუბრეთ იმაზე, დოკუმენტებს როგორ ინახავთ და აკონტროლებთ. თქვენი ნათქვამის მიხედვით პატარა ხელსაწყო შევქმენით: ტვირთავთ დოკუმენტს, სვამთ კითხვას ქართულად და ის გაჩვენებთ ზუსტ ფაილს და გვერდს. 10 წუთით თუ გეცლებათ ორშაბათს რომ სცადოთ ერთი რეალური დოკუმენტით?

**Target before Lab 9:** 3 remaining interviewees holding a working link.
