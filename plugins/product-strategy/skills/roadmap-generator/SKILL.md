---
name: roadmap-generator
description: >-
  Generate a Now-Next-Later roadmap from OKRs, grouped by value theme with
  each theme linked to the OKR it serves. Use when asked to build a roadmap or
  turn OKRs into prioritized initiatives.
argument-hint: "<OKRs, or paste output from okr-generator>"
---

# Now-Next-Later Roadmap Generator

Turn OKRs into an outcome-oriented Now-Next-Later roadmap. This is the third step in the **Vision → Strategy → OKRs → Now-Next-Later Roadmap** pipeline. OKRs are the primary input — either piped from the `okr-generator` skill or pasted by the user.

A roadmap here is a set of **value themes**, not a feature list. Each theme answers "what outcome are we chasing and which OKR does it serve," never "what screens will we build." Match the output language to the language of the user's input (English or Chinese); keep these instructions internal.

## When to Use

- Converting a set of OKRs into a sequenced, theme-based roadmap
- Sequencing initiatives across Now / Next / Later horizons by confidence and dependency
- Translating a backlog of candidate work into outcome-driven themes
- Producing a roadmap artifact ready for team review and stakeholder alignment

## Process

### 1. Light Interview

OKRs carry most of the signal, so keep the interview short. Ask **one question at a time**, each with a **recommended default** the user can confirm or redirect. If the OKRs or codebase already answer a question, skip it.

Resolve these before generating:

1. **OKRs** — Confirm the OKRs in scope. If the user pasted them, restate them compactly. If none were supplied, ask for them (or offer to run `okr-generator` first). Everything downstream links back to these.
2. **Team capacity & resources** — How many people, what skills, and what is realistically deliverable in the near term? This bounds what can live in **Now**.
3. **Constraints** — Technical (legacy systems, platform limits, tech debt) and business (budget, compliance, contractual deadlines, partner dependencies).
4. **Candidate initiatives** *(optional)* — Any existing backlog, in-flight work, or ideas already on the table. Cluster these into themes rather than carrying them forward verbatim.

Stop interviewing once OKRs, capacity, and constraints are clear. Briefly summarize the shared understanding, then proceed.

### 2. Derive Value Themes

A **theme** is a coherent area of investment defined by the outcome it produces. Derive themes top-down from the OKRs, not bottom-up from features.

For each theme, establish:

- **Name** — names the outcome or area of change ("Activation Flow Restructuring"), not a feature ("Login page")
- **OKR link** — the specific OKR(s) this theme advances; every theme must link to at least one
- **Value** — the expected business or user outcome, stated as a result, not an output
- **Scope (theme level)** — the shape of the work in one or two sentences; explicitly *not* a task breakdown

If a candidate cannot be tied to an OKR, it does not belong on the roadmap — flag it for the user instead of inventing a link.

### 3. Place Themes into Now / Next / Later

Assign each theme to exactly one horizon. These are **confidence-and-sequence buckets, not dates** — never attach quarters or months unless the user explicitly asks for them.

- **Now** — Committed and executable. Realistic given the stated capacity and constraints, with understood scope. The team could start immediately.
- **Next** — Committed *direction*, flexible on detail. The intent is clear; the exact shape will firm up as Now completes. Depends on or builds upon Now.
- **Later** — Strategic and deliberately open-ended. Directionally valuable but unshaped, lower-confidence, or gated on learning from earlier horizons. Placeholders for bets, not commitments.

Balance the horizons: Now should not exceed what capacity allows, and Later should hold the genuinely uncertain or downstream bets rather than becoming a dumping ground.

### 4. Write the Roadmap

Group by horizon, then list themes under each. Use this structure:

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

### 5. Outcome, Not Output

This is the rule that makes or breaks the roadmap. Every theme must read as an outcome the user can evaluate, not a unit of work to build.

**GOOD — value themes:**

> ## Now
> - **Activation Flow Restructuring** (supports OKR 1)
>   - **Value:** dramatically shorten the time for users to reach core value
>
> ## Next
> - **Personalized Onboarding** (supports OKR 1 & 2)
>   - **Value:** differentiated paths by user type, improving early retention
>
> ## Later
> - **Community-driven Growth Loop** (supports OKR 3)
>   - **Value:** build a self-sustaining growth engine and reduce acquisition cost

**BAD — a feature list disguised as a roadmap:**

> ## Now
> - Build login page
> - Implement payment
> - Optimize search algorithm

The bad example fails because each item is a deliverable with no stated outcome and no OKR link — it tells the team *what to build* but not *why it matters* or *what success looks like*. "Optimize search algorithm" is output; "Reduce search abandonment so users find products faster (supports OKR 2)" is the theme it belongs to.

### 6. Self-Review

Before delivering, verify every item:

- [ ] Every theme expresses an **outcome/value**, not a feature or deliverable
- [ ] Every theme links to at least one **specific OKR**
- [ ] No item is a bare feature ("build X", "implement Y", "optimize Z")
- [ ] **Now** is realistic and executable under the stated capacity and constraints
- [ ] **Next** is committed in direction but flexible on detail
- [ ] **Later** is strategic and open-ended, not a backlog dump
- [ ] Horizons use **Now / Next / Later** — no quarter dates unless explicitly requested
- [ ] A **Trade-offs & Rationale** section explains the Later deferrals
- [ ] Output language matches the user's input language

If any theme reads as output rather than outcome, rewrite it — name the result and attach the OKR — before delivering.

## Common Pitfalls

- **Feature lists in disguise** — A theme that lists what to build instead of the outcome it produces. Reframe around the result and link the OKR.
- **Orphan themes** — Work with no OKR link. Either find the real link or cut it.
- **Date creep** — Slipping "Q3", "next month", or sprint numbers into horizons. Keep Now/Next/Later unless the user asks for dates.
- **Overloaded Now** — Stuffing Now beyond what capacity allows. Demote to Next/Later.
- **Later as a graveyard** — Dumping every unscoped idea into Later. Later is for strategic bets, not everything that did not fit.

## Reference Files

For detailed patterns, worked examples, and templates, consult:

- **`references/roadmap-patterns.md`** — Full Now-Next-Later examples across domains (B2B SaaS, consumer growth, platform/infra), theme-derivation patterns, the outcome-vs-output rewrite table, a bilingual (EN/CN) output template, and a Trade-offs & Rationale guide.
