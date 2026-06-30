# Vision & Strategy Frameworks

Detailed frameworks, worked examples, and templates for the Vision & Strategy skill. Consult this when the discovery interview surfaces a need for structure, when a user asks "how should a vision statement read?", or when synthesizing the final document and you want concrete patterns to anchor against.

---

## 1. Vision Statement Frameworks

A vision statement names the destination — the future state the company or product is working toward. It is read more often than it is written, so it must be memorable and durable.

### Characteristics of a strong vision statement

- **Aspirational** — reaches beyond what is currently achievable; creates pull.
- **Future-oriented** — describes a state of the world, not an activity or a product feature.
- **Inspiring** — a person reading it understands why the work matters.
- **Concise** — one to two sentences. If it needs a paragraph, it is a strategy, not a vision.
- **Durable** — survives multiple product cycles. It should not mention a feature that could ship and "complete" the vision.
- **Directional** — gives a clear sense of which way is "forward" so teams can self-orient.

### Templates

Use a template as scaffolding, then rewrite until it sounds like the company rather than a Mad Lib.

- `[Company] will [impact] for [audience] by [means].`
- `A world where [desired future state].`
- `To [verb] [domain] so that [audience] can [outcome].`
- `[Audience] everywhere can [empowered outcome].`

The `by [means]` clause is optional and risky — including a mechanism can date a vision (the mechanism changes faster than the destination). Drop it if the vision reads cleanly without it.

### Real-world examples

These are paraphrased to illustrate the *shape*, not to quote verbatim:

1. **Search / knowledge company** — "Organize the world's information and make it universally accessible and useful." Destination (universal access), audience (everyone), no feature named.
2. **Payments infrastructure (SaaS/API)** — "Increase the GDP of the internet." One line, enormous scope, measurable in spirit, names no product.
3. **Streaming media** — "To entertain the world." Four words; aspirational and audience-spanning.
4. **Ride-sharing / mobility marketplace** — "Transportation as reliable as running water, everywhere for everyone." Vivid analogy, names the quality bar (reliability) without naming the app.
5. **Professional network (SaaS)** — "Create economic opportunity for every member of the global workforce." Outcome-focused (opportunity), audience defined (global workforce).
6. **Design tooling (SaaS)** — "Make design accessible to all." Lowers a barrier; durable across every feature they could ship.
7. **E-commerce marketplace** — "To be Earth's most customer-centric company, where customers can find and discover anything they might want to buy online." Names a stance (customer-centric) and a breadth (anything).

### Anti-patterns

- **Too vague** — "Be the best in our industry." Best at what? Unfalsifiable, uninspiring, claimable by any competitor.
- **Too tactical** — "Build a mobile app with offline sync by Q3." That is a roadmap item, not a destination.
- **Too long** — a vision that spans a paragraph and lists three differentiators and a metric. Split it: the aspiration is the vision; the rest is strategy.
- **Inward-facing** — "Maximize shareholder value." True of every for-profit entity; gives a team no direction.
- **Jargon-stuffed** — "Leverage synergistic AI-native paradigms to disrupt verticals." Says nothing a reader can picture.

---

## 2. Strategy Frameworks

Where vision is the destination, strategy is the chosen path — including the roads deliberately *not* taken. Pick one primary framework per engagement; mixing them produces mush.

### 2.1 Playing to Win (Lafley & Martin)

Strategy is an integrated cascade of five choices. For Vision & Strategy work, the two load-bearing choices are:

- **Where to Play** — Which markets, segments, geographies, channels, and product categories? Equally, where will the team *not* play? This is the scoping choice.
- **How to Win** — Within the chosen arena, what is the right to win? Cost leadership? Differentiation via a specific capability? A network effect? A distribution advantage?

The full cascade also includes: *What is our winning aspiration?* (vision-adjacent), *What capabilities must be in place?*, and *What management systems are required?* — surface these when the user wants depth beyond a one-pager.

**Coherence test for this framework:** Where-to-Play and How-to-Win must reinforce each other. Winning via white-glove service while playing in a price-sensitive mass market is incoherent.

### 2.2 Strategic Pillars model

Define 2–4 focus areas ("pillars") that concentrate effort. Each pillar gets a name and a one-to-two-sentence rationale tying it to the vision. This is the most practical model for downstream OKR derivation, because each pillar naturally seeds one or more Objectives.

