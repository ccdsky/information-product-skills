# Audience Profiles: Decision-Context Reference

Profiles are organized around **decision-making context** — not data literacy or technical sophistication. A technically sophisticated analyst who happens to be a frontline operator should be treated as a Frontline Operator for design purposes. What matters is: what decision are they making, in what context, with how much time?

---

## Profile 1: Executive

**Role examples:** CEO, VP, C-suite, Board member, Division President, Senior Director with budget authority

**Decision type:** Approve, redirect, or escalate. The executive is not analyzing — they're confirming health, spotting deviation, and deciding whether to intervene or let the organization run.

**Time available:** 2-5 minute sessions. Often context-switching between calls, travel, or back-to-back meetings. The dashboard is opened and closed, not studied.

**Mental context:** High-level orientation. They may not remember what the numbers were last week. They need enough context to interpret any single number without background.

### Design Requirements

| Requirement | Rationale |
|---|---|
| RAG status visible immediately | Cannot afford to read numbers before knowing if there's a problem |
| Units always explicit (%, $, #) | Context-switching means they may not remember the unit |
| Time windows always labeled (Q1, WTD, 12-mo) | They will misinterpret a number without the time context |
| 5-7 KPIs maximum | Working memory ceiling for at-a-glance comprehension (Miller's Law) |
| Current value + target + delta + RAG on primary view | Four fields, nothing more, on first view |
| Commentary field per KPI (1 sentence max) | Provides interpretation so they don't have to deduce it |
| Period context footer | 1-2 sentences on macro situation before they read the numbers |
| Navigation no deeper than 2 levels | If they have to drill 3 levels to find the problem, the product failed |

### What Executives Must Not See (on primary view)

- Trend charts with more than 2 series (they can't process multiple lines quickly)
- Tables with more than 6 columns
- Unlabeled benchmarks ("up 12%" — 12% vs. what?)
- Operational metrics they can't act on (e.g., daily bug counts when they're not triaging bugs)
- Any metric without an identified owner and threshold

### Primary alert signal

RAG status using both color AND text label:
- ● On Track (green)
- ◐ Watch (amber)
- ● At Risk (red)

Never use color alone — color blindness affects ~8% of males. Always pair with text.

---

## Profile 2: Operations Manager / Analyst

**Role examples:** Marketing Manager, Sales Ops, Finance Analyst, Product Manager, Customer Success Manager, Data Analyst, Engineering Manager

**Decision type:** Investigate, explain, or prioritize. The operations user is in problem-solving mode — they know something is off and need to understand why, or they're preparing to explain results to someone else.

**Time available:** 15-45 minute focused sessions. They have a specific question before they open the dashboard. They are not browsing.

**Mental context:** Domain fluency. They know what the numbers mean, what good looks like, and what changed last week. They can handle more density, operational terminology, and calculation notes.

### Design Requirements

| Requirement | Rationale |
|---|---|
| Trend context (sparklines, period comparisons) | They need to answer "is this trend or noise?" |
| Current vs. prior period, both visible | Comparison is the core analytical move |
| Annotation support | Mark events (campaign launch, product release) on charts |
| Narrative annotations on charts | 2-3 sentences explaining the key pattern |
| Drill-down capability | They need to go from "revenue is down" to "revenue in APAC is down due to enterprise segment" |
| Calculation transparency | Footnotes or info icons showing how metrics are calculated |
| Filter/segmentation controls | They often need to isolate a variable to understand causation |
| Data freshness indicator | They need to know whether to trust the current numbers |

### What Operations Users Need That Executives Don't

- More than 7 KPIs (they can scan a denser page when they know what they're looking for)
- Historical trend charts with multiple series
- Statistical context (percentile ranges, standard deviation signals)
- Filter controls for segmentation
- Export/download capability for further analysis

### Primary interaction pattern

They arrive with a hypothesis. Good design supports "confirm or disprove" mode — the page should let them answer their question without 5 clicks.

---

## Profile 3: Frontline Operator

**Role examples:** Sales Rep, Customer Service Agent, Account Manager, Field Technician, Warehouse Supervisor, Support Lead, Inside Sales

**Decision type:** Immediate response and task prioritization. The operator decides what to work on next, who to call, what alert to respond to — in real time.

**Time available:** Multiple brief sessions throughout the day, 30-90 seconds per glance. They are actively working on something else while looking at the dashboard. Split attention is the baseline state.

**Mental context:** Action-mode. Not interpretation mode. They need to see their personal queue, their personal status, and the alerts that require immediate action. Nothing else.

### Design Requirements

| Requirement | Rationale |
|---|---|
| Personal metrics only (their number, not team aggregate) | Team averages are not actionable for an individual operator |
| Unmissable alerts with clear action labels | Must stand out without interpretation: "3 CRITICAL — 2 need immediate callback" |
| Refresh time always visible | They need to know if the data is stale before acting on it |
| Action-oriented labels (verbs, not nouns) | "Callback needed" not "Contact status" |
| Zero navigation required for primary task | If their daily action requires 3 clicks, they'll stop using it |
| Mobile/responsive design | Operators are often not at a desk |
| Alert hierarchy: Critical → Warning → Healthy | They should be able to triage without reading |

### What Frontline Operators Must Not See

- Business language ("revenue attainment" → use "deals closed vs. goal")
- Team-level or company-level metrics they can't act on
- Navigation menus that require 3+ clicks to reach actionable data
- Summary charts without the action they need to take
- Any element that requires interpretation before action

### Primary interaction pattern

Glance → spot alert or personal status → act immediately or return to work. Any design that breaks this 3-step pattern fails for frontline operators.

---

## Appendix: Audience × Product-Type Fit Matrix

Use this to validate that the product type chosen in Phase 2 is appropriate for the identified audience.

| | Operational Dashboard | Analytical Report | Executive Scorecard | Reporting Object |
|---|---|---|---|---|
| **Executive** | ⚠ Mismatch | ⚠ Mismatch | ✓ Primary use case | ✓ As component of briefing |
| **Operations Manager / Analyst** | ✓ Primary use case | ✓ Primary use case | ○ Possible (as author) | ✓ As component |
| **Frontline Operator** | ✓ Primary use case | ✗ Wrong context | ✗ Wrong level | ○ Possible for single metric |

**Legend:**
- ✓ Strong fit — design normally
- ○ Possible — proceed with caution; confirm the decision type matches
- ⚠ Mismatch — flag this to the user before proceeding
- ✗ Wrong product type — recommend a different product type

### Mismatch warnings to surface in Phase 2

**Executive + Operational Dashboard:**
> "Executives typically need a Scorecard, not an Operational Dashboard. Operational dashboards are designed for people who monitor and respond in real time — is [the named executive] checking this multiple times a day and personally responding to operational alerts? Or are they reviewing status periodically and deciding whether to intervene?"

**Executive + Analytical Report:**
> "Analytical Reports are built for investigation mode — trend analysis, period comparisons, drilling into causation. Executives typically don't have 15-45 minutes to investigate. Is the goal here to help [the executive] understand what happened, or to decide whether to intervene?"

**Frontline Operator + Analytical Report:**
> "Frontline operators typically don't have time for trend analysis during active work. An Analytical Report would slow them down. Should this be a targeted Operational Dashboard showing their personal queue and alerts instead?"
