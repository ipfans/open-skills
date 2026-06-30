---
name: vision-strategy
description: >-
  Run a discovery interview, then synthesize a company/product Vision and
  Strategy document. Use when asked to define vision, set product strategy, or
  start the Vision → Strategy → OKRs → Roadmap pipeline.
argument-hint: "<company/product context, or a draft vision to refine>"
---

# Vision & Strategy

Guide a team to articulate or refine their company/product Vision and Strategy through an interactive discovery interview, then synthesize the results into a structured document. This is the first stage of the Vision → Strategy → OKRs → Now-Next-Later Roadmap pipeline, so produce output that downstream OKR and roadmap work can build on directly.

Detect the language of the user's input and produce all interview questions and the final document in that language. For Chinese input, write the document in Chinese; for English input, write in English. Keep the section structure identical across languages.

## When to Use

- Defining a company or product vision and strategy from scratch
- Refining a vague, aspirational, or outdated strategy into something focused and testable
- Establishing the strategic foundation before writing OKRs or a roadmap
- Aligning a team on mission, differentiation, and strategic focus areas

## Process

### 1. Discovery Interview

Before writing anything, interview the user relentlessly until reaching shared understanding. Walk down each branch of the decision tree below, resolving dependencies between decisions one at a time. Vision and strategy work fails when it is rushed, so do not shortcut this step.

**Rules:**

- Ask **one question at a time**. Wait for the answer before asking the next. Multiple questions at once are bewildering and produce shallow answers.
- For each question, **provide a recommended answer** (a concrete proposal, not "it depends") so the user can simply confirm or redirect.
- If a question can be answered by **exploring the codebase**, explore instead of asking. A repository reveals the product's actual capabilities, target users, and technical constraints — use that evidence to ground proposals rather than guessing.
- Push back on vagueness. If an answer is a platitude ("we want to delight customers"), ask what specifically that means and what it rules out.
- Do not synthesize the document until all critical branches are resolved or explicitly deferred.

**Decision branches to walk through:**

1. **Mission & Purpose** — Why does this company/product exist? What change does it create in the world? What would be lost if it disappeared?
2. **Target Market & Segments** — Who is this for? Which customer segments matter most, and which are explicitly not the focus?
3. **Core Value Proposition & Differentiation** — What unique value is delivered? Why choose this over alternatives or doing nothing?
4. **Competitive Landscape & Positioning** — Who else solves this? Where does this offering sit relative to them — cheaper, faster, deeper, for a niche?
5. **Strategic Pillars / Focus Areas** — What are the 2-4 areas where the team will concentrate effort? (Cap at four; more than four is not a strategy.)
6. **Success Metrics (Strategy Level)** — How will the team know the strategy is working? What are the high-altitude signals, not feature-level metrics?
7. **Time Horizon** — Is this a 1-year, 3-year, or 5-year strategy? The horizon shapes how aspirational versus concrete the output should be.
8. **Key Constraints** — What limits the strategy: resources, team size, market timing, regulatory or compliance factors, platform dependencies?
9. **Technical Context** (when a codebase is available) — What does the product actually do today, and what does its architecture make easy or hard? Explore to answer this rather than asking.

Stop interviewing when the user says they are satisfied, or every branch above has been resolved or explicitly marked out of scope. Then summarize the shared understanding in a short recap and get explicit confirmation before proceeding to synthesis.

### 2. Synthesize the Vision & Strategy Document

Once the interview is confirmed, write the document using the structure below. Keep it concise and high-signal — strategy documents lose their force when padded.

```markdown
# [Company/Product] Vision & Strategy

**Time Horizon:** [1 / 3 / 5 years]
**Last Updated:** [date]

## Vision Statement

[Aspirational, 1-2 sentences. The future state this company/product is working
toward. Describes a destination, not an activity. Should outlast any single
release or feature.]

## Mission Statement

[Actionable, 1-2 sentences. What the company does, for whom, and the value it
delivers. Concrete enough that a stranger understands the business.]

## Strategic Pillars

[2-4 focus areas. For each:]

### Pillar 1: [Name]

[1-2 sentence rationale — why this pillar matters now and how it advances the
vision.]

### Pillar 2: [Name]

...

## Strategic Context

- **Market Position:** [Where this sits in the competitive landscape]
- **Differentiation:** [What makes this defensibly distinct]
- **Key Constraints:** [Resource, market, regulatory, or technical limits that
  shape the strategy]

## Success Metrics

[3-5 strategy-level signals indicating the strategy is working. High-altitude
outcomes (retention, market share, segment penetration), not feature metrics.]

- [Metric 1 — what it measures and why it indicates strategic success]
- [Metric 2 — ...]
```

### 3. Distinguish Vision from Strategy

Keep the two altitudes separate, since conflating them is the most common failure:

- **Vision** is the aspirational destination — where the team wants to be. It is stable, directional, and emotionally resonant. It does not name features or tactics.
- **Strategy** is the chosen path to get there — the focus areas, positioning, and trade-offs. It is concrete enough to guide decisions about what to do and, just as importantly, what to decline.

A vision answers "where are we going and why does it matter?" A strategy answers "how will we win, and what are we deliberately not doing?"

## Self-Review

Before delivering the document, verify each item:

- [ ] **Vision is aspirational, not tactical** — it describes a destination, not a feature list or a roadmap. If it could appear in a sprint plan, raise its altitude.
- [ ] **Strategy is focused, not scattered** — there are 2-4 pillars, not seven. Each pillar represents a genuine choice with an implied trade-off.
- [ ] **Differentiation is specific** — "better UX" is not differentiation; name the concrete, defensible distinction.
- [ ] **Metrics are strategy-level** — they measure outcomes (retention, market share, segment growth), not feature usage.
- [ ] **Trade-offs are explicit** — the strategy makes clear what the team is choosing NOT to do. A strategy that excludes nothing is not a strategy.
- [ ] **Constraints are honest** — real limits (resources, timing, regulation) are acknowledged rather than wished away.
- [ ] **Downstream-ready** — the pillars and metrics are concrete enough to derive OKRs from in the next pipeline stage.

If any check fails, revise before delivering rather than shipping a weak document.

## Common Anti-Patterns

Watch for and correct these during synthesis:

- **The vision that is actually a roadmap** — lists features and timelines instead of a destination.
- **The strategy with no trade-offs** — claims to pursue every segment, every channel, every differentiator at once.
- **Platitude pillars** — "deliver excellence," "be customer-obsessed." Pillars must name a specific area of concentrated effort.
- **Vanity metrics** — total signups or page views standing in for genuine strategic outcomes.
- **Copy-paste positioning** — differentiation that any competitor could claim verbatim.

## Optional Enhancements

When the user requests it or the input warrants it:

- **Vision/strategy critique** — review an existing vision/strategy and flag where it conflates altitudes, lacks focus, or omits trade-offs.
- **Pillar deep-dive** — expand each strategic pillar with supporting initiatives, ready to seed the OKR stage.
- **Pipeline handoff** — produce a short bridge note framing how the pillars and metrics map to the next stage (OKRs, then Now-Next-Later roadmap).

## Reference Files

For detailed frameworks, worked examples, and templates, consult:

- **`references/vision-frameworks.md`** — Vision and strategy frameworks (e.g. Amazon working-backwards, Vision/Mission/Values, Playing to Win, North Star), worked examples across B2B SaaS and consumer products, and the bilingual (EN/CN) document template.
