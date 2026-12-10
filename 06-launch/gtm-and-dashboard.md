# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

_A concise overview of your launch plan: channels, launch size, and overall strategy._

### GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | One-Click Compliance Checklist v1 |
| Goal | Engagement |
| Launch tier | M, Targeted |

#### Goal & Audience
- **Goal:** Engagement, This isn't a new product for a new market. It fixes a step existing users already reach and abandon.
- **Target audience:** Primary: Fleet Coordinators at our largest enterprise account (the 30-coordinator pilot), especially those who currently abandon compliance.
Secondary: Managers and admins at the same account who rely on the compliance data in their report.

#### Launch Tier
- **M, Targeted**, Reach: about 30 Fleet Coordinators and their managers in our existing customer base.
Revenue impact: high. This is our largest account, which is trialing a leaner competitor.
Risk of silence: if coordinators aren't told the checklist is pre-filled, they'll keep defaulting to spreadsheets and WhatsApp. And if managers don't hear that we fixed their biggest complaint, the renewal conversation happens without it.
That calls for direct, targeted comms.

#### Channels
1. **Owned: In-app first-run card shown once to variant-arm coordinators at the pilot account: "Compliance is now pre-filled. Fix only what's flagged, then confirm all."**
2. **Owned: Engagement Manager runs a 30-min kickoff with the account's fleet and ops managers: what changes, how flags protect data accuracy, how the pilot will be judged and when results arrive. Coordinators are assigned to arms at random; no opt-in.**
3. **Earned: A couple of coordinators become advocates and share their experience internally with other coordinators.**

#### Enablement & Assets
pilot one-pager for managers (what changes, how flags protect accuracy, how results are judged); Support FAQ (why a field is blank or flagged, stale data, exception notes, correcting a pre-filled value); in-app first-run copy; a 2-minute walkthrough video recorded from the prototype; release notes.

#### Ownership, Budget & Timeline
- **Ownership & budget:** I (PM) own the launch plan, daily guardrail checks, the results read-out and first-line triage of pilot issues (acknowledged within 4 business hours). Engineering lead owns the feature flag by arm, tracking in both arms, and fixes; any pre-filled value that doesn't match its source is a guardrail breach, fixed the same day. Designer owns the first-run copy and walkthrough video. Engagement Manager owns the manager one-pager, kickoff and renewal conversation. Support lead owns the FAQ and Support briefing. No paid spend; the asks are about 4 hours of Engagement Manager time and a half-day Support briefing.
- **Timeline:** Phase 1: Week 1-2 (ramp up) manager kickoff, flag on for the variant arm, ramp-up.
Phase 2: Week 3-6 (measurement) - Customer adoption during pilot. The experiment runs on stable conditions; guardrails checked daily.
Phase 3, week 7+ (read): read results and decide (ship, iterate or stop); then share the case study internally and with the pilot account's managers.

#### Success Metrics
- **Metrics:** In-app compliance completion rate, from 48% to 60% or more of coordinator-days (70% target)
Median compliance step time down from 14.6 to 6 min or less.
Guardrail: compliance data accuracy no more than 1 pt below control, with 0 pre-filled values that don't match their source.
- **Bad signal to watch for:** By the end of week 2, under 60% of variant coordinators have completed compliance in-app, or more than 15% of pre-filled values are edited. Action: pause before measurement, fix the cause, then restart the measurement window.
- **Likely post-launch decision:** Iterate to address any issues, then double down if completion rises significantly (+12 pts or more) with guardrails holding

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| In-app compliance completion rate (primary) | 48% of coordinator-days | 60% or more to ship (+12 pts); 70% goal, scale at 65% | Weeks 3–6 (4 weeks after a 2-week ramp), read in week 7 |
| Median compliance step time (supporting) | 14.6 min | 6 min or less | Weeks 3–6 |
| Compliance data completeness and accuracy (guardrail) | Control arm | No more than 1 pt below control; 0 pre-filled values that don't match their source | Checked daily, weeks 1–6 |
| Exceptions logged per 100 checks (guardrail) | Control arm | No more than 20% below control | Checked daily, weeks 1–6 |
| Manager Reporting CSAT (guardrail) | 4.5 | 4.3 or higher | End of pilot (week 7) |
