# Competitive Analysis & Journey Map (Module 2)

## Current persona (updated in M3)

> In M2 I researched the **Frontline Driver**. In M3, the data showed the clearest, most costly friction sits with the **Fleet Coordinator**, so the persona changed. The original M2 responses below are kept unchanged as the research record; driver pain is now treated as the downstream effect of coordinator friction.

- **Role:** Fleet Coordinator
- **Goal:** Get every driver dispatched and close the shift on time, with compliance logged correctly.
- **Friction / moment of misery:** Compliance logging takes coordinators nearly 5× the benchmark time (14.6 vs 3 min), so half of them abandon it in RouteLogic and finish it outside the product, beyond its compliance controls.
- **External tools:** the WhatsApp group (now "the real system"), spreadsheets, phone calls to drivers.
- **Evidence:** only 48% complete compliance logging in-app; coordinators rate compliance 2.2/5 and lose 31 min a day to workarounds; Coordinator NPS fell from +18 to −12 (M3 data). The dispatch dashboard lags 20–60 min (BUG-2072, UXR-09) and reassignments take 8–15 min to reach drivers (BUG-2044, UXR-02), so daily coordination moved to WhatsApp (M2 research).
- **Primary success metric:** in-app compliance completion rate, 48% → 70% (scale at 65% or more; the pilot A/B test detects +12 pts or more).
- **Guardrails:** compliance data completeness and accuracy at or above baseline; Manager Reporting CSAT at or above 4.3 (currently 4.5).
- **Feature under test:** One-Click Compliance Checklist v1 (B1a), see [`04-roadmap/roadmap-prd-prototype.md`](../04-roadmap/roadmap-prd-prototype.md).

## Original M2 responses (Frontline Driver)
- **Role, who are you solving for? (the specific user segment or profile):** Frontline Driver
- **Goal, what is this user ultimately trying to achieve?:** Finish the route quickly, logging each delivery in seconds and without backtracking.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Marking a stop delivered takes 3 taps across 3 screens at the doorstep (UXR-01, BUG-2055). Mid-route the app can crash and lose the remaining stops (UXR-03, BUG-2031), or go blank offline (UXR-06, BUG-2050). The moment of misery is when the driver gives up on the app and texts the dispatcher, calls the office, or uses a paper manifest. 5 of 7 drivers in the focus group already carry one (UXR-12).
- **External tools, the outside platforms or tools the user is forced to use:** Text, Paper manifest, phone call
- **The process, the 3 to 5 manual steps the user takes to get the job done:** Texting the dispatcher instead of marking a stop delivered, Calling the office after a crash, Carrying a paper manifest or a screenshot as backup, Retaking proof-of-delivery photos up to 3 times
- **Core frustration, the exact moment the process feels most “broken”:** Overriding the suggested route every day
- **The evidence, a specific quote or behavior from the research that proves this:** it ignores closed roads and loading docks (UXR-05, BUG-2068)
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** [journey-map.md](journey-map.md)
