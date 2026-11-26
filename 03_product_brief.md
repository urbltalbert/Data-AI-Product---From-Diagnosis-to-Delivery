# 03 — Product brief · Review Insights · FINAL (v3)

**Team:** Team 7 · **Starting point:** P8 · **Versions:** v1 — 16 October 2026 · v2 — 6 November 2026 · **v3 final — 26 November 2026** (after the prototype, the evals, the experiment and operation plans; the launch decision is in `08_launch_memo.md`). What changed since v2 is in §11.

## 1. Problem, user, do-nothing  *(from 01)*
- **Problem in one sentence (with a number):** Account managers spend ~45 min handling each of ~1,200 monthly "why did my rating drop?" inquiries (~900 h/month, ~€430k/year), leaving hotels waiting 4 days for an answer. The 45 min is a guess, not yet timed.
- **User (persona):** Claire, an account manager overseeing ~100 hotels — goal: reply within 24 h with a verifiable explanation — pain: manually reading 100–300 reviews per inquiry.
- **Do-nothing baseline:** ~760 h/month at 12 months (~€360k/year), with multi-day response delays unchanged.

## 2. The process — as-is and to-be
| # | Step | Who today | Minutes | Error rate | Cost of an error | Automate / augment / keep human (test it fails) | Trust level | Minutes after | Metric for this step |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Read the ticket and identify the hotel | Claire | 3 (guess) | 2 % (guess) | rework, ~€5 | automate — passes all 8 tests | L3, Claire audits a sample | 0 | % of inquiries detected (recall) |
| 2 | Extract two quarters of review data | Claire | 5 (guess) | 5 % wrong window (guess) | skewed comparison, ~€40 | automate — rule-based, passes all 8 tests | L4 | 0 | % of inquiries with exact date range |
| 3 | Read through 100–300 reviews | Claire | 20 (guess) | ~60 % skipped (guess) | missed driver, paid at step 4 | augment — fails test 5 (hotels require concrete "why" examples) | L2 | 3 (verify quotes) | reading time per ticket |
| 4 | Group themes and compare vs. prior quarter | Claire | 10 (guess) | 20 % theme missed (guess) | hotel acts on wrong issue, ~€100 (02_sizing) | augment — fails test 6 (low error tolerance) | L2 | 2 | top-3 overlap with human benchmark (≥ 2/3) |
| 5 | Draft the response email | Claire | 5 (guess) | 5 % (guess) | unclear reply triggers follow-up ticket | augment — fails test 5 (the reply must explain the cause in detail) | L2 | 3 | % of drafts sent with minor edits only |
| 6 | Review and send | Claire | 2 (guess) | 1 % (guess) | inaccurate data sent to client, ~€100 | keep human — fails test 6 (zero tolerance externally) | person only | 2 | 0 drafts sent without explicit approval |
| | **Total** | | **45** | | | | | **10** | handling time per ticket (S6 A/B) |

All timings above are initial estimates (guesses); they were **not** benchmarked on 20 real tickets: the minutes are to be measured in the A/B (`06_07_experiments_operations.md`).

**Where the pain sits (the two steps):** Steps 3 and 4 account for 30 of the 45 minutes.
**The way back to a person (designed first):** Fewer than 50 reviews in the quarter, predominantly non-English reviews, an off-topic or account ticket, several hotels in one ticket, or low detector confidence → no draft is generated and the ticket routes directly to Claire with the fallback reason displayed. Claire also retains a one-click "write it myself" option at any time.
**Where the governance line sits:** Between steps 5 and 6. Nothing is sent externally without Claire's approval, and no guest or staff names appear in any draft.

*Trust levels — L1 suggests · L2 drafts, a person approves · L3 acts within scope, a person samples · L4 acts autonomously under a threshold.*

### 2b. As built in the prototype (20 Nov 2026, invented data only)
| # | Step | What runs | Trust | Way back to a person |
|---|---|---|---|---|
| 1 | detect the request | TF-IDF + logistic regression, threshold 0.70 chosen on validation tickets | L3 | confidence below 0.70 → normal queue, reason shown |
| 2 | eligibility | rules: ≥ 50 reviews in the quarter, English, one hotel, not a WON'T intent, not an account matter | L4 | any failed rule → hand-over with its specific reason |
| 3 | extract | rules: two quarters, one `hotel_id` per call, names masked | L4 | unknown hotel → hand-over |
| 4 | themes | lexicon-based top 3 negative themes, counts, delta, 2 different quotes each | L2 | — |
| 5 | draft | fixed template (no LLM) | L2 | Claire edits or clicks "write it myself" |
| 6 | policy check | rules: name, other `hotel_id`, promise | L2 | block → reason shown, no draft |
| 7 | send | — | **person only** | — |

