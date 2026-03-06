# Discovery Interview Framework

The most important document in this skill. The design of an information product happens here, in conversation — not in a wireframe tool.

---

## How to Use This Framework

Conduct the interview conversationally, one question at a time. Never present all questions as a form or checklist. Ask a question, wait for the response, probe where the answer is vague, then move to the next question. The goal is to understand what decision the product needs to enable — not to gather a list of metrics.

A "good" discovery interview takes 10-20 minutes of back-and-forth. If you're done in 3 questions, you didn't go deep enough.

---

## Section 1: The 7 Discovery Questions

### Question 1: The Decision Anchor

> "Walk me through the last time you made a significant decision in your role. What information did you use? What were you missing?"

**Layer:** A — always ask first.

**Why this wording matters:** Avoids hypotheticals ("what would you want to see?") which produce wish lists, not decision needs. Surfaces real pain from lived experience.

**What a good answer looks like:**
- Names a specific decision ("we decided to shift budget from paid social to organic in week 3")
- Identifies the information they actually used (not what they wish they had)
- Articulates the gap clearly ("I didn't know which channel was driving qualified leads vs. just clicks")

**What a monitoring-only answer looks like:**
- "I'd want to see all the numbers in one place"
- "I like to have visibility into the whole funnel"
- No decision named, only data categories described

**When the answer is unclear:** Ask "Can you give me a concrete example from the last 30 days?" The specificity of the timeframe forces a real answer.

---

### Question 2: The Monday Morning Test

> "Imagine it's Monday morning and this is the first thing you open. What are the 3 questions you're hoping it answers?"

**Layer:** A — follow-up to Q1 when the decision is clear but the metric shape is unclear.

**Why this wording matters:** The "3 questions" constraint forces prioritization. Without it, users list 12 things. The Monday morning frame grounds it in real context.

**What a good answer looks like:**
- Three distinct questions that lead to different actions
- Questions with clear yes/no or threshold answers ("is revenue on track to hit target?")
- Questions that the same person can act on

**What a monitoring-only answer looks like:**
- Questions that lead to more questions ("how is the team doing overall?")
- Questions with no threshold ("what are the numbers?")
- Questions that 5 different people would answer differently

**When the answer is unclear:** Ask "If the answer to question 1 was 'bad' — what would you do before lunch?" If they can't answer, the question isn't decision-ready.

---

### Question 3: The Red/Green Test

> "If [metric] dropped 20% below target — what would you actually do differently tomorrow?"

**Layer:** B — apply to every metric they mention.

**Why this wording matters:** "Actually do differently" eliminates "I'd investigate" as a valid answer. The 20% specificity forces them to think about threshold, not just direction.

**What a good answer looks like (actionable metric):**
- "We'd trigger the outbound sequence to the warm list"
- "I'd escalate to the account team for at-risk accounts"
- "We'd reallocate the remaining media budget to the top-performing channel"
- "I'd call an all-hands to reprioritize the sprint"

**What a monitoring-only answer looks like:**
- "I'd want to understand why"
- "I'd dig into the data"
- "We'd look at it in our weekly meeting"
- "I'd send an email asking for an update"

**Critical distinction:** "I'd investigate" means the metric is a monitoring metric — useful for context, but not a Tier 1 decision driver. Investigating is a process, not an action. Name this explicitly: "That sounds like a monitoring metric — helpful for context, but it doesn't directly trigger action. Is there a more downstream metric where a drop would make you act immediately?"

**When the answer is unclear:** Ask "Who specifically would you call? And what would you ask them to do?" If no specific person or action emerges, the metric is vanity.

---

### Question 4: The 5-Whys Drill

> "Why do you need to see that? And if you had it, what would you do with it?"

**Layer:** A/B — applied 2-3 times in sequence to any metric that sounds important but hasn't passed Q3.

**Why this wording matters:** Moves from metric preferences ("I'd want to see pipeline by stage") to actual decisions ("because I need to know whether to accelerate deals or add new ones to the top"). Each "why" peels back one layer of assumption.

