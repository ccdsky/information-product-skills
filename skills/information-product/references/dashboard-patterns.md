# Dashboard ASCII Pattern Library

Component patterns for information products. Uses the same box-drawing character set as `ascii-mockup/references/ascii-patterns.md` for consistency when these patterns are passed to the ascii-mockup skill in Phase 4.

```
Box-drawing reference (same as ascii-mockup):
Single border:  ┌ ─ ┐ │ └ ┘ ├ ┤ ┬ ┴ ┼
Double border:  ╔ ═ ╗ ║ ╚ ╝ ╠ ╣ ╦ ╩ ╬
Arrows:         ──▶  ←  →  ↑  ↓
Separators:     ━━━  ═══  ───
```

**Annotation convention used throughout this document:**
```
● = RAG Critical / Red      ◐ = RAG Warning / Amber     ○ = RAG Healthy / Green
✓ = Pass / Correct          ⚠ = Warning                 ✗ = Fail / Violation
↑ event annotation marker   [▶ Expand] = collapsed tier  [▼ Collapse] = expanded tier
← color intent comment (not shown in actual wireframe)
```

---

## Section 1: KPI Card Patterns

### Executive KPI Card (with RAG + commentary)

The standard unit for an Executive Scorecard. Four required fields: value, target, delta, RAG status. One optional commentary field (1 sentence max).

```
┌──────────────────────────────────┐
│ Revenue Attainment  Q1 2026      │
│ ── ── ── ── ── ── ── ── ── ── ─ │
│                                  │
│   $4.2M           Target $5.0M   │
│   ─────────────────────────────  │
│   ↓ $800K below target  ● At Risk│  ← red + text label (never color alone)
│                                  │
│   Pipeline coverage dropped in   │
│   Feb; 3 enterprise deals slipped│
└──────────────────────────────────┘
```

Variations by RAG state:

```
● At Risk    ◐ Watch      ○ On Track
(critical)   (amber)      (green)
```

---

### Operational Status Card (alert state with double border)

Used for Frontline Operator and Operational Dashboard contexts. Double border signals the card is in an alert state — distinguishable from healthy cards without reading the content.

```
╔══════════════════════════════════╗
║ ● CRITICAL  Call Queue           ║  ← red text + double border = unmissable
║ ── ── ── ── ── ── ── ── ── ── ─ ║
║                                  ║
║   23 calls waiting               ║
║   Avg wait: 8m 42s               ║
║   SLA threshold: 3 min           ║
║                                  ║
║   [ Assign Agents ▶ ]            ║  ← action label, not metric label
╚══════════════════════════════════╝
```

Healthy state (single border, no visual alarm):

```
┌──────────────────────────────────┐
│ ○ HEALTHY  Call Queue            │
│ ── ── ── ── ── ── ── ── ── ── ─ │
│                                  │
│   4 calls waiting                │
│   Avg wait: 0m 52s               │
│   SLA threshold: 3 min           │
└──────────────────────────────────┘
```

---

### Neutral Metric Card (Reporting Object)

Single responsibility. Title states metric + time window. No navigation, no drill-down, no secondary metrics. One callout annotation if needed.

```
┌──────────────────────────────────┐
│ Revenue — Q1 2026                │  ← metric + time window in title (required)
│ ── ── ── ── ── ── ── ── ── ── ─ │
│                                  │
│         $4.2M                    │
│                                  │
│   ↓ 16% below $5.0M target ←── Pipeline shortfall drove miss in Feb
└──────────────────────────────────┘
```

---

## Section 2: Alert Status Bar

Used at the very top of Operational Dashboards. Viewer sees aggregate system health in one line before looking at any individual metric. Must be the first element, above the fold.

```
┌──────────────────────────────────────────────────────────────────────┐
│  ● 3 CRITICAL   ◐ 5 WARNING   ○ 12 HEALTHY      Last updated: 14:23 │
└──────────────────────────────────────────────────────────────────────┘
```

With no alerts (all healthy):

```
┌──────────────────────────────────────────────────────────────────────┐
│  ○ ALL SYSTEMS HEALTHY  (20 monitored)           Last updated: 14:23 │
└──────────────────────────────────────────────────────────────────────┘
```

With critical-only pattern (high-alert operational context):