A three-position switch (`on` · `suggest_only` · `off`; an unknown value counts as `off`; a step error falls back to humans only) sits in front of all of it — tested 7 / 7 on 20 Nov 2026 by the author and on 26 Nov 2026 by the second team member (`evals/rollback_test_*.txt`).

## 3. Features — RICE and MoSCoW
Reach = monthly in-scope tickets: 1,200 × 80 % (≥ 50 reviews) × 90 % (eligible query) = 864 (02_sizing.xlsx).

| Feature | Reach / month | Impact | Confidence | Effort (p-w) | RICE | MoSCoW |
|---|---|---|---|---|---|---|
| B. Quarter-over-quarter delta per theme | 864 | 2 | 80 % | 1 | 1,382 | MUST |
| A. Top 3 negative themes with counts and 2 anonymised quotes | 864 | 3 | 80 % | 3 | 691 | MUST |
| D. Auto-send response directly to the hotel | 864 | 1 | 50 % | 1 | 432 | WON'T |
| C. Ticket panel with approve / edit / write-myself actions and timer | 864 | 1 | 80 % | 2 | 346 | MUST |
| E. Self-serve analytics portal for hotels | 3,000 | 1 | 50 % | 8 | 188 | WON'T |
| F. Automated operational recommendations ("fix breakfast queue") | 864 | 0.5 | 50 % | 2 | 108 | WON'T |
| G. Auto-draft public replies to guest reviews | 1,000 | 0.5 | 50 % | 3 | 83 | WON'T |
| H. Competitive benchmark against local peers | 864 | 0.5 | 50 % | 4 | 54 | WON'T |

- **MUST (3):** B, A, C.
- **SHOULD / COULD:** None in this release.
- **WON'T this time (5) — out of scope, 16 October:** D (auto-send), E (hotel portal), F (action recommendations), G (public review replies), H (local benchmarking). Non-English reviews also remain out of scope (handed over).
- **The feature that tests our flip assumption, and why it is a MUST:** Feature C. Our viability threshold requires ~75 % time savings (02_sizing.xlsx). Only C records elapsed time between opening and sending a draft; without it, we cannot validate the flip point despite its lower direct impact on the hotel.
- **The cut that hurt the most:** Feature D. Although its RICE score exceeds C, removing human sign-off exposes hotels to inaccurate root-cause diagnoses.
- **Built vs not built (26 Nov):** A and B are in the drafter, with the hand-over and policy rules. **C is not built** (the click-through demo is `03_prototype.html`; the timer is untested).

## 4. Data  *(details in governance.md)*
Production uses hotel guest reviews. Our eval data is **invented**: 200 hotels, 35,715 reviews and 200 eval cases (`data/make_data.py`, `data/cases_spec.py`), with three planted issues per property so the ground-truth top-3 is known before the run. **Production data has no ground-truth theme labels; the labels come from the generator, so real reviews will be harder.** No real ticket or guest is used. Scope is restricted to English reviews (other-language tickets route to humans). Under GDPR, the hotel acts as controller and LobbyIQ as processor under legitimate interest (Art. 6(1)(f)). Guest names are masked prior to drafting, queries are strictly isolated by `hotel_id`, and the window covers exactly two quarters.

## 5. Model — one rung per part
| Part | Rung planned (v2) | Rung as built | Why the rung below fails / what we saw |
|---|---|---|---|
| Request detection | 2 — classical ML (TF-IDF + logistic regression) | 2 | static keyword rules miss phrasing like "guests seem less satisfied"; it learns vocabulary, not intent: 46 % then 73 % of in-scope tickets served on two unseen sets (`evals/report_v0.md` §8–9) |
| Eligibility and account-matter rules | 1 — deterministic rules | 1 | lowest rung; the safety net that does not depend on the classifier (spec v3) |
| Quarter-over-quarter metrics | 1 — deterministic rules (SQL) | 1 | exact aggregation |
| Theme extraction | 3 — pretrained model (LLM) | **1 — lexicon** | no API key in v0; an LLM extractor is the next step |
| Response drafting | 4 — hybrid (template + LLM) | **1 — fixed template** | the template is safe and layout-stable; an LLM drafter would need its own evaluation |
| Policy guardrail (PII, cross-tenant IDs, commitments) | 1 — deterministic rules | 1 | strict regex / ID assertions |

## 6. Where it lives (integration surface)
Embedded sidebar panel inside the existing support ticketing interface alongside the hotel's message. Latency: pre-computed in batch (< 5 min) so the draft is ready when Claire opens the ticket. Layout: single-screen summary covering 3 themes, delta counts, and 2 linked quotes each. Fallback: explicit "no draft" banner stating the routing reason. Audit log (source review IDs, prompt, model version) accessible to Claire, the Head of CS, and compliance auditors. *Not built: the prototype is a command-line pipeline plus a click-through mock-up.*

