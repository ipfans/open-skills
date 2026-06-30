---
name: strategy-full
description: >-
  Produce OKRs, a Now-Next-Later roadmap, and execution recommendations in one
  pass after a discovery interview. Use when asked for the full strategy
  deliverable or end-to-end planning in one go.
argument-hint: "<vision/strategy context, business goals, or existing OKRs to build on>"
---

# Strategy Full (OKRs + Roadmap + Execution)

Produce a complete strategy deliverable in one pass: OKRs, a Now-Next-Later roadmap derived from those OKRs, an explicit OKR↔theme mapping, and execution recommendations. This is the one-shot path — the same rigor as running `okr-generator` and `roadmap-generator` separately, but in a single coherent artifact.

Match the output language to the user's input language.

## Process

### 1. Discovery Interview

Interview the user until the plan is fully grounded. Walk each branch, resolving dependencies one at a time.

**Rules:**

- Ask **one question at a time**. Wait for the answer before the next.
- For each question, **propose a concrete recommended answer** the user can confirm or redirect.
- If a question is answerable by **exploring the codebase**, explore instead of asking.
- Push back on vagueness — if a goal is a platitude, ask what outcome and number would prove it.

**Decision branches:**

1. **Vision & Strategy** — What is the vision and chosen strategy? If one exists, anchor to it. If the user ran `vision-strategy`, reuse that output.
2. **Current Business Goals** — What outcomes matter most this cycle? What does success look like in concrete, measurable terms?
3. **Constraints** — Team size, budget, timeline, market timing, regulatory or platform dependencies.
4. **Available Resources** — Team composition, capacity, external dependencies.
5. **Existing OKRs or Backlog** — Current OKRs, initiatives, or backlog to build on or reconcile against.
6. **Technical Context** *(codebase available)* — What the product does today and what the architecture makes easy or hard. Explore to answer.

**Done when**: every branch is resolved or explicitly deferred, and the user has confirmed a summary of the shared understanding.

### 2. Generate in Strict Order

Execute these steps in order — each depends on the previous.

**Step 1 — OKRs.** Generate 2-4 Objectives, each with 3-5 Key Results. Key Results are measurable **outcomes** (baseline → target with measurement method), never tasks. Consult `references/okr-patterns.md` for the outcome-vs-task catalog, worked examples, and measurement patterns.

**Step 2 — Now-Next-Later Roadmap.** Derive the roadmap from the OKRs above. Organize by **value themes**, not feature lists. Use Now / Next / Later horizons — never dates. Consult `references/roadmap-patterns.md` for theme-derivation patterns, examples, and templates.

**Step 3 — OKR↔Theme Mapping.** Every roadmap theme must reference the OKR(s) it advances. If a theme supports no OKR, cut it or surface the gap. If an OKR has no supporting theme, flag it.

**Step 4 — Execution Recommendations.** Prioritization rationale, key trade-off decisions, main risks, and items needing additional team support. Make every recommendation specific to this plan — no generic boilerplate.

**Done when**: all four steps complete and the self-review passes.

### 3. Output Structure

```markdown
## OKRs

### Objective 1: [Inspirational, qualitative statement]

- **KR1:** [Outcome] — from [baseline] to [target]; measured by [method]
- **KR2:** ...
- **KR3:** ...

### Objective 2: [...]

...

## Now-Next-Later Roadmap

### Now (Current Focus)

- **[Theme Name]** (supports Objective N) — Value: [outcome]
- ...

### Next (Up Next)

- **[Theme Name]** (supports Objective N) — Value: [...]
- ...

### Later (Strategic Horizon)

- **[Theme Name]** (supports Objective N) — Value: [...]
- ...

## Trade-offs & Recommendations

- **Key trade-off decisions:** [what is prioritized over what, and why]
- **Potential risks:** [main risks and mitigations]
- **Items requiring additional support:** [resources, decisions, or dependencies needed]
```

### 4. Self-Review

Verify the complete deliverable. Fix any failure before output.

- [ ] **Every KR is an outcome** with baseline → target and measurement method
- [ ] **2-4 Objectives, 3-5 KRs each**
- [ ] **Roadmap uses value themes on Now-Next-Later** — no dates, no feature lists
- [ ] **Every theme links to an OKR** — every OKR has at least one theme (or the gap is surfaced)
- [ ] **Trade-offs and risks are specific** to this plan
- [ ] **OKR↔theme mapping is complete** — no orphans on either side

**Done when**: every check passes.

## Reference Files

- **`references/okr-patterns.md`** — OKR frameworks, outcome-vs-task catalog, measurement patterns, worked examples, bilingual templates.
- **`references/roadmap-patterns.md`** — Now-Next-Later patterns, value-theme examples, OKR-to-theme mapping, bilingual templates.