```
╔══════════════════════════════════════════════════════════════════════╗
║  ● 3 CRITICAL  — Call Queue, Fulfillment Lag, API Error Rate         ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

## Section 3: KPI Zone Layout Patterns

### Executive Scorecard (5-7 KPI grid with period context footer)

```
┌──────────────────────────────────────────────────────────────────────┐
│  Q1 2026 Business Review  ·  As of March 5, 2026                     │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │ Revenue          │  │ Pipeline Coverage│  │ Customer Churn   │   │
│  │ $4.2M / $5.0M    │  │ 2.1× / 3.0× tgt  │  │ 2.1% / 1.5% tgt  │   │
│  │ ↓ 16%  ● At Risk │  │ ↓ 30%  ● At Risk │  │ ↑ 0.6%  ◐ Watch  │   │
│  │ Pipeline slippage│  │ Feb enterprise   │  │ SMB segment only │   │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘   │
│                                                                      │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │ NPS              │  │ Headcount        │  │ Gross Margin     │   │
│  │ 52 / 55 target   │  │ 147 / 150 plan   │  │ 68% / 65% target │   │
│  │ → flat  ◐ Watch  │  │ 3 open ○ On Track│  │ ↑ 3pts ○ On Track│   │
│  │ New cohort lower │  │ 2 offers pending │  │ Mix shift to ent.│   │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘   │
│                                                                      │
├──────────────────────────────────────────────────────────────────────┤
│  Context: Two enterprise deals slipped from Feb to Q2; pipeline      │
│  coverage is the leading concern. All other KPIs stable or better.  │
└──────────────────────────────────────────────────────────────────────┘
```

**Notes on this pattern:**
- Period context footer is mandatory (last row): 1-2 sentences before the viewer interprets
- Commentary field in each KPI card (bottom line): 1 sentence, not a label
- RAG uses color intent (● At Risk / ◐ Watch / ○ On Track) + text — both always present
- Grid max: 3 across × 2-3 rows = 6-9 cards. Enforce 7 max for Tier 1.

---

### Annotated Trend Chart Panel (Analytical Report)

Headline above chart → chart with inline annotations → observation below. Spatial contiguity: annotations on the chart, not in a legend.

```
┌──────────────────────────────────────────────────────────────────────┐
│  Paid acquisition cost rose 40% in Q4 while organic held flat.       │  ← pre-training headline
│  ── ── ── ── ── ── ── ── ── ── ── ── ── ── ── ── ── ── ── ── ──   │
│                                                                      │
│    Cost per Acquisition by Channel — Jan–Dec 2025                   │
│                                                                      │
│  $120 │                                          ↑ iOS14 impact      │
│       │                                    ╭─────────────────╮       │
│   $80 │             ╭────────────────╮     │   Paid Social    │       │
│       │             │    Organic     │╌╌╌╌╌╯                │       │
│   $40 │─────────────╯                ╰──────────────────────╯       │
│       │                                                              │
│       Jan   Feb   Mar   Apr   May   Jun   Jul   Aug   Sep   Oct  Nov  Dec
│                                                                      │
│  Organic search CPA remained stable at $42–48. Paid social CPA      │  ← observation below
│  crossed $100 in October following iOS 14.5 attribution changes.    │
└──────────────────────────────────────────────────────────────────────┘
```

**Notes on this pattern:**
- Headline (top): states the finding, not the topic
- Annotations (inline, `↑` marker): placed adjacent to the data they describe
- Observation (bottom): 1-2 sentences interpreting the finding; positioned below chart, adjacent
- Line labels directly on lines (no external legend box)

---

### Full Operational Dashboard Frame

```
┌──────────────────────────────────────────────────────────────────────┐
│  Operations Center  ·  Support Team  ·  Last updated: 14:23         │
├──────────────────────────────────────────────────────────────────────┤
│  ● 2 CRITICAL   ◐ 4 WARNING   ○ 8 HEALTHY                           │  ← alert status bar
╠══════════════════════════════════════════════════════════════════════╣
║  ● CRITICAL  Call Queue: 23 waiting  Avg: 8m 42s  SLA: 3 min        ║  ← critical alert (double border)
╠══════════════════════════════════════════════════════════════════════╣
║  ● CRITICAL  Fulfillment Lag: 4.2 hrs  Target: <2 hrs               ║
╠══════════════════════════════════════════════════════════════════════╣
│                                                                      │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │ ◐ Chat Queue     │  │ ◐ Ticket Backlog  │  │ ○ Email Response │   │
│  │ 12 waiting       │  │ 47 open          │  │ Avg 2.1 hrs      │   │
│  │ Avg: 2m 15s      │  │ 8 > 24 hrs       │  │ Target: <4 hrs   │   │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘   │
│                                                                      │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │ ○ Escalations    │  │ ○ CSAT Today     │  │ ○ First Contact  │   │
│  │ 3 open           │  │ 4.6 / 5.0        │  │ Resolution: 78%  │   │
│  │ None critical    │  │ 5-day avg: 4.5   │  │ Target: 75%      │   │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘   │
└──────────────────────────────────────────────────────────────────────┘
```

**Notes on this pattern:**
- Alert status bar: always first, always above fold
- Critical alerts: double-border rows immediately below the status bar
- Healthy/Warning cards: grid below critical section
- No narrative text on operational dashboards — operators act, they don't read
- "Last updated" timestamp: always visible without scrolling

---

## Section 4: Segmenting Patterns (Tier Hierarchy)

### Tab Bar for Drill-Down

Used when Tier 3 detail exists but should not be visible by default. Tab labels tell the viewer what clicking will reveal.

```
┌──────────────────────────────────────────────────────────────────────┐
│  [ Summary ▼ ]  [ By Region ]  [ By Segment ]  [ By Rep ]           │  ← tab bar; active tab marked
├──────────────────────────────────────────────────────────────────────┤
│  SUMMARY VIEW — Tier 1 metrics visible here                          │
└──────────────────────────────────────────────────────────────────────┘
```

### Expand/Collapse Affordance (Tier 1 → 2 → 3 inline)

```
┌──────────────────────────────────────────────────────────────────────┐
│  TIER 1 — Revenue Attainment                                         │
│  $4.2M of $5.0M target  ●  At Risk                                   │
│  [▶ Expand: Revenue by Segment]                                      │  ← collapsed Tier 2
└──────────────────────────────────────────────────────────────────────┘

