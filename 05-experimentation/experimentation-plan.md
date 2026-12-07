# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** Based on only 48% of coordinators completing compliance logging in-app (14.6 min vs a 3-min benchmark), 31 minutes lost daily, Coordinator NPS falling from +18 to −12, and interviews showing the WhatsApp group has become "the real system", we believe that solving compliance logging that takes nearly 5× the benchmark time for Fleet Coordinators will result in coordinators completing their daily workflow inside RouteLogic instead of workarounds, cutting time lost and complexity-driven churn risk, as measured by a 22-point increase in in-app compliance completion (48% to 70%). We will protect compliance data accuracy and Manager Reporting CSAT (≥ 4.3) and make a go/no-go decision after a 6-week pilot with at least 30 coordinators, scaling if completion reaches 65% or more.
- **From M3, your primary success metric & guardrail metric:** Primary: in-app compliance completion rate among Fleet Coordinators, from 48% to 70% (scale at 65% or more). Supporting signal: median compliance step time from 14.6 to 6 min or less.
Guardrail: compliance data completeness and accuracy must not drop below baseline, and Manager Reporting CSAT must stay at or above 4.3 (currently 4.5).
- **From M4, the feature you scoped in your PRD this is what you're testing:** One-Click Compliance Checklist v1 (B1a). Compliance checks are pre-filled from same-day dispatch and driver-app data (driver, licence expiry, hours on duty, route, stops, pre-trip result), each with its source shown. Missing, stale or out-of-policy values are left blank and block submission until resolved. The coordinator confirms all checks in one action. It ships to at least 30 coordinators at our largest account.

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** One-Click Compliance Checklist v1
- **Persona pull your M2 persona:** Fleet Coordinator
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** coordinators completing daily compliance logging in RouteLogic instead of abandoning it for spreadsheets and messages
- **Primary success metric the one number that defines success, from M3:** In-app compliance completion rate (% of coordinator-days with every check submitted in RouteLogic)
- **Baseline rate today's rate of your primary metric, from your M3 data:** 48% of coordinator-days currently end with compliance logged in-app (14.6 min median vs a 3-min benchmark)
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Compliance data completeness and accuracy 
Boundary: 1 pt below control, or any pre-filled value that doesn't match its source record
Second guardrail: exceptions logged per 100 checks must not fall more than 20% below control.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** +12 pts (48% → 60%)
- **Sample size per arm use the calculator in the builder, baseline + MDE:** 270 coordinator-days (15 coordinators × 20 working days)
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** 50 / 50, randomized by coordinator, so each person always sees the same version. Duration: 4 weeks of measurement (20 working days, ≥ 2 weekly cycles) after a 2-week ramp-up.
- **Significance threshold p < 0.05 is standard, explain any deviation:** p<.05 (95%)

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Current experience: Every info in the form needs to be filled by hand, even though system already has some information from previous steps in the workflow, so the step takes 14.6 min and half of coordinators abandon it. 
M2 moment of misery: daily coordination has moved to WhatsApp, which has become "the real system." The coordinators who abandon finish compliance in spreadsheets and messages, outside RouteLogic's compliance controls.
M3 workflow data:

Completion drops from 71% at route assignment to 48% at compliance.
The step takes 14.6 min vs a 3-min benchmark.
Coordinators lose 31 min a day to workarounds and rate compliance 2.2/5.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** the compliance step is pre-filled from same-day data and confirmed in one action. Everything else matches control.
Screen 1, Today's dispatch: shows "3 checks need your input. Everything else is pre-filled from today's dispatch and driver-app records," and a Start compliance checks button.
Screen 2, Pre-filled checklist: one card per vehicle with a Ready / Needs attention badge and 6 fields (driver, licence valid until, hours on duty, route, stops, pre-trip inspection), each with a source stamp or a flag. Fields can be edited inline, an exception note appears when required, and a sticky footer shows the checks needing attention and the Confirm & log all checks button.
Screen 3, Checks logged: "5 of 5 compliance checks logged in RouteLogic. Next step: shift handoff," plus the exceptions with their notes.
Functional requirements:

FR1: pre-fill only from same-day records.
FR2: show a source stamp on each field, or "Edited by you."
FR3: one action confirms all checks.
FR4: never pre-fill from missing or stale data; leave the field blank and flag it.
FR5: block submission until all required fields are filled.
FR6: require an exception note for over 11 hours, a failed inspection or an expired licence.
FR7: log checks in under 2 seconds with no duplicate submits.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** App and product: same RouteLogic app version and release cycle, same dispatch board and route optimizer, same compliance rules (11-hour limit, licence and inspection requirements), and the same required fields and record format stored for manager reports.
Communications: same notifications and alerts. Driver Alerts (B6) is not shipped during the test.
Onboarding and support: same onboarding and training (no new coordinator training, B10), same support channels.
Data: the same dispatch and driver-app data feeds.
Step progress indicator (B5): it ships to both arms before the 2-week ramp ends, or is held back from both until the test ends.
Measurement: step timestamps, completion events and exception logging (FR8) are recorded in both arms the same way, so control is measured the same way as the variant.

Randomization is by coordinator, so no one switches arms or sees both versions.

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that One-Click Compliance Checklist v1 for Fleet Coordinator will result in coordinators completing daily compliance logging in RouteLogic instead of abandoning it for spreadsheets and messages, as measured by a +12 pts (48% → 60%) change in In-app compliance completion rate (% of coordinator-days with every check submitted in RouteLogic) within 4 weeks of measurement (after a 2-week ramp-up). We will protect Compliance data completeness and accuracy throughout the test.
- **Your shipping criteria (filled in):** We will SHIP if In-app compliance completion rate (% of coordinator-days with every check submitted in RouteLogic) improves by ≥ +12 pts (48% → 60%) at p<.05 (95%) and Compliance data completeness and accuracy does not reach 1 pt below control, or any pre-filled value that doesn't match its source record after 4 weeks of measurement (after a 2-week ramp-up). We will ITERATE if direction is positive but lift is below MDE. We will KILL if the primary metric shows no improvement or moves negatively. The read date is fixed at the end of 4 weeks of measurement (after a 2-week ramp-up), no results reviewed before then.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** The MDE was hardest. My M3 goal was +22 pts (48% → 70%), but with only 30 coordinators the test can reliably detect +12 pts (48% → 60%). The goal didn't change: 70% is still the target and 65% the bar to scale. But +12 pts is now the floor that proves the feature works.
