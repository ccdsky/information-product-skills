# Mayer's CTML: Quality Checklist for Information Products

**How to use this document:** This is a quality *filter* applied in Phase 3, after design intent is clear from the Product Brief. Do not use it as a scoring rubric or run through all 12 principles for every product. Scan for violations in the 6 most commonly broken principles, report only the violations, and move on.

The goal is to catch cognitive load problems before they get drawn into a wireframe — not to produce a compliance score.

---

## The 6 Most Commonly Violated Principles

### 1. Coherence Principle

**One-sentence translation:** Every element on the page should serve the decision identified in the Product Brief. If it doesn't, remove it.

**Pass criteria:**
- You can connect every visible metric to a specific decision or action from Phase 1
- No "nice to have" metrics that don't appear in the confirmed metrics list
- No decorative elements that compete for attention without adding information

**Violation signals:**
- Metrics carried over from a previous report "because they've always been there"
- Summary totals shown alongside rates/ratios that make the totals redundant
- Charts that explain company history to a viewer making a daily operational decision
- Marketing-style logos, banners, or color blocks that compete with data

**Mandatory exception:** None. The coherence principle has no exceptions for information products.

**Common violation example:**
> "Total Emails Sent" appearing on a dashboard where the decision is about campaign conversion rate. Total volume doesn't connect to the conversion decision — it's coherence noise.

---

### 2. Signaling Principle

**One-sentence translation:** The most important thing on the page should be visually dominant. If the Tier 1 metric doesn't immediately draw the eye, the design failed.

**Pass criteria:**
- Tier 1 metrics are visually distinct from Tier 2 and Tier 3 (size, position, weight, or border)
- The viewer's eye goes to the primary decision question first without effort
- Alert states (red/amber) are immediately visible at page load without scrolling

**Violation signals:**
- Equal visual weight for everything on the page (12 metrics all the same size)
- Tier 1 metrics buried below charts, headers, or navigation
- Alert status accessible only through color (not size or position signal)
- Dense legend-heavy charts where the key insight isn't pre-labeled

**Mandatory exception:** None. However, note that RAG status requires BOTH color AND text (see Redundancy principle below) — that's a signaling enhancement, not a violation.

**Common violation example:**
> A dashboard with 12 metrics displayed in an identical 3×4 grid. The viewer's eye has no signal about where to start. Tier 1 and Tier 3 compete equally.

---

### 3. Spatial Contiguity Principle

**One-sentence translation:** Labels should be on or immediately adjacent to their data. Legends placed separately break the connection between a data point and its meaning.

**Pass criteria:**
- Chart labels are placed directly on data points or lines, not in a separate legend box
- KPI cards have the label immediately above or below the value — not separated by whitespace
- Tables have column headers directly above data, not in a floating header
- Annotation sentences are immediately adjacent to the chart section they describe

**Violation signals:**
- Color legend in the corner of a chart with 4 series — viewer must look back and forth
- KPI label at the top of the card, value in the middle, unit at the bottom with extra whitespace
- Footnotes at the bottom of the page explaining abbreviations used throughout
- Chart title that doesn't say what the chart shows

**Mandatory exception:** None.

**Common violation example:**
> A multi-series line chart with a legend box in the top-right corner. Every time a viewer wants to know which line is which, they look at the legend, look back at the line, lose their place. Direct line labels eliminate this entirely.

---

### 4. Segmenting Principle

**One-sentence translation:** Complexity should be chunked and progressively revealed. The viewer should see Tier 1 before being asked to process Tier 2 or Tier 3.

**Pass criteria:**
- Tier 1 metrics are visible without scrolling or clicking
- Tier 2 context is accessible but not competing for initial attention
- Tier 3 drill-down is clearly gated behind a visible affordance (tab, expand, click)
- Page sections have clear visual separation that communicates hierarchy

**Violation signals:**
- All three tiers visible simultaneously with equal visual weight
- Drill-down data visible by default when it's only needed on investigation
- No visual separation between summary row and detail rows
- Tab labels that don't indicate what clicking will reveal

**Mandatory exception:** None.

**Common violation example:**
> An executive scorecard that shows KPI summary + trend sparklines + underlying data table + prior year comparison all on one screen. The executive needs the first tier only — the rest is cognitive load they didn't ask for.

---

### 5. Pre-training Principle

**One-sentence translation:** For analytical reports, provide a headline sentence above each complex chart that tells the viewer what conclusion to draw — before they read the chart.

**Pass criteria:**
- Each major chart section in an Analytical Report has a one-sentence headline
- The headline states the finding, not just the topic ("Revenue in APAC declined 18% YoY" not "Revenue by Region")
- Headlines are positioned above the chart, not in a caption below it

