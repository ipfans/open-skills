---
name: vision-strategy
description: >-
  Run a discovery interview, then synthesize a company/product Vision and
  Strategy document. Use when asked to define vision, set product strategy, or
  start the Vision → Strategy → OKRs → Roadmap pipeline.
argument-hint: "<company/product context, or a draft vision to refine>"
---

# Vision & Strategy

Interview the team to articulate or refine their Vision and Strategy, then synthesize a structured document. This is the first stage of the Vision → Strategy → OKRs → Now-Next-Later Roadmap pipeline; the pillars and metrics produced here are the inputs the OKR stage consumes, so they must be concrete enough to derive Objectives from.

Match the output language to the user's input language.

Two altitudes run through every step of this skill; conflating them is the dominant failure mode:

- **Vision** — the aspirational destination. Stable, directional, names no feature or tactic. Answers "where are we going and why does it matter?"
- **Strategy** — the chosen path: focus areas, positioning, trade-offs. Concrete enough to decide what to do and what to decline. Answers "how will we win, and what are we deliberately not doing?"

## When to Use

- Defining a company or product vision and strategy from scratch
- Refining a vague, aspirational, or outdated strategy into something focused and testable
- Establishing the strategic foundation before writing OKRs or a roadmap

## Process

### 1. Discovery Interview

Interview the user until the strategy is fully specified. Walk the decision branches below, resolving dependencies one at a time.

**Rules:**

- Ask **one question at a time**; wait for the answer before the next.
- For each question, **propose a concrete recommended answer** the user can confirm or redirect — never "it depends."
- If a question is answerable by **exploring the codebase**, explore instead of asking. The repository is ground-truth evidence for the product's real capabilities, users, and technical constraints.
- **Reject platitudes.** When an answer could be claimed verbatim by any competitor ("we delight customers"), press for what it specifically means and what it rules out.

**Decision branches:**

1. **Mission & Purpose** — Why does this exist? What change does it create? What is lost if it disappears?
2. **Target Market & Segments** — Who is this for, and which segments are explicitly *not* the focus?
3. **Value Proposition & Differentiation** — What unique, defensible value is delivered? Why choose this over alternatives or doing nothing?
4. **Competitive Positioning** — Who else solves this, and where does this sit relative to them (cheaper, faster, deeper, niche)?
5. **Strategic Pillars** — The 2–4 areas where effort concentrates. Cap at four; more than four is a wish list, not a strategy.
6. **Success Metrics** — High-altitude signals the strategy is working (retention, market share, segment penetration), not feature-level metrics.
7. **Time Horizon** — 1, 3, or 5 years. The horizon sets how aspirational versus concrete the output is.
8. **Key Constraints** — Resource, team-size, market-timing, regulatory, or platform limits.
9. **Technical Context** *(codebase available)* — What the product does today and what its architecture makes easy or hard. Explore to answer.

**Done when:** every branch is resolved or explicitly deferred, you have recapped the shared understanding, and the user has confirmed it. Do not synthesize before this.

### 2. Synthesize the Document

Write the document in this structure. Keep it high-signal — padding drains a strategy's force.

```markdown
# [Company/Product] Vision & Strategy

**Time Horizon:** [1 / 3 / 5 years]
**Last Updated:** [date]

## Vision Statement

[Aspirational, 1-2 sentences. The future state being worked toward. A
destination, not an activity; outlasts any single release.]

## Mission Statement

[Actionable, 1-2 sentences. What the company does, for whom, and the value
delivered. Concrete enough that a stranger understands the business.]

## Strategic Pillars

[2-4 focus areas. For each, a name and 1-2 sentence rationale tying it to the
vision.]

### Pillar 1: [Name]
[Rationale — why this matters now and how it advances the vision.]

### Pillar 2: [Name]
...

## Strategic Context

- **Market Position:** [Where this sits in the competitive landscape]
- **Differentiation:** [What makes this defensibly distinct]
- **Key Constraints:** [Resource, market, regulatory, or technical limits]

## Success Metrics

[3-5 strategy-level outcome signals — retention, market share, segment
penetration — not feature usage.]

- [Metric 1 — what it measures and why it signals strategic success]
- [Metric 2 — ...]
```

For framework selection (Playing to Win, Strategic Pillars, JTBD), worked examples calibrated for altitude, and the one-page strategy-brief and pillar templates, consult `references/vision-frameworks.md`. Default to the Strategic Pillars model — it seeds the OKR stage most directly.

### 3. Self-Review

Verify each item against the drafted document; revise any that fail before delivering.

- [ ] **Vision is a destination** — if it could appear in a sprint plan or names a feature, raise its altitude.
- [ ] **Strategy is focused** — 2–4 pillars, each a genuine choice with an implied trade-off, none a platitude ("excellence," "customer obsession").
- [ ] **Trade-offs are explicit** — the document states what the team is choosing *not* to do. A strategy that excludes nothing is not a strategy.
- [ ] **Differentiation is specific** — a concrete, defensible distinction no competitor could copy-paste, not "better UX."
- [ ] **Metrics are strategy-level outcomes** — retention, market share, segment growth; not signups, page views, or feature usage.
- [ ] **Constraints are honest** — real limits are acknowledged, not wished away.
- [ ] **Downstream-ready** — every pillar traces back to the vision, and pillars plus metrics are concrete enough to derive OKRs from.

## Reference Files

- **`references/vision-frameworks.md`** — Vision and strategy frameworks (Playing to Win, Strategic Pillars, JTBD), worked examples across B2B SaaS / marketplace / enterprise, alignment checks, and bilingual (EN/CN) templates.
