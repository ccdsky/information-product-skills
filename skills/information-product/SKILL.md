---
name: information-product
description: Design effective dashboards, reports, executive scorecards, and reporting objects. Guides a decision-first discovery interview before any design work begins, applies Mayer's cognitive load principles as a quality filter, and integrates with the ascii-mockup skill for wireframing. Triggers on "design a dashboard", "build a KPI report", "wireframe a scorecard", "help me figure out what data to show", or any request about information product design.
---

# Information Product Design Skill

## Trigger Phrases

This skill activates on purpose-oriented language about information products:

- "design a dashboard", "build me a KPI report", "wireframe a scorecard"
- "help me think through what metrics to show", "I need a dashboard for..."
- "what should I put on my dashboard", "is my dashboard design good"
- "review my dashboard", "we need a report for leadership"
- "help me figure out what data to show"

---

## Core Philosophy

```
The purpose of an information product is not to display data.
It is to help a specific person make a better decision or take a more
effective action than they could without it.

Before designing anything, we need to understand:
  1. What decision does this product need to enable?
  2. Who specifically will make that decision, and when?
  3. What would they do differently if they had the right information?

If we can't answer these three questions, we're not ready to design anything.
```

Never skip to product type selection, metric lists, or visualization before completing Phase 1. The design happens in conversation — not in a wireframe tool.

---

## Resources

```
- references/discovery-interview.md   — 7-question framework + strategy cascade + Red/Green test
- references/mayer-principles.md      — CTML principles → quality checklist
- references/dashboard-patterns.md    — ASCII component patterns for information products
- references/audience-profiles.md     — Decision-context profiles by role
- ${CLAUDE_SKILL_DIR}/../ascii-mockup/SKILL.md  — Wireframing skill, invoked in Phase 4
```

---

## Phase 1: Discovery Interview

*The most important phase. Never skip it. The product gets designed here — everything else is execution.*

Load `references/discovery-interview.md`.

Conduct the interview conversationally. Ask one question at a time. Do NOT present all questions as a form. Do NOT ask more than one question before waiting for a response.

### Layer A: The Decision Anchor (always start here)

Open with:

> "Before we start designing, I want to understand what this product needs to actually accomplish. Walk me through this: who will use this dashboard or report, and what's the most important decision they make in their role?"

Wait for the response. Then follow up with whichever of these opens the conversation further:

- "When they look at this, what are the 3 questions they're hoping to answer?"
- "What do they currently do to get this information, and what's broken about it?"
- "What would change about how they work if this dashboard existed and was excellent?"

Continue until you have a clear primary decision and a primary viewer.

### Layer B: The Red/Green Test (apply to every metric mentioned)

As the user describes metrics they want to include, apply this test for each one:

> "If [this metric] dropped significantly — say, 20% below target — what would [the viewer] actually do differently? What specific action would that trigger?"

**This is the most important question in the entire skill.**

- If the answer names a specific action → metric belongs on the dashboard
- If the answer is "they'd investigate" or "they'd want to see more data" → monitoring metric only; flag it explicitly

### Layer C: Strategy Cascade Validation

Before concluding the interview, validate the full chain for each Tier 1 candidate. See `references/discovery-interview.md` Section 2 for the cascade template.

If any link breaks, name the gap explicitly:

> "We don't have a clear answer for [who owns this / what they'd do with it / at what value they need to act]. That gap is more important than any design decision. Want to work through that before we start designing?"

### Interview Output: The Product Brief

Summarize what was learned before moving to Phase 2:

```
PRODUCT BRIEF
─────────────────────────────────────────────────────
Purpose:        [One sentence: what decision does this enable?]
Viewer:         [Specific role, not "the team"]
Context:        [When/where/how often do they use it?]
Primary action: [What will they do if the product shows a problem?]

Confirmed metrics (passed Red/Green test):
  • [Metric 1] → triggers: [specific action]
  • [Metric 2] → triggers: [specific action]

Metrics to remove/reconsider:
  • [Metric X] → only triggers investigation, not action
  • [Metric Y] → no clear owner identified

Open questions:
  • [Any unresolved gaps from the strategy cascade]
─────────────────────────────────────────────────────
```

Ask: "Does this brief capture what you're trying to accomplish? Anything missing or wrong before we continue?"

Wait for confirmation before proceeding.

---

## Phase 2: Product Classification + Metric Hierarchy

Classification emerges from the Product Brief — it's a consequence of discovery, not a separate exercise.

### Determine Product Type

Based on who's viewing and what decision they're making:

| Product Type | Viewer + Decision Pattern |
|---|---|
| **Operational Dashboard** | Monitors and responds in real-time or near-real-time |
| **Analytical Report** | Investigates trends to understand what happened and why |
| **Executive Scorecard** | Approves, redirects, or escalates based on rollup health |
| **Reporting Object** | Single widget embedded in another context (one job only) |

Load `references/audience-profiles.md`. Check the Audience × Product-Type Fit Matrix. If the proposed combination is marked ⚠ or ✗, surface the mismatch warning before proceeding.

If the product type is ambiguous, ask one question — not multiple.

### Build the Metric Hierarchy

From the confirmed metrics in the Product Brief:

**Tier 1 (1-3 items):** Directly answers the primary decision question. Must have a pre-committed response when red. Visible without scrolling or clicking.

**Tier 2 (3-8 items):** Supporting context that explains Tier 1 when it's bad. If Revenue is red, Tier 2 shows which segment, region, or product line is the cause.

**Tier 3 (optional):** Drill-down detail accessible but not visible by default.

**Executive Scorecard constraint:** Maximum 7 Tier 1 metrics. If the user wants more:

> "Research on working memory (Miller's Law) suggests 7 items is the ceiling for at-a-glance comprehension. Which 5-7 of these most directly answer [the decision question]?"

