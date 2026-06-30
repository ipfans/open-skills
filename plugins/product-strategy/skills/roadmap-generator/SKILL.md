---
name: roadmap-generator
description: >-
  Generate a Now-Next-Later roadmap from OKRs, grouped by value theme with
  each theme linked to the OKR it serves. Use when asked to build a roadmap or
  turn OKRs into prioritized initiatives.
argument-hint: "<OKRs, or paste output from okr-generator>"
---

# Now-Next-Later Roadmap Generator

Turn OKRs into an outcome-oriented Now-Next-Later roadmap. This is the third step in the **Vision → Strategy → OKRs → Now-Next-Later Roadmap** pipeline.

Match the output language to the user's input language.

A roadmap is a set of **value themes**, not a feature list. Each theme answers "what outcome are we chasing and which OKR does it serve" — never "what screens will we build."

## Process

### 1. Light Interview

OKRs carry most of the signal, so keep the interview short. Ask **one question at a time**, each with a **recommended default**. If the OKRs or codebase already answer a question, skip it.

Resolve before generating:

1. **OKRs** — Confirm the OKRs in scope. If none supplied, ask for them (or offer to run `okr-generator` first).
2. **Team capacity** — How many people, what skills, what is realistically deliverable near-term? This bounds **Now**.
3. **Constraints** — Technical (legacy, platform limits, debt) and business (budget, compliance, contractual deadlines, partner dependencies).
4. **Candidate initiatives** *(optional)* — Existing backlog, in-flight work, or ideas. Cluster into themes rather than carrying verbatim.

**Done when**: OKRs, capacity, and constraints are clear, and the user has confirmed a brief summary.

### 2. Derive Value Themes

A **theme** is a coherent area of investment defined by the outcome it produces. Derive themes top-down from OKRs, not bottom-up from features.

For each theme:

- **Name** — names the outcome ("Activation Flow Restructuring"), not a feature ("Login page")
- **OKR link** — the specific OKR(s) this theme advances; every theme must link to at least one
- **Value** — the expected outcome, stated as a result, not an output
- **Scope** — the shape of the work in 1-2 sentences, not a task breakdown

If a candidate cannot tie to an OKR, it does not belong on the roadmap — flag it for the user.

**Done when**: every theme has a name, OKR link, value statement, and scope; and no theme is a bare feature.

### 3. Place Themes into Now / Next / Later

Assign each theme to exactly one horizon. These are **confidence-and-sequence buckets, not dates** — no quarters or months unless the user explicitly asks.

- **Now** — Committed and executable. Realistic given stated capacity. The team could start immediately.
- **Next** — Committed *direction*, flexible on detail. Intent is clear; shape firms up as Now completes.
- **Later** — Strategic and deliberately open-ended. Directionally valuable but unshaped, gated on learning from earlier horizons.

Balance: Now must not exceed capacity. Later holds genuine strategic bets, not a dumping ground.

**Done when**: every theme is placed, Now fits capacity, and Later contains directional bets rather than overflow.

### 4. Write the Roadmap

Group by horizon. Include a **Trade-offs & Rationale** section explaining why Now holds what it holds, why specific bets were deferred to Later, and which OKRs are most/least served.

```markdown
# Now-Next-Later Roadmap

## Now
- **[Theme Name]** (supports OKR X)
  - **Value:** [the outcome — what changes for the user or business]
  - **Scope:** [theme-level shape, 1-2 sentences]

## Next
- **[Theme Name]** (supports OKR X & Y)
  - **Value:** ...
  - **Scope:** ...

## Later
- **[Theme Name]** (supports OKR Z)
  - **Value:** ...
  - **Scope:** ...

## Trade-offs & Rationale
[Why Now holds what it holds; why specific bets were pushed to Later;
 which OKRs are most heavily served and which are under-served.]
```

Consult `references/roadmap-patterns.md` for complete roadmap examples across domains, outcome-vs-output rewrite tables, theme-derivation patterns, OKR-to-theme coverage matrices, and bilingual (EN/CN) templates.

### 5. Self-Review

Verify every item. Fix any failure before output.

- [ ] **Every theme expresses an outcome**, not a feature or deliverable
- [ ] **Every theme links to a specific OKR**
- [ ] **No bare features** ("build X", "implement Y", "optimize Z")
- [ ] **Now is realistic** under stated capacity and constraints
- [ ] **Later is strategic**, not a backlog dump
- [ ] **No dates** unless explicitly requested
- [ ] **Trade-offs & Rationale** section explains the sequencing logic and names under-served OKRs

**Done when**: every check passes.

## Reference Files

- **`references/roadmap-patterns.md`** — Full Now-Next-Later examples (B2B SaaS, developer platform, marketplace), theme-derivation patterns, outcome-vs-output rewrite table, OKR-to-theme coverage matrix, Trade-offs & Rationale guide, and bilingual (EN/CN) templates.
