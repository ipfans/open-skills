---
name: strategy-full
description: >-
  Produce OKRs, a Now-Next-Later roadmap, and execution recommendations in one
  pass after a discovery interview. Use when asked for the full strategy
  deliverable or end-to-end planning in one go.
argument-hint: "<vision/strategy context, business goals, or existing OKRs to build on>"
---

# Strategy Full (OKRs + Roadmap + Execution)

Produce a complete strategy deliverable in one pass: outcome-oriented OKRs, a Now-Next-Later roadmap derived from those OKRs, an explicit mapping between them, and execution recommendations. This is the one-shot path for users who want the entire artifact at once instead of running OKR generation and roadmap generation as separate steps. Apply the full rigor of both stages — do not trade quality for speed.

Detect the language of the user's input and produce all interview questions and the final deliverable in that language. For Chinese input, write in Chinese; for English input, write in English. Keep the section structure identical across languages.

## When to Use

- Generating OKRs and a roadmap together as a single coherent plan
- Producing a complete quarterly or planning-cycle deliverable in one pass
- Turning a confirmed vision/strategy directly into OKRs + roadmap + execution guidance
- Refreshing an existing plan where OKRs and roadmap must stay in lockstep

## Process

### 1. Discovery Interview

Before generating anything, interview the user relentlessly until reaching shared understanding. Walk down each branch of the decision tree below, resolving dependencies between decisions one at a time. A one-shot deliverable is only as good as the inputs, so do not shortcut this step.

**Rules:**

- Ask **one question at a time**. Wait for the answer before asking the next. Multiple questions at once are bewildering and produce shallow answers.
- For each question, **provide a recommended answer** (a concrete proposal, not "it depends") so the user can simply confirm or redirect.
- If a question can be answered by **exploring the codebase**, explore instead of asking. A repository reveals actual capabilities, scope, and technical constraints — use that evidence to assess feasibility rather than guessing.
- Push back on vagueness. If a goal is a platitude ("grow the business"), ask what specific outcome and number would prove it.
- Do not begin generation until all critical branches are resolved or explicitly deferred.

**Decision branches to walk through:**

1. **Vision & Strategy** — What is the vision and the chosen strategy? If one exists, anchor to it; if not, capture enough strategic direction to ground OKRs. (If the user has run the vision-strategy stage, reuse that output.)
2. **Current Business Goals** — What outcomes matter most this cycle? What does success look like in concrete, measurable terms?
3. **Constraints** — What limits the plan: team size, budget, timeline, market timing, regulatory or platform dependencies?
4. **Available Resources** — Who and what is available to execute? Team composition, capacity, and any external dependencies.
5. **Existing OKRs or Backlog** — Are there current OKRs, initiatives, or a backlog to build on or reconcile against? Reuse what is still valid rather than reinventing.
6. **Technical Context** (when a codebase is available) — What does the product do today, and what does its architecture make easy or hard? Explore to answer this, and use it to judge what is realistically achievable.

Stop interviewing when the user says they are satisfied, or every branch above has been resolved or explicitly marked out of scope. Then summarize the shared understanding in a short recap and get explicit confirmation before proceeding to generation.

### 2. Generate in Strict Order

After confirmation, execute these steps in order. Each step depends on the previous one, so do not reorder.

- **Step 1 — OKRs.** Generate 2-4 Objectives, each with 3-5 Key Results. Objectives are qualitative and inspirational; Key Results are measurable **outcomes** with explicit measurement methods (baseline → target, and how it is measured). See `references/okr-patterns.md`.
- **Step 2 — Now-Next-Later Roadmap.** Derive the roadmap from the OKRs above. Organize by **value themes**, not feature lists. Use the Now / Next / Later horizons — never specific dates. See `references/roadmap-patterns.md`.
- **Step 3 — Map themes to OKRs.** Every roadmap theme must reference the OKR(s) it advances. If a theme supports no OKR, either cut it or surface the gap explicitly. If an OKR has no supporting theme, flag it.
- **Step 4 — Execution recommendations.** Provide prioritization rationale, key trade-off decisions, the main risks, and the items that need additional team support to succeed.

