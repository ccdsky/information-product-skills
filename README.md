# Information Product Skills

A Claude Code plugin for designing dashboards, reports, and scorecards that people actually use.

Works with **Claude Code** (CLI) and **Claude CoWork** (desktop app).

---

## The Problem

Most dashboards fail because they start from the wrong question: *"What data do I have?"* instead of *"What decision does this need to support?"*

The result is a wall of metrics nobody acts on. This plugin fixes that by guiding you through a structured discovery process before any wireframe is drawn. The design happens in conversation, not in a tool.

---

## What's Included

### `/information-product` Skill

A 5-phase workflow that takes you from vague dashboard request to validated wireframe:

| Phase | What Happens |
|---|---|
| 1. Discovery Interview | Conversational 7-question interview surfaces the decision, viewer, context, and confirmed metrics. Produces a Product Brief. |
| 2. Classification + Hierarchy | Product type (Operational Dashboard / Analytical Report / Executive Scorecard / Reporting Object) determined from the brief. Metrics organized into Tier 1/2/3. |
| 3. CTML Quality Check | Design intent filtered against 6 cognitive load principles from Mayer's research. Only violations reported, with specific fixes. |
| 4. Wireframe | Wireframe Brief produced and passed to the `ascii-mockup` skill. Iterative revision cycle. |
| 5. Final Check | Three-question close: 5-Second Test, Red/Green revisited, "Who does what differently?" |

### `/ascii-mockup` Skill

A general-purpose ASCII wireframing skill for rapid visual planning:

- **UI Wireframes** -- dashboards, landing pages, mobile screens, admin panels
- **System Diagrams** -- architecture, API flows, infrastructure
- **Data Schemas** -- tables, relationships, crow's foot notation
- **Slide Decks** -- slide-by-slide structure with content placement

Produces wireframes in conversation with an iterative revision loop. No code generated -- pure visual planning.

---

## Installation

### Claude CoWork (Desktop App)

1. Open **Claude CoWork** and click the **+** button next to the prompt box
2. Select **Plugins**, then **Add plugin**
3. Choose **Add marketplace from GitHub**
4. Enter: `ccdsky/information-product-skills`
5. Click **Sync**, then install the **information-product** plugin

### Claude Code (CLI)

```bash
claude plugin marketplace add ccdsky/information-product-skills
claude plugin install information-product@information-product-skills
```

### Local Development

```bash
git clone https://github.com/ccdsky/information-product-skills.git
claude --plugin-dir ./information-product-skills
```

---

## Examples

### Example 1: Executive Sales Dashboard

Start with a broad request. The skill will guide you through discovery before designing anything.

> **You:** "I need an executive dashboard for our VP of Sales."
>
> **Claude:** "Before we start designing, I want to understand what this product needs to actually accomplish. Walk me through this: who will use this dashboard, and what's the most important decision they make in their role?"
>
> **You:** "The VP of Sales. She needs to know if we're on track to hit quarterly revenue."
>
> **Claude:** "When she opens this on a Monday morning, what are the 3 questions she's hoping it answers?"

After 10-15 minutes of guided conversation, you'll have a Product Brief with confirmed metrics (each passing the Red/Green test: "if this drops 20%, what would you actually do differently?"), a CTML quality check, and an ASCII wireframe like this:

```
+----------------------------------------------------------------------+
|  Q1 2026 Business Review  .  As of March 5, 2026                     |
+----------------------------------------------------------------------+
|  +------------------+  +------------------+  +------------------+    |
|  | Revenue          |  | Pipeline Coverage|  | Customer Churn   |    |
|  | $4.2M / $5.0M    |  | 2.1x / 3.0x tgt |  | 2.1% / 1.5% tgt |    |
|  | v 16%  * At Risk  |  | v 30%  * At Risk |  | ^ 0.6%  ~ Watch  |    |
|  +------------------+  +------------------+  +------------------+    |
|                                                                      |
|  Context: Two enterprise deals slipped from Feb to Q2; pipeline      |
|  coverage is the leading concern.                                    |
+----------------------------------------------------------------------+
```