- **Cap at four.** More than four is not a strategy — it is a wish list, and it signals the team has not chosen.
- Each pillar must imply a **trade-off**: pursuing it means under-investing somewhere else.
- Pillars should be **durable for the horizon** (a 3-year strategy's pillars should not need rewriting every quarter) but **more concrete than the vision**.

Good pillar names point at an area of concentrated effort: "Self-serve onboarding," "Enterprise-grade trust," "Supply liquidity in top metros." Bad pillar names are platitudes: "Excellence," "Customer obsession," "Innovation."

### 2.3 Jobs-to-be-Done (JTBD) lens

Frame strategy around the *job* customers hire the product to do, rather than around the product category. The unit of analysis is the progress a customer is trying to make in a circumstance.

- Job statement shape: `When [situation], I want to [motivation], so I can [expected outcome].`
- Strategic use: choose which jobs to serve exceptionally well (and which to ignore). Differentiation comes from nailing the functional, emotional, and social dimensions of the chosen job better than the alternatives — including non-consumption and workarounds.
- Strongest when the market is crowded with feature-comparable products and the winning angle is a deeper understanding of customer context.

### 2.4 When to use each

| Framework | Best when | Primary output | Watch out for |
|---|---|---|---|
| **Playing to Win** | Competitive, multi-segment markets; need explicit scope + win logic | Where-to-Play / How-to-Win choices | Can feel abstract; force concrete examples |
| **Strategic Pillars** | Team needs focus areas that map to execution / OKRs | 2–4 named pillars + rationale | Pillars drifting into platitudes |
| **Jobs-to-be-Done** | Feature-parity market; differentiation via customer insight | Prioritized jobs to serve | Over-researching jobs instead of choosing |

Default to **Strategic Pillars** for this skill, since the pipeline feeds OKRs next. Layer **Playing to Win** when the user needs sharper scope/win logic, and use the **JTBD** lens to pressure-test whether the pillars actually serve a real customer job.

---

## 3. Vision → Strategy Alignment

A vision and a strategy can each be individually fine yet fail to connect. Check the join.

### Does the strategy support the vision?

For each strategic pillar, ask: *if we fully succeed at this pillar, does it move us measurably closer to the vision?* If a pillar advances something orthogonal to the vision, either the pillar is misplaced or the vision is mis-stated. Trace every pillar back to the destination.

### Common misalignment patterns

- **Orphan pillar** — a focus area that advances revenue or convenience but has no line to the stated vision. Often a pet project in disguise.
- **Vision inflation** — the vision is galactic ("transform how humanity works") but the strategy is a modest feature set. Either right-size the vision to what the strategy can credibly reach within the horizon, or raise the strategy's ambition.
- **Tactic masquerading as strategy** — the "strategy" is a list of features with dates. It tells you *what* will be built but not *where to play* or *how to win*.
- **Trade-off avoidance** — the strategy claims every segment, channel, and differentiator. A strategy that excludes nothing makes no choice and therefore provides no guidance.

### Strategy coherence test (are the pillars mutually reinforcing?)

Strong strategies have pillars that compound rather than merely coexist. Run this test:

1. **Reinforcement** — does progress on pillar A make pillar B easier? (e.g., "Self-serve onboarding" generates usage data that strengthens "Personalized activation.") Mutually reinforcing pillars are a sign of a coherent strategy.
2. **Non-contradiction** — do any two pillars pull in opposite directions? ("Premium white-glove service" vs. "Lowest-cost provider" rarely coexist.)
3. **Sufficiency** — taken together, do the pillars plausibly deliver the vision within the horizon, or is there an obvious gap no pillar covers?
4. **Resourcing reality** — can a team of the stated size genuinely pursue all the pillars at once? Four pillars on a five-person team is four things done poorly.

If pillars only coexist (no reinforcement) the strategy is a portfolio, not a strategy. Push for at least one reinforcing relationship.

---

## 4. Templates

### 4.1 Vision statement template

```
[Company/Product] envisions a world where [desired future state for the audience].

We will get there by [optional: the broad means / the change we drive],
making [outcome] possible for [audience].
```

Fill-in checklist:
- [ ] Names a *state of the world*, not a feature.
- [ ] Survives the next three product releases unchanged.
- [ ] A new hire could repeat it from memory after one reading.

### 4.2 Strategy brief (one-page format)

```markdown
# [Company/Product] Strategy Brief

**Horizon:** [1 / 3 / 5 years]   **Owner:** [name]   **Last updated:** [date]

## Vision (destination)
[1–2 sentences]

## Mission (what we do today)
[1–2 sentences]

## Where to Play
- Segments / markets we focus on: [...]
- Explicitly NOT pursuing: [...]

## How to Win
- Our right to win: [the defensible differentiation]

## Strategic Pillars
1. **[Pillar]** — [rationale + implied trade-off]
2. **[Pillar]** — [...]
3. **[Pillar]** — [...]

## Success Metrics (strategy-level)
- [Outcome metric] — [why it signals the strategy is working]

## Key Constraints
- [Resource / market / regulatory / technical limits]
```

### 4.3 Strategic pillar definition template

```markdown
### Pillar: [Name]

**Rationale:** [Why this area, why now, and how it advances the vision.]
**Trade-off:** [What the team under-invests in by choosing this.]
**Reinforces:** [Which other pillar(s) this strengthens, and how.]
**Leading signal:** [The earliest indicator this pillar is working — seeds an OKR.]
```

---

## 5. Complete Worked Examples

Three end-to-end examples for different company types. Each includes Vision, Mission, three Strategic Pillars, and Success Metrics. Treat these as calibration references for altitude and specificity — not templates to copy verbatim.

### 5.1 Early-stage SaaS — "Threadline" (async standup tool for remote engineering teams)

**Vision:** A world where distributed teams stay perfectly in sync without a single status meeting.

**Mission:** Threadline replaces synchronous standups with lightweight async updates that surface blockers automatically, so remote engineering teams reclaim their calendars and ship faster.

**Strategic Pillars:**

1. **Frictionless capture** — Updates must take under 30 seconds and meet engineers where they already work (Slack, GitHub, the terminal). *Trade-off:* we delay building a standalone web dashboard. *Reinforces:* drives the data volume that powers Pillar 3.
2. **Blocker intelligence** — Automatically detect stalled work and surface it to the right person, turning passive updates into action. *Trade-off:* deprioritize generic analytics charts. *Reinforces:* the value proven here makes capture worth doing.
3. **Bottoms-up adoption** — Land with a single team for free, expand across the org through visible value, not a sales motion. *Trade-off:* no enterprise procurement features yet. *Reinforces:* low-friction capture is what makes self-serve spread possible.

**Success Metrics:**
- Weekly active teams retained at 8 weeks (north-star retention signal).
- Median time-to-first-update under 30 seconds (proves Pillar 1).
- Percentage of detected blockers resolved within one business day (proves Pillar 2).
- Team-to-team expansion rate within an organization (proves Pillar 3).

### 5.2 Growth-stage marketplace — "Plotwork" (marketplace connecting indie game studios with freelance artists)

**Vision:** Every game studio, regardless of size, can access world-class art talent on demand.

**Mission:** Plotwork matches indie game studios with vetted freelance artists and handles scoping, escrow, and delivery, so small teams can produce console-quality visuals without a full-time art department.

**Strategic Pillars:**

1. **Supply quality & liquidity** — Curate a vetted artist pool deep enough that any common request is fillable within 48 hours. *Trade-off:* we reject volume growth that dilutes the quality bar. *Reinforces:* reliable supply is what makes demand-side trust (Pillar 2) credible.
2. **Trust & delivery guarantees** — Escrow, milestone reviews, and a delivery guarantee remove the risk that kills first transactions. *Trade-off:* margin spent on guarantees instead of marketing. *Reinforces:* successful first jobs deepen retention, which keeps supply busy.
3. **Repeat-buyer retention** — Turn one-off projects into ongoing relationships via saved teams, retainers, and rehire flows. *Trade-off:* less focus on top-of-funnel acquisition spend. *Reinforces:* retained demand gives artists steady income, improving supply liquidity (Pillar 1).

**Success Metrics:**
- Gross marketplace volume (GMV) growth quarter over quarter.
- Request fill rate within 48 hours (proves Pillar 1 liquidity).
- First-transaction completion rate (proves Pillar 2 trust).
- Repeat purchase rate / buyer cohort retention at 6 months (proves Pillar 3).

### 5.3 Enterprise product team — "Sentry Grid" (compliance-automation module inside a larger fintech platform)

**Vision:** Financial institutions treat regulatory compliance as a continuous, automated background process — never a quarterly fire drill.

**Mission:** Sentry Grid continuously monitors transactions and policies against evolving regulations, flags drift before audits, and generates audit-ready evidence, so compliance teams shift from reactive scrambling to proactive assurance.

**Strategic Pillars:**

1. **Regulatory coverage depth** — Support the regulations that matter most to our top enterprise segment (banking, payments) before expanding breadth. *Trade-off:* we decline adjacent verticals (healthcare, insurance) this horizon. *Reinforces:* depth in core regs is the credibility that lands the enterprise logos Pillar 3 needs.
2. **Audit-ready evidence automation** — Every flag produces an immutable, exportable evidence trail an auditor accepts without rework. *Trade-off:* fewer resources on a real-time alerting dashboard. *Reinforces:* the evidence trail is the proof point that drives renewal and expansion.
3. **Platform-native integration** — Deliver as a deeply embedded module of the existing platform, not a bolt-on, leveraging shared identity, data, and audit logs. *Trade-off:* no standalone product for non-platform customers. *Reinforces:* native integration lowers adoption cost, accelerating coverage feedback for Pillar 1.

**Success Metrics:**
- Reduction in average audit-preparation time for adopting institutions (the core outcome).
- Percentage of compliance drift caught before the audit window (proves Pillar 1 + 2).
- Net revenue retention within the enterprise segment (proves expansion / Pillar 3).
- Percentage of generated evidence accepted by auditors without manual rework (proves Pillar 2).

---

## 6. Bilingual note (EN / CN)

Produce the document in the language of the user's input, keeping the section structure identical. Useful section-heading equivalents:

| English | 中文 |
|---|---|
| Vision Statement | 愿景陈述 |
| Mission Statement | 使命陈述 |
| Strategic Pillars | 战略支柱 |
| Strategic Context | 战略背景 |
| Where to Play / How to Win | 在哪竞争 / 如何取胜 |
| Success Metrics | 成功指标 |
| Key Constraints | 关键约束 |
| Differentiation | 差异化 |
| Trade-off | 取舍 |

When writing in Chinese, keep the vision aspirational and concise (one to two sentences) just as in English, and preserve the same altitude discipline: 愿景描述目的地，战略描述路径与取舍。