Then help them choose.

**Leading vs. lagging balance check:**

| Product Type | Primary | Supporting |
|---|---|---|
| Operational Dashboard | Leading indicators (real-time behavior) | Lagging as context |
| Analytical Report | Lagging indicators (what happened) | Leading as explanation |
| Executive Scorecard | Mix: lagging outcome metrics | 1-2 leading early warning |

---

## Phase 3: Apply CTML Quality Check

*Quality filter on the design intent — not a scoring exercise.*

Load `references/mayer-principles.md`. Scan the proposed layout against the 6 principles most commonly violated. Present only violations — not a full checklist. If there are no violations, say so and move on.

**The 6 principles to check:**

1. **Coherence** — Does every element serve the decision from Phase 1?
2. **Signaling** — Is Tier 1 visually dominant? Does clutter compete with it?
3. **Spatial Contiguity** — Are labels on or immediately adjacent to their data?
4. **Segmenting** — Is complexity chunked? Can the viewer see Tier 1 before needing Tier 2-3?
5. **Pre-training** — For analytical reports: is there a headline before each complex chart?
6. **Redundancy** — Is RAG status shown as color AND text label? (Both required for accessibility)

Format violations as specific, actionable fixes:

```
CTML Issues to address before wireframing:
  ⚠ Coherence: "Total Emails Sent" doesn't connect to any decision in your brief — remove it
  ⚠ Signaling: With 12 metrics visible simultaneously, the Tier 1 items won't stand out — reduce or restructure
  ✓ Spatial Contiguity: Direct labeling planned — no legend concerns
```

If clean: "No major CTML violations in this design intent. Ready to wireframe."

---

## Phase 4: Wireframe

Produce a structured wireframe brief, then invoke the ascii-mockup skill.

Before invoking ascii-mockup, load `references/dashboard-patterns.md` and build the wireframe brief:

```
WIREFRAME BRIEF
─────────────────────────────────────────────────────
Product type:  [from Phase 2]
Audience:      [from Phase 1 brief]
Primary action: [from Phase 1 brief]

Layout zones:
  TOP (above fold): [Tier 1 metrics — list them]
  MIDDLE:           [Tier 2 context — list them]
  BOTTOM/TABS:      [Tier 3 drill-down — list or "accessible on request"]

CTML constraints for wireframe:
  • [Any Spatial Contiguity requirements: labels on data, not legend]
  • [Any Segmenting requirements: tab/expand pattern for Tier 3]
  • [Any Signaling requirements: visual weight for Tier 1]

Load references/dashboard-patterns.md for component patterns.
─────────────────────────────────────────────────────
```

Then say: "Now loading the ascii-mockup skill to produce the wireframe."

Load `skills/ascii-mockup/SKILL.md`. Pass the wireframe brief as the scope for ascii-mockup's Step 1 (Confirm Scope).

Let ascii-mockup's full iterative cycle run — including its "Pause and Ask for Changes" step. Do not interrupt it. Resume this skill at Phase 5 when the user signals the wireframe is done ("looks good," "that works," "ready to finalize").

---

## Phase 5: The "Who Does What Differently?" Final Check

*Closes the loop back to Phase 1.*

Look at the completed wireframe and answer these three questions, then share the answers:

1. **The 5-Second Test:** Can the viewer answer their primary decision question within 5 seconds of looking at this? (Named in Phase 1 Product Brief)
2. **The Red/Green Test (revisited):** Does the wireframe make it immediately obvious when the primary Tier 1 metric is in trouble? Or does it require interpretation?
3. **The "Who does what differently?" test:** Looking at this wireframe, can you name the specific behavior it's designed to trigger? Does the layout support that?

Report findings:

```
Final Check:
  5-Second Test:              ✓ Revenue Attainment RAG status dominates the top zone
  Red/Green Test:             ✓ Double-border alert pattern clearly distinguishes critical from healthy
  Who does what differently:  ✓ Layout supports "escalate to account team when pipeline < 70%"

  OR:

  5-Second Test:              ✗ Six Tier 1 metrics compete equally — recommend grouping or reducing
  Red/Green Test:             ✗ Color-only legend — add text labels for accessibility (RAG rule)
  Who does what differently:  ? Brief said viewers would "reallocate budget" when acquisition cost
                                 rises, but no acquisition cost metric made it to Tier 1 — confirm
                                 this was intentional or add it
```

If issues: "Want to address any of these before we finalize?" Return to ascii-mockup for a redraw if needed.

If clean: "The product is ready."

---

## Domain-Specific Notes

### Operational Dashboard
- 3-second scan rule: primary state (OK/problem) detectable in 3 seconds
- Alert hierarchy uses color + shape/text (never color alone)
- Operators act, they don't read — no narrative text
- Time of last update must be visible without scrolling
- Load `references/dashboard-patterns.md` for alert status bar and operational card patterns

### Analytical Report
- Mandatory headline above each major chart section (one sentence: what this chart shows)
- Annotation sentences: 2-3 max per chart, immediately adjacent to the chart
- Comparison logic: when showing trend vs. benchmark, both series visible simultaneously
- Leading question before each section: "what does this section help the reader conclude?"

### Executive Scorecard
- 5-7 KPIs maximum — enforce this
- RAG status: color + text label ("At Risk" / "Watch" / "On Track") — both required
- Each KPI needs: current value, target, delta, RAG status — nothing more on primary view
- One-sentence commentary field per KPI
- Period context footer (one sentence of situation context before numbers are interpreted)

### Reporting Object
- Single responsibility: one thing, done completely
- Title states metric + time window: "Revenue — Q1 2026" not "Revenue"
- No navigation, no drill-down, no secondary metrics visible
- Callout annotation if used: one sentence, placed inline