**How to apply it:**
1. User names a metric they want.
2. Ask "Why do you need to see that?"
3. User explains.
4. Ask "And what would you do with that information?"
5. User describes an action (or can't).
6. If they describe an action, that's the real metric. If they can't, apply Q3 to surface whether it's actionable.

**What a good chain looks like:**
- "I want to see email open rates" → Why? → "To know if our subject lines are working" → And if they're down? → "I'd A/B test new subject lines and shift the budget to the version that's working by Thursday"
- The real metric is subject line performance driving budget decisions, not open rate as a vanity number.

**What a dead-end looks like:**
- "I want to see all the traffic sources" → Why? → "Just to have visibility" → Stop here. "Visibility" is not a decision. Ask Q1 instead.

---

### Question 5: The Audience Reality Check

> "Who else will look at this? Would they care about the same things?"

**Layer:** A — ask after the primary viewer is established.

**Why this wording matters:** Multi-audience dashboards are one of the most common failure modes. This question surfaces conflicting needs before they're baked into the design.

**What a good answer looks like:**
- "Just me and my direct team — we all care about the same operational metrics"
- "Leadership will also see it, but only the summary row — they don't need the operational detail"
- Segmented audiences with clear boundaries

**What a problem answer looks like:**
- "Well, the CEO will also use it, and the front-line team, and operations..."
- Multiple audiences with different decisions to make, different time horizons, different action thresholds

**When audiences conflict:** Say explicitly: "Those two audiences need different things — the CEO needs RAG status on 5 KPIs, the team needs operational task detail. One product usually can't serve both well. Let's design for the primary user and consider a separate executive view." May indicate multiple products are needed.

---

### Question 6: The Action Completeness Test

> "If it shows things are going well, what do you do? If it shows things are going badly, what do you do?"

**Layer:** B — apply after Q3 if Q3 produced an action for the "bad" scenario only.

**Why this wording matters:** Completes the decision space. A metric that only triggers action when bad is still decision-ready. But if both answers are the same ("I'd check in with the team"), the metric is vanity regardless of direction.

**What a good answer looks like:**
- Good: "I shift budget to scale the winner" / Bad: "I pause it and reallocate"
- Good: "I send congratulations to the top reps" / Bad: "I schedule pipeline reviews for the bottom quartile"
- Good: nothing / Bad: "I trigger the escalation workflow" — this is valid; not every metric needs a positive response

**What a vanity answer looks like:**
- Good: "I tell people we're doing great" / Bad: "I tell people we need to do better"
- Both answers describe communication, not action. Communication about data is not the same as action triggered by data.

---

### Question 7: The Existing Reality Check

> "What are you using today to make this decision, and what's broken about it?"

**Layer:** A — ask near the end of the interview before summarizing.

**Why this wording matters:** Reveals the actual pain point. Sometimes the answer shows the real problem isn't a better dashboard — it's a missing data pipeline, a broken process, or a communication gap. Better to know this before designing anything.

**What a good answer looks like:**
- "We have a Salesforce report but it's 2 days behind and nobody trusts it"
- "We use a spreadsheet that the analyst updates manually every Monday — it takes 4 hours and the numbers are always slightly different"
- "We just don't have this data — we'd need to build the tracking first"

**What the answer reveals:**
- Data freshness problem → design must include "last updated" prominently; may need pipeline fix first
- Trust problem → design must address where the numbers come from (source callout)
- Manual process problem → dashboard value is automation, not visualization
- Missing data → pause design work; solve the data problem first

**When the answer reveals a data gap:** Say explicitly: "It sounds like the design isn't the problem yet — the data either doesn't exist or isn't reliable. Let's define what data needs to be collected/fixed before designing the display. Otherwise we're designing a beautiful frame for a window that doesn't have glass."

---

## Section 2: The Strategy Cascade

Validate this chain before committing to any metric. If any link breaks, that gap is more important than any design decision.

```
Strategic Objective
  └── Why does this matter to the organization?
      └── Outcome Metric (Lagging)
            └── How will you know success was achieved?
                └── Predictive Behavior
                      └── What do people do that leads to that outcome?
                          └── Leading Indicator
                                └── How do you measure that behavior? (actionable now)
                                    └── Responsible Role
                                          └── Who owns this? What specific lever do they control?
                                              └── Decision Threshold
                                                    └── At what value does the viewer need to act?
                                                        └── Visualization
                                                              └── What format makes status immediately clear?
```

**How to use the cascade:**

Walk through it top-to-bottom for each Tier 1 metric candidate. If the user can answer all seven levels without gaps, the metric is ready to design.

**Common break points and what to do:**

| Break point | What you'll hear | What to say |
|---|---|---|
| No outcome metric | "We want to improve customer satisfaction" | "How will you measure whether satisfaction improved? What's the number?" |
| No predictive behavior | "We measure NPS" | "What do your people *do* that leads to higher NPS? That behavior is what you can actually manage." |
| No responsible role | "Everyone contributes to this" | "When this metric drops, who specifically do you call? What do you ask them to do?" |
| No decision threshold | "We want it to be high" | "At what value does it go from 'watch it' to 'act now'? That threshold is what makes a metric decision-ready." |
| No visualization clarity | "Just a number is fine" | "If it's amber, how does the viewer know it's amber without reading a footnote?" |

**When a link is broken:** Name it explicitly before proceeding: "We don't have a clear answer for [X]. That gap is more important than any design decision. Want to work through that before we start designing?"

---

## Section 3: Actionable vs. Vanity Metric Tests

Quick filter to apply to each candidate metric before it goes into the product brief. Run all four:

**Test 1: Ratio vs. Aggregate**
- Is this a ratio or rate? (conversion rate, revenue per customer, close rate, churn rate) → potentially actionable
- Is this an aggregate total? (total users, total emails sent, total pageviews) → usually vanity unless the absolute number directly triggers action

**Test 2: Specific Action**
- Can the viewer take a specific action if this changes? Name the action out loud.
- If the action is "investigate," "review," "discuss," or "monitor" — it's not actionable enough for Tier 1.

**Test 3: Lever Control**
- Does the viewer control a lever that moves this metric?
- If the metric moves but the viewer can't do anything about it, it's informational, not decision-ready. Move it to Tier 2 or 3.

**Test 4: Leading vs. Lagging**
- Is this measuring a behavior (leading indicator, actionable now)?
- Is this measuring an outcome (lagging indicator, explains the past)?
- Leading indicators belong in Tier 1 for operational dashboards; lagging indicators belong in Tier 1 for executive scorecards as outcome confirmation.

**Outcome of the filter:**
- Passes all 4 → Tier 1 candidate
- Passes 2-3 → Tier 2 context metric
- Passes 0-1 → remove or reconsider
- Fails Test 3 (no lever) → may be valid for executive view (context), not for operator view (action)

---

## Section 4: The Product Brief Template

Produced at the end of Phase 1. Always confirm with the user before proceeding to Phase 2.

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
  • [Metric 3] → triggers: [specific action]

Metrics to remove/reconsider:
  • [Metric X] → only triggers investigation, not action
  • [Metric Y] → no clear owner identified
  • [Metric Z] → data doesn't exist yet — solve data problem first

Open questions:
  • [Any unresolved gaps from the strategy cascade]
  • [Any audience conflicts identified]
  • [Any data reliability/freshness concerns]
─────────────────────────────────────────────────────
```

---

## Sources

- Playfair Data, "Decision-Ready Dashboard Framework" — questions-first methodology
- Databox, "Gathering Dashboard Requirements" — 8-step discovery process
- Juice Analytics, "A Guide to Creating Dashboards People Love to Use"
- Geckoboard, "Dashboard Design Guide" — "who does what differently?"
- Stephen Few, "Why Most Dashboards Fail" (Perceptual Edge)
- Stacey Barr, "Seven Mistakes With Performance Dashboards" (staceybarr.com)
- Ash Maurya, "3 Rules to Actionable Metrics" (LeanStack)