### Example 2: Operational Support Dashboard

> **You:** "We need a real-time dashboard for the support team."

The skill discovers that frontline operators need personal queue status and unmissable alerts -- not team-level analytics. The wireframe uses double borders for critical alerts and action-oriented labels ("Assign Agents" not "Agent Status").

### Example 3: Rapid ASCII Wireframing (Standalone)

Use the ascii-mockup skill directly for any visual planning task:

> **You:** `/ascii-mockup` "Wireframe a SaaS pricing page with 3 tiers"

Claude produces a full ASCII wireframe with pricing cards, feature lists, and CTA buttons -- then asks what you'd like to change. You iterate in conversation until the layout is right, then hand it to your designer or developer.

### Example 4: From Wireframe to Implementation

The ASCII mockup workflow is designed for rapid iteration:

1. **Start broad:** "I need a dashboard for our marketing team"
2. **Discover:** The skill interviews you to find the real decisions
3. **Wireframe:** ASCII mockup produced with iterative revision
4. **Refine:** "Move the conversion funnel chart above the table" / "Add a tab for campaign detail"
5. **Hand off:** The final wireframe + Product Brief become your implementation spec

Each revision redraws the full wireframe -- no confusing inline patches. You can iterate 5-10 times in minutes.

---

## Intellectual Framework

**Decision-first design** is the organizing philosophy. The core insight -- articulated by Stephen Few, Cole Nussbaumer Knaflic, and Stacey Barr -- is that an information product's job is not to display data. It is to help a specific person make a better decision.

**Mayer's Cognitive Theory of Multimedia Learning (CTML)** provides the quality filter. Rather than applying all 12 principles as a scoring rubric, this plugin focuses on the 6 most commonly violated in information products: Coherence, Signaling, Spatial Contiguity, Segmenting, Pre-training, and the Redundancy accessibility exception. This approach is grounded in the research of [Professor Richard E. Mayer](https://psych.ucsb.edu/people/faculty/richard-mayer) at UC Santa Barbara.

> Mayer, R. E. (2020). *Multimedia Learning* (3rd ed.). Cambridge University Press.

---

## File Structure

```
information-product-skills/
+-- .claude-plugin/
|   +-- plugin.json                     # Plugin manifest
+-- skills/
|   +-- information-product/
|   |   +-- SKILL.md                    # Orchestrator: 5-phase workflow
|   |   +-- references/
|   |       +-- discovery-interview.md  # 7-question framework + strategy cascade
|   |       +-- mayer-principles.md     # CTML quality checklist (6 principles)
|   |       +-- dashboard-patterns.md   # ASCII patterns for information products
|   |       +-- audience-profiles.md    # Decision-context profiles by role
|   +-- ascii-mockup/
|       +-- SKILL.md                    # Standalone wireframing skill
|       +-- references/
|           +-- ascii-patterns.md       # Symbol library + component patterns
+-- LICENSE
+-- README.md
```

---

## Key Sources

**Decision-first design:** Stephen Few, *Information Dashboard Design* (O'Reilly, 2006); Cole Nussbaumer Knaflic, *Storytelling with Data* (Wiley, 2015); Stacey Barr, "Seven Mistakes With Performance Dashboards"

**Discovery framework:** Playfair Data, "Decision-Ready Dashboard Framework"; Juice Analytics, "A Guide to Creating Dashboards People Love to Use"

**Cognitive load theory:** Mayer, R. E. (2020). *Multimedia Learning* (3rd ed.). Cambridge University Press. See also: [Professor Richard Mayer's research](https://psych.ucsb.edu/people/faculty/richard-mayer)

**Actionable metrics:** Eric Ries, *The Lean Startup*; Ash Maurya, "3 Rules to Actionable Metrics" (LeanStack)

---

## License

MIT License -- see [LICENSE](LICENSE) for details.

Created by Chris Cappelli. Cognitive load principles based on the research of [Professor Richard E. Mayer](https://psych.ucsb.edu/people/faculty/richard-mayer), UC Santa Barbara.
