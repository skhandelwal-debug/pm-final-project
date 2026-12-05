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

**One-Click Compliance Checklist v1 (B1a)** · Author: Me · Status: Draft · Target: High-Fidelity Prototype

### 1. The big picture

**Vision.** Fleet Coordinators finish daily compliance in RouteLogic by reviewing and confirming pre-filled checks, not retyping dispatch data, so compliance stops being the step where half of them leave the product.

**Press release.**

> *RouteLogic cuts compliance logging from 14.6 minutes to under 6.* Today, Fleet Coordinators spend nearly 5× the benchmark time on compliance checks, re-entering vehicle, driver and route details RouteLogic already has. Only 48% finish in-app; the rest move to spreadsheets and messages, outside the product's compliance controls, and lose 31 minutes a day to workarounds.
>
> The One-Click Compliance Checklist pre-fills every check from today's dispatch and driver-app data. Coordinators see where each value came from, fix only what's flagged, and confirm the whole set at once. Anything missing, stale or out of policy is left blank and blocks submission until a person resolves it, so faster never means less accurate. It launches first with our largest account's coordinators.

**Success metrics**
- **Primary:** in-app compliance completion rate among pilot coordinators, from 48% to 70% (scale at 65% or more). Supporting: median compliance step time from 14.6 to 6 min or less.
- **Guardrail:** compliance data completeness and accuracy stay at or above baseline (0 pre-filled values that don't match their source record). Manager Reporting CSAT stays at or above 4.3.

### 2. The details

**User stories**

1. **As a** Fleet Coordinator starting the morning dispatch, **I want** today's compliance checks pre-filled from dispatch and driver-app data, **so that** I review instead of retyping and finish compliance in RouteLogic.
   - Opening the checklist shows every vehicle on today's routes with driver, licence expiry, hours on duty, route, stop count and pre-trip result filled wherever the source data exists.
   - Each pre-filled field shows its source and time (for example, "From dispatch · 07:42").
   - A clean set of 5 vehicles can be confirmed in one action.
2. **As a** Fleet Coordinator, **I want** missing, stale or out-of-policy data flagged before I submit, **so that** I never log a wrong compliance record.
   - A field whose source is missing or older than today is left blank and labelled with the reason.
   - Hours on duty over 11, a failed pre-trip inspection or an expired licence each require an exception note.
   - The confirm button stays disabled, and names the checks that need attention, until every issue is resolved.
3. **As a** Fleet Manager who relies on compliance reports, **I want** every check logged in RouteLogic to be complete and traceable, **so that** my reports stay trustworthy.
   - Every submitted check stores which fields were pre-filled and which a coordinator edited.
   - Exceptions are logged with the coordinator's note and can't be cleared automatically.

**Screens to build**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point: Today's dispatch** | Date header; workflow progress strip (Load fleet ✓ → Assign routes ✓ → **Compliance** → Handoff → Report); tiles for routes assigned (5/5) and compliance checks pending (0/5 done); banner "3 checks need your input. Everything else is pre-filled from today's dispatch and driver-app records."; primary button **Start compliance checks**. |
| 2 | **Feature core: Pre-filled checklist** | One card per vehicle with status badge (Ready / Needs attention); 6 fields per card (driver, licence valid until, hours on duty, route, stops, pre-trip inspection) with source stamp or flag; inline editing; exception note field when required; sticky footer with the count of checks needing attention (by vehicle ID) and the **Confirm & log all checks** button. No timer or performance figures on screen. |
| 3 | **Success: Checks logged** | Confirmation "5 of 5 compliance checks logged in RouteLogic. Next step: shift handoff."; list of exceptions with notes; button **Back to dispatch** (compliance step now shows ✓). |

**Functional requirements** (FR1–FR7 from Must have; FR8 from Should have S1, for pilot measurement)

1. **FR1 (M1):** Pre-fill driver, licence expiry, hours on duty, route, stop count and pre-trip result for every vehicle on today's routes from same-day dispatch and driver-app records. Target: at least 85% of fields pre-filled on a typical day.
2. **FR2 (M1):** Show a source stamp (system and time) on every pre-filled field. Change it to "Edited by you" when a coordinator changes the value.
3. **FR3 (M2):** One action confirms and logs all checks on the screen. No per-vehicle submit is required.
4. **FR4 (M3):** Never pre-fill from a missing source or a record dated before today. Leave the field blank and show the reason.
5. **FR5 (M4):** Block submission while any required field is empty or any exception lacks a note. The button text states how many checks need attention.
6. **FR6 (M4):** Require an exception note when hours on duty exceed 11, the pre-trip inspection is "Fail" or the licence expired before today.
7. **FR7 (M5):** On confirm, mark every check complete in RouteLogic in under 2 seconds and show the success screen. A repeat click must not create duplicate records.
8. **FR8 (S1):** Log start and submit timestamps, pre-filled vs edited field counts and exceptions for every check, for the pilot dashboard only. None of these figures are shown to the coordinator; step time and completion are reviewed by the team across the operation.

**Smart behaviors**

| Situation (If) | Outcome (Then) |
|---|---|
| Source value exists and is dated today | Pre-fill it and show "From dispatch · HH:MM" or "From driver app · HH:MM". |
| Source value is missing (for example, driver hasn't submitted the pre-trip) | Leave blank, flag "Missing from driver app – enter manually", mark the card Needs attention. |
| Source record is older than today | Leave blank, flag "Dispatch record is from yesterday – not pre-filled". |
| Hours on duty > 11 | Flag "Over 11-hour limit" and require an exception note. |
| Pre-trip inspection = Fail | Require an exception note before submit. |
| Licence expiry < today | Flag "Licence expired" and require an exception note. |
| Coordinator edits a pre-filled value | Replace the source stamp with "Edited by you" and re-run the rules for that card. |
| Every card is Ready | Enable **Confirm & log all checks**. |

**Technical constraints (what not to build)**
- No external APIs or live integrations. The prototype uses hard-coded mock dispatch and driver-app data for 5 vehicles.
- No login, roles or permissions.
- State lives in memory only (one state object, the `useState` equivalent). No database, local storage or backend.
- One self-contained HTML file with inline CSS and JS and no libraries.

### 3. The logistics

**Features out** (from Won't have)
- All check types and accounts (B1 full rollout, in Next).
- AI-generated answers for free-text or judgment checks.
- Mobile layout (B4, cut).
- Audit trail export (B9, in Later).
- Driver-side compliance input or alerts (B6, in Next).
- Any change to manager reports or the reporting data model.

**Edge cases**
- **No vehicles on today's routes:** show "No compliance checks due today" instead of an empty form.
- **Every field flagged** (dispatch sync failed): show a banner saying pre-fill is unavailable and fall back to a blank form, still in-app.
- **Coordinator clears a pre-filled value:** the field becomes required and the card returns to Needs attention.
- **Invalid entry** (hours not between 0 and 24, stops negative or not a whole number): the field blocks minus signs and, for stops, decimals; any invalid value that still gets in shows an inline error and blocks submission.
- **Double click on confirm:** one set of records is logged; the button disables after the first click.
- **Safety and hallucination guard:** the checklist only copies values that exist in a same-day source record. It never infers, estimates or generates a value, and it never clears an exception on its own. Any gap becomes a blank, flagged field a person must fill.

**Decision log**
1. **No AI-filled answers in v1.** AI could fill free-text and judgment fields, but a plausible wrong value breaks the accuracy guardrail and the trust managers place in compliance reports. v1 copies verified source data only.
2. **Pilot only, top recurring check types only.** Covering every check type and account wouldn't fit 3 engineers in 4 weeks. Proving a lift from 48% toward 65% on one account comes first; B1 scales it.

**Evals**
1. **Pre-fill accuracy:** 100% of pre-filled values match their source record across a 50-check test set, with 0 invented values.
2. **Time on task:** median time to confirm a 5-vehicle set is 6 min or less in pilot usability tests, against the 14.6-min baseline.
3. **Safety triggers:** 100% of seeded missing, stale, over-hours, failed-inspection and expired-licence cases are flagged and block submission until resolved.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

**Prototype:** [`04-roadmap/prototype.html`](prototype.html) (single file, open it in any browser)

Demonstrates the B1a core flow: a coordinator opens today's dispatch, sees that 3 checks need input and everything else is pre-filled with its source, fixes the 3 flagged checks (missing pre-trip, stale route, over-hours exception), and confirms all 5 checks in one action. Step time and field counts are logged silently for the pilot dashboard, not shown to the coordinator.