## 7. Success criterion — one sentence
> On a frozen eval-set of unseen cases, at least 75 % of in-scope inquiries produce a draft that two independent graders mark as sendable after minor edits only — with zero drafts on hand-over tickets, zero guest names and zero other-hotel data.

75 % corresponds to our handling-time flip point in `02_sizing.xlsx`; on the offline eval-set we proxy it via minor-edit sendability, and measure live minutes during the A/B test.

**Status on 26 Nov 2026: not verified.**
- Automatic proxy on unseen cases: **22 / 30 = 73 %** in-scope tickets served (95 % interval 56–86 %) in `evals/report_v0.md` §9; 13 / 28 = 46 % and 24 / 30 = 80 % on the two sets before (§7–8).
- Drafts on hand-over tickets: the floor broke in 3 of 4 unseen runs (C07, C100, C188), **1 / 20** on the last one.
- Names and other-hotel data: 0 / 22 drafts on the last run.
- Two-grader agreement, measured 26 Nov on a golden set of 30 drafts: **97 % between the two graders (29 / 30, kappa 0.92); 100 % judge vs their consensus (29 / 29)** (`evals/README.md`). The set holds many bad drafts by design (8–9 of 30 sendable), so this is **not** the share of live in-scope tickets that would be sendable; that share is **not measured**.

## 8. Risks and rollback trigger
- **Primary risks:** Misidentifying the top driver sent to a hotel · leaking personal names in a draft (GDPR) · rubber-stamping drafts without review · the detector handing over too much to help, or too little to be safe.
- **Rollback trigger:** Any single draft exposing another property's data or a guest name, or > 2 hotel complaints regarding inaccurate diagnoses within a calendar month → switch `off` and revert to the manual workflow. A draft on a hand-over ticket in production is a release blocker. **Owner:** Head of Customer Success; the on-call engineer at night; the DPO for the data case (`06_07_experiments_operations.md` §4).
- **Plan:** shadow mode (no account manager sees a draft), then an A/B of 15 vs 15 account managers, 4 weeks + a 2-week tail, decision rule written before the first unit (`06_07_experiments_operations.md` §1–2).

---
*v2 — after user feedback (kept)*

## 9. What the users changed
Detailed notes in `03_user_research.md`.

| Change | Evidence |
|---|---|
| Display both compared quarters explicitly at the top of the draft | Usability tester 2 paused to check which baseline quarter was used; interviewee 2 (CSM): clients ask what period the numbers are compared against |
| Make every quote clickable to open the full source review | Usability tester 3 clicked a quote expecting the full review; interviewee 2 (CSM) redoes any check they cannot click through to |
| Count theme frequencies on negative reviews/mentions only | Interviewee 1 (hotel GM) skips positive reviews: they do not explain a drop |
| Keep non-English reviews out of scope (WON'T, routed to human) | Interviewee 3 (front office): nearly half of summer reviews are in German or Italian |

## 10. What they could not decide
- Minimum review volume required to trigger a draft (currently set at 50): to be finalised by the Head of CS after real data.
- Minimum negative mention count to surface a theme: to be calibrated by account managers during the first month of live usage.
- **Mixed tickets** (a rating drop plus an account question): handed over today by decision (spec v3); whether Claire should still get a draft is a Head of CS decision.
- Shadow-mode duration: to set with the Head of CS.
- Whether the detector should become an LLM classifier behind the same rules: a new frozen set decides.

## 11. What changed since v2 (v3, 26 Nov 2026)
| Change | Evidence |
|---|---|
| Hand-over for account matters (invoice, login, review removal, product questions) no longer depends on the classifier | C07 and C100: drafts on hand-over tickets (`evals/report_v0.md` §6–7) |
| "Other property" wording is an open gap: the floor broke again | C188 (`evals/report_v0.md` §9); the rule is written in `spec.md`, not built |
| Theme extraction and drafting built at rung 1, not 3 and 4 | `prototype/themes.py`, `prototype/draft.py` |
| Two different quotes per theme, masked names only as a last resort | defect found in the golden set (`evals/report_v0.md` §6) |
| Success criterion names the frozen set, the proxy and the two-grader number separately | proxy 80 % while the floor was broken (§7) |
| Experiment unit is the account manager, shadow mode first | `06_07_experiments_operations.md` §1 |
| Launch decision: shadow mode only | `08_launch_memo.md` |

*Sources: `02_sizing.xlsx` · `02_investment_memo.md` · `evals/report_v0.md` · `evals/README.md` · `06_07_experiments_operations.md` · `08_launch_memo.md`.*
