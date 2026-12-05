# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**Scenario:** RouteLogic Velocity · **Initiative:** Velocity · **Persona:** Fleet Coordinator
**Primary metric (M3):** in-app compliance completion rate among coordinators (48% → 70%)
**Guardrails:** compliance data completeness and accuracy at or above baseline; Manager Reporting CSAT ≥ 4.3 (currently 4.5)
**Team constraint:** 4 engineers, 1 month

Clickable version: [`roadmap.html`](roadmap.html)

**Scoring rules.** Value 4–5 is high value; Effort 1–2 is low effort. Quick Win = high value, low effort. Major Project = high value, high effort. Fill-In = low value, low effort. Time Sinker = low value, high effort. Buckets: 70 Core improves the existing core product; 20 Adjacent extends it to a new use or channel; 10 Explore is a new, unproven bet.

### Scoring

| ID | Feature | Value (1 to 5) | Effort (1 to 5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist (v1: pre-filled form for the pilot account) | 5 | 3 | Major Project | 70 Core | Now | Attacks the moment of misery directly: pre-filling from dispatch data cuts the 14.6-min step and should lift compliance completion from 48%. |
| B1 | One-Click Compliance Checklist (full rollout) | 5 | 4 | Major Project | 70 Core | Next | Scales B1a to all accounts and check types once the pilot shows completion ≥ 65% with data accuracy at baseline. |
| B2 | Smart Daily Report Auto-Fill | 4 | 4 | Major Project | 10 Explore | Later | Coordinators rate Reporting 1.3/5 and only 18% file the report, but AI-written report data is unproven and touches the Manager Reporting guardrail. |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | 70 Core | Next | Our pivot path: handoff completion is 31% (+6.8 min vs benchmark), the next-largest gap after compliance. Completing handoff in-app also carries compliance status forward, protecting in-app compliance completion across shifts. |
| B4 | Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | 20 Adjacent | Cut | Rebuilding the whole surface for mobile doesn't fit 4 engineers in a month, and we have no evidence coordinators do compliance on mobile. |
| B5 | Step Progress Indicator | 4 | 1 | Quick Win | 70 Core | Now | 69% abandon after route assignment; showing the remaining steps nudges coordinators through compliance and gives us per-step funnel tracking. |
| B6 | Driver Alert Notifications | 4 | 2 | Quick Win | 20 Adjacent | Next | Pushes route changes and compliance flags to drivers, closing the 8–15 min reassignment lag (BUG-2044) that drives the WhatsApp workaround. Pushing compliance flags to drivers lets them fix missing data at the doorstep, so coordinators can complete compliance logging in-app. |
| B7 | Contextual AI ETA Display | 2 | 2 | Fill-In | 10 Explore | Later | Only 11% adoption and no link to compliance completion; a low-cost test of whether inline placement lifts AI usage. |
| B8 | Fleet Analytics Manager View | 3 | 4 | Time Sinker | 20 Adjacent | Cut | Managers already rate Reporting 4.5/5; this serves buyers, not the coordinator friction we're fixing. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 70 Core | Later | Useful for audits once in-app compliance data is complete, but it doesn't move completion this quarter. |
| B10 | In-App Coordinator Training | 3 | 2 | Fill-In | 70 Core | Later | Coordinators already adopt the features (77% use the checklist); the problem is a slow step, not missing know-how. |

### Now

_This cycle (4 weeks, 4 engineers). One major project v1 plus one quick win, both aimed at in-app compliance completion._

| ID | What ships | Team | Done when |
|---|---|---|---|
| B1a | Pre-filled compliance form for the top recurring check types: vehicle, driver and route fields auto-filled from dispatch data, so the coordinator reviews and confirms instead of typing. Released behind a flag to the largest account's coordinators. | 3 engineers, weeks 1–4 | End of week 4: live for at least 30 pilot coordinators, median compliance step time ≤ 6 min in internal testing, and required-field validation shows completeness at or above baseline. |
| B5 | Progress indicator across the 5 dispatch steps (load fleet → assign routes → compliance → handoff → report), with an event logged at each step. | 1 engineer, weeks 1–2; same engineer scopes B6 in weeks 3–4 | End of week 2: visible on every step for all coordinators, and per-step completion events flowing into the funnel dashboard so we can measure B1a's lift. End of week 4: B6 scope ready (push setup and driver-app changes), so it can ship first next cycle. |

### Next

_Next one to two cycles, scoped but not started._

| ID | Feature | Scope |
|---|---|---|
| B1 | One-Click Compliance Checklist (full rollout) | Extend pre-fill to all check types and accounts after the pilot clears ≥ 65% completion and the guardrails hold. |
| B3 | Shift Handoff Wizard | Guided handoff that carries open stops and compliance status to the next coordinator, targeting the 31% handoff completion. |
| B6 | Driver Alert Notifications | First to ship next cycle, scoped during Now weeks 3–4. Push route changes and compliance flags to the driver app in under 2 min, replacing WhatsApp check-ins. |

### Later

_Explore bets and Fill-Ins. Each is a distraction this quarter._

| ID | Feature | Outcome | Requested by |
|---|---|---|---|
| B2 | Smart Daily Report Auto-Fill | Coordinators file the daily report in one click, lifting report completion from 18% without lowering report accuracy. (10 Explore) | M3 data |
| B7 | Contextual AI ETA Display | Learn whether inline placement lifts AI ETA adoption above 11%. (10 Explore) | M3 adoption data |
| B9 | Compliance Audit Trail Export | Admins produce a regulatory audit pack in one click from in-app compliance records. | Legal / CS |
| B10 | In-App Coordinator Training | New coordinators complete their first full dispatch workflow in-app on day one. | CS |

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B4 | Mobile-First Coordinator Dashboard | Time Sinker: a full mobile rebuild (Effort 5) is beyond 4 engineers in a month, and nothing in M2 or M3 shows coordinators working on mobile. Revisit if research shows it. |
| B8 | Fleet Analytics Manager View | Time Sinker: managers already rate Reporting 4.5/5, so this adds little and pulls effort away from the coordinator friction behind churn. |

### Now lane mix (70 / 20 / 10)

**Now: 100 / 0 / 0.** Both Now items (B1a, B5) are 70 Core. That's deliberate: with 4 engineers and one month, all capacity goes to the primary metric. Of the explore bets, B7 is low value (2), and B2 is high value (4) but a Major Project that wouldn't fit beside B1a this cycle, so neither takes the second Now slot.

Across the whole roadmap (Now + Next + Later, 9 rows): 6 Core / 1 Adjacent / 2 Explore, about **67 / 11 / 22**. Adjacent (B6) arrives in Next, and both Explore bets sit in Later.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