**Violation signals:**
- Charts with only a title that describes the chart type or data category ("Monthly Revenue by Segment")
- Charts that require 30+ seconds of study before the key pattern is clear
- Data tables without a summary sentence above them
- Complex multi-series charts with no annotation pointing to the key insight

**Mandatory exception:** Operational Dashboards — operators are scanning for status, not reading narratives. Pre-training headlines are not appropriate there. This principle applies primarily to Analytical Reports and, secondarily, to the commentary fields in Executive Scorecards.

**Common violation example:**
> An analytical report section titled "Customer Acquisition by Channel" above a chart with 6 channels × 12 months of data. The viewer must deduce the finding. A headline of "Paid social acquisition costs rose 40% in Q4 while organic held flat" would pre-frame the chart correctly.

---

### 6. Redundancy Principle (Accessibility Exception)

**One-sentence translation:** In most cases, showing the same information twice (e.g., bar height AND data label) adds noise. But for RAG status in information products, redundancy is **mandatory** — color alone is not sufficient.

**Pass criteria (general):**
- Each piece of information appears in one form, not two
- No data labels on a bar chart when the bar height is already precise enough to read
- No axis labels AND data labels on the same chart (choose one)

**Pass criteria (RAG status — accessibility exception):**
- RAG status shown as BOTH color AND text label: "● On Track" / "◐ Watch" / "● At Risk"
- Never color alone for status — approximately 8% of males have red-green color blindness
- Shape + color (● vs ◐) is a second redundancy layer that helps but doesn't replace text

**Violation signals (general):**
- Pie charts with both percentage labels AND a legend showing the same percentages
- A trend chart with an overlaid data table showing the same values as the chart points

**Mandatory exception:**
> RAG status is the ONE case in information products where redundancy is required, not a violation. Color + text label must both be present. Any design that shows RAG with color only fails this check on accessibility grounds.

---

## Product-Type Relevance Matrix

Which 3-4 principles matter most for each product type:

| Principle | Operational Dashboard | Analytical Report | Executive Scorecard | Reporting Object |
|---|---|---|---|---|
| Coherence | ✓✓ Critical | ✓✓ Critical | ✓✓ Critical | ✓✓ Critical |
| Signaling | ✓✓ Critical | ✓ Important | ✓✓ Critical | ✓ Important |
| Spatial Contiguity | ✓ Important | ✓✓ Critical | ✓ Important | ✓✓ Critical |
| Segmenting | ✓✓ Critical | ✓ Important | ✓✓ Critical | — Not applicable |
| Pre-training | — Not applicable | ✓✓ Critical | ✓ (commentary fields) | — Not applicable |
| Redundancy (RAG) | ✓✓ Critical | ✓ If RAG used | ✓✓ Critical | ✓ If RAG used |

---

## Appendix: Remaining 6 Mayer Principles

These are included for completeness and edge-case reference. They are not part of the standard Phase 3 check for static information products but become relevant in interactive or animated contexts.

**7. Temporal Contiguity** — In animated/video content, narration and corresponding visuals should appear simultaneously. *Relevant if:* building an animated dashboard walkthrough or explainer video, not a static product.

**8. Modality Principle** — In multimedia, narration is more effective than on-screen text for complex explanations. *Relevant if:* building a dashboard with embedded audio commentary or video narration.

**9. Personalization Principle** — Conversational tone and first-person address improve engagement. *Relevant if:* writing commentary fields or annotation sentences — prefer "Revenue is running 12% below your Q1 target" over "Revenue attainment: 88%."

**10. Pacing Principle** — Learners do better when they control the pace of complex information. *Relevant if:* designing a dashboard with auto-advancing slides or timed refresh that can't be paused.

**11. Interactive Highlighting** — Guiding learner attention with visual cues improves learning. *Relevant if:* designing an onboarding walkthrough or tooltip system for a new dashboard — highlight where to look first.

**12. Graphic Organizer Principle** — Conceptual frameworks (hierarchies, flowcharts) improve comprehension of relationships. *Relevant if:* building an analytical report that explains causal relationships — consider a driver tree visualization alongside the metrics.

---

## Sources

- Mayer, R. E. (2020). *Multimedia Learning* (3rd ed.). Cambridge University Press.
- Makransky, G., Terkildsen, T. S., & Mayer, R. E. (2019). Adding immersive virtual reality to a science lab simulation causes more presence but less learning. *Learning and Instruction*, 60, 225-236. (Spatial contiguity)
- Mayer, R. E., Wells, A., Parong, J., & Howarth, J. (2019). Learner-paced versus system-paced segmentation of a multimedia lesson. *Applied Cognitive Psychology*, 33(3), 458-465. (Segmenting principle)
- Few, S. (2006). *Information Dashboard Design*. O'Reilly Media.
- Knaflic, C. N. (2015). *Storytelling with Data*. Wiley.