When expanded:

┌──────────────────────────────────────────────────────────────────────┐
│  TIER 1 — Revenue Attainment                                         │
│  $4.2M of $5.0M target  ●  At Risk                                   │
│  [▼ Collapse: Revenue by Segment]                                    │  ← expanded Tier 2
├──────────────────────────────────────────────────────────────────────┤
│    Enterprise:  $2.8M / $3.2M  ↓ 12%  ◐ Watch                       │
│    Mid-Market:  $1.0M / $1.1M  ↓  9%  ◐ Watch                       │
│    SMB:         $0.4M / $0.7M  ↓ 43%  ● At Risk                      │
│                                                                      │
│    [▶ Expand: Enterprise Deal Detail]                                │  ← Tier 3, still collapsed
└──────────────────────────────────────────────────────────────────────┘
```

**Notes on this pattern:**
- `[▶ Expand: label]` — collapsed state; label tells viewer what they'll see
- `[▼ Collapse: label]` — expanded state; viewer can re-collapse
- Tier 3 is shown as `[▶ Expand]` inside an already-expanded Tier 2 section — never both open by default
- This pattern satisfies the Segmenting principle: Tier 1 is always visible; Tier 2-3 are accessible but not competing

---

## Section 5: Annotation Conventions Summary

Quick reference for all annotation markers used in this library:

| Symbol | Meaning | Usage |
|---|---|---|
| `●` | RAG Critical (red) | KPI card + status bar + alert row |
| `◐` | RAG Warning (amber) | KPI card + status bar |
| `○` | RAG Healthy (green) | KPI card + status bar |
| `✓` | Pass / Correct | CTML check output |
| `⚠` | Warning / Issue | CTML check output; skill warnings |
| `✗` | Fail / Violation | CTML check output; final check |
| `↑ label` | Event annotation | Inline on charts (Signaling principle) |
| `[▶ Expand]` | Collapsed tier | Segmenting pattern (expand affordance) |
| `[▼ Collapse]` | Expanded tier | Segmenting pattern (collapse affordance) |
| `← comment` | Color intent note | Design spec annotation, not rendered |

**Color intent notation** (for implementation handoff):
```
● At Risk     ← render as red fill or red text
◐ Watch       ← render as amber/orange fill or amber text
○ On Track    ← render as green fill or green text
double border ← render as red border (critical alert state)
single border ← render as standard border (healthy/warning state)
```