### 3. Output Structure

Produce exactly this structure, in this order:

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

- **[Theme Name]** (supports Objective N) — Value: [the user/business value this delivers]
- ...

### Next (Up Next)

- **[Theme Name]** (supports Objective N) — Value: [...]
- ...

### Later (Strategic Horizon)

- **[Theme Name]** (supports Objective N) — Value: [...]
- ...

## Trade-offs & Recommendations

- **Key trade-off decisions:** [what is being prioritized over what, and why]
- **Potential risks:** [the main risks to the plan and any mitigations]
- **Items requiring additional team support:** [resources, skills, decisions, or dependencies needed to execute]
```

### 4. Apply the Strict Rules from Both Stages

Enforce every rule below during generation — these are the same constraints the standalone OKR and roadmap skills apply:

- **Key Results are outcomes, not tasks.** A KR measures a change in user or business behavior, not the completion of work. "Ship feature X" is a task; "increase X-retention from A to B" is an outcome.
- **Every KR is measurable.** State the baseline, the target, and the measurement method. A KR with no number is not a KR.
- **Objectives are qualitative and inspirational.** They set direction; the KRs make them measurable.
- **The roadmap uses value themes, not a feature list.** Each item names the value delivered, not the components to build.
- **Now-Next-Later, never dates.** Horizons express confidence and sequencing, not commitments to specific delivery dates. Now is well-understood and in motion; Next is shaped but not started; Later is directional.
- **Coupling is explicit.** OKRs and roadmap are one coherent plan — every theme links to an OKR, and the execution section reflects the same priorities.

### Good vs. Bad Examples

**OKR (Key Result):**

- ✅ Good (outcome): "Increase 7-day activation rate from 32% to 55%."
- ❌ Bad (task): "Launch new homepage."

**Roadmap (theme):**

- ✅ Good (value theme): "Activation Flow Restructuring (supports OKR 1) — Value: shorten time to core value."
- ❌ Bad (feature list): "Build login page, implement payment."

## Self-Review

Before delivering, run this checklist and fix any failures **before** producing final output:

- [ ] **All KRs are outcomes, not tasks** — each measures a change in behavior or result, with a baseline, target, and measurement method.
- [ ] **There are 2-4 Objectives, each with 3-5 KRs** — not more, not fewer.
- [ ] **The roadmap uses Now-Next-Later with value themes** — no dates, no raw feature lists.
- [ ] **Every theme links to an OKR** — and every OKR has at least one supporting theme (or the gap is surfaced).
- [ ] **Trade-offs, risks, and support needs are concrete** — not generic boilerplate.
- [ ] **No anti-patterns** — none of the bad-example shapes above appear anywhere in the deliverable.

If any check fails, revise and re-run the checklist rather than shipping a weak deliverable.

## Common Anti-Patterns

Watch for and correct these during generation:

- **Task lists masquerading as Key Results** — "build," "launch," "ship," "implement" as a KR. Convert to the outcome the work is meant to produce.
- **Roadmap as a backlog** — listing features or components instead of value themes. Reframe around the value each theme delivers.
- **Dates sneaking into Now-Next-Later** — "by Q3," "in March." Replace with horizon and confidence.
- **Orphan themes or orphan OKRs** — a roadmap theme with no OKR, or an OKR no theme advances. Cut, re-link, or flag.
- **Hollow execution section** — risks and trade-offs that could apply to any plan. Make them specific to this one.

## Reference Files

For detailed frameworks, worked examples, and templates, consult:

- **`references/okr-patterns.md`** — OKR frameworks, outcome-vs-task conversion examples, measurement-method patterns, and the bilingual (EN/CN) OKR template.
- **`references/roadmap-patterns.md`** — Now-Next-Later patterns, value-theme examples, OKR-to-theme mapping, and the bilingual (EN/CN) roadmap template.
