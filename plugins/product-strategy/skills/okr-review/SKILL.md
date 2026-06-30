---
name: okr-review
description: >-
  Audit existing OKRs for anti-patterns, weak Key Results, vague Objectives,
  and strategic misalignment, then suggest concrete rewrites. Use when asked to
  review, critique, or grade OKRs.
argument-hint: "<existing OKRs to review; optionally Vision/Strategy for alignment>"
---

# OKR Review

Audit existing OKRs and return a structured critique: flag anti-patterns, weak Key Results, vague Objectives, and strategic misalignment, then propose concrete rewrites. This is the **review counterpart** to the `okr-generator` skill in the Vision → Strategy → OKRs → Now-Next-Later pipeline — use it to harden OKRs that already exist rather than to author new ones.

Match the output language to the user's input — review in Chinese if the OKRs and request are in Chinese, English if English. Keep these instructions in mind regardless of output language.

## When to Use

- Critiquing a draft or finalized set of OKRs before they are committed
- Diagnosing why OKRs read like a task list instead of measurable outcomes
- Checking whether OKRs actually trace to a stated Vision or Strategy
- Grading OKRs at quarter start (are they ambitious and well-formed?) or quarter end (were they measurable enough to grade honestly?)

## Core Principle

A Key Result is a **measurable outcome**, never a task or output. The central job of this review is to apply one test to every KR:

> **"Can this be marked 'done' by shipping something, rather than by a metric moving?"**

If yes, it is a task masquerading as a Key Result — flag it and supply an outcome-shaped rewrite. The review's value is in catching what looks fine but is not: a plausible-sounding "Launch X" that proves nothing about whether the Objective was achieved.

## Inputs

Take OKRs as **direct input** — there is no discovery interview. Accept them from pasted text, a file path, or the conversation context. Optionally accept a **Vision and/or Strategy** to enable alignment checking; if none is provided, run all other dimensions and explicitly note that alignment was not assessed (do not invent a strategy to grade against).

If the input is ambiguous (e.g., it is unclear which lines are Objectives vs. Key Results), restate the parsed structure first and proceed on the most reasonable reading rather than blocking on questions.

## Review Dimensions

Audit every OKR set against these five dimensions. Assign each finding a severity: **Critical** (breaks the OKR — e.g., a task-as-KR or an unmeasurable target), **Warning** (meaningfully weakens it — e.g., vanity metric, kitchen-sink Objective), or **Suggestion** (a refinement — e.g., add a leading indicator).

### A. Key Result Quality

For **each** Key Result, check:

- **Outcome vs. task** — Is it a measurable change in the world, or disguised work? A KR that completes by shipping ("Launch", "Build", "Add", "Migrate", "Complete") is a task. Flag as:
  > "This KR reads like a task: '[KR text]'. Consider reframing as the outcome it should cause: '[suggested outcome with baseline → target]'."
- **Measurable with baseline → target** — Does it state a current value and a target ("from X to Y")? A target with no baseline cannot be graded honestly. Flag missing baselines explicitly.
- **Ambitious but achievable** — Is it a genuine stretch, or sandbagged (a target already nearly met)? Both extremes are problems; calibrate against any stated prior results.
- **Clear measurement method** — Is the source of truth identifiable (analytics event, query, survey, dashboard)? If a metric cannot be computed from a named source, the KR is unverifiable.

### B. Objective Quality

For **each** Objective, check:

- **Inspiring and outcome-framed** — Does it state a desired end state worth rallying behind, or is it a metric, a task, or a department name? Flag as:
  > "This Objective is too tactical/vague: '[text]'. Consider: '[inspiring, outcome-framed rewrite]'."
- **Focused** — Does it pursue one coherent intent, or is it a "kitchen-sink" Objective bundling several unrelated goals? If it needs "and" to join unrelated ideas, it should split.
- **Communicates why it matters** — Is the strategic or customer reason for this Objective evident, even implicitly?

### C. Structure

- **Number of Objectives** — 2-4 is healthy. Fewer than 2 may be under-scoped; more than 4 dilutes focus.
- **KRs per Objective** — 3-5 is healthy. One or two KRs rarely prove an Objective; six or more signals an unfocused Objective or a roadmap leaking in.
- **Overlap and conflict** — Do any KRs duplicate each other, or pull in opposing directions (e.g., a growth KR that a quality KR would penalize)?
- **Independence** — Are Objectives distinct, or do they restate one another?

### D. Alignment (only if Vision/Strategy provided)

- **Objective → Strategy traceability** — Does each Objective clearly advance a strategic pillar? Flag any Objective that connects to no pillar.
- **Coverage gaps** — Is any strategic pillar left with no OKR coverage at all?
- **Orphan OKRs** — Does any Objective or KR pursue something the strategy does not call for? Flag it as scope drift, not necessarily wrong, but unexplained.

If no Vision/Strategy was supplied, state: "Alignment not assessed — no Vision/Strategy provided."

### E. Completeness

- **Perspective balance** — Across the set, are the relevant lenses represented (customer, revenue, operational/quality, learning/growth)? Note any conspicuously absent perspective, sized to the team's scope.
- **Leading indicators** — Are early signals identified, or are all KRs lagging metrics that only reveal success after the period ends?
- **Risks and dependencies** — Are assumptions, external risks, or instrumentation gaps acknowledged anywhere?

## Output Format

Deliver clean Markdown. Lead with a scannable summary, then per-Objective findings, then a Key Results audit table, then prioritized recommendations.

```markdown
## OKR Review Summary

**Overall Score:** X/10
**Critical Issues:** N
**Improvement Opportunities:** N

[2-3 sentence verdict: the single biggest problem and the single biggest strength.]

## Detailed Findings

### Objective 1: [title as written]

- **[Critical | Warning | Suggestion]** [finding, quoting the offending text and naming the fix]
- ...

### Objective 2: [title as written]

- ...

## Key Results Audit

| KR (as written) | Type | Issue | Suggested Rewrite |
| --------------- | ---- | ----- | ----------------- |
| "Launch new dashboard" | Task | No metric; done by shipping | Dashboard weekly active usage from 0 to 40% of accounts |
| "Increase page views" | Vanity | No baseline, weak value link | Returning-user sessions/week from 2.1 to 3.5 |

(Type ∈ Outcome / Task / Vanity / Binary / Sandbagged / Missing-baseline.)

## Recommendations

1. **[Highest priority]** [the change that most improves the set]
2. ...
```

Score on a 1-10 scale: weight Critical issues heavily (each task-as-KR or unmeasurable KR should pull the score down materially), Warnings moderately, Suggestions lightly. A set where every KR is an outcome with a baseline and clear measurement starts at 8+; one where most KRs are tasks lands at 3 or below. State briefly what would move the score up.

## Anti-Patterns to Detect

Scan specifically for these recurring failure modes (full catalog with rewrites in the reference file):

- **Task-as-KR** — "Launch X", "Build Y", "Complete Z", "Migrate to W". Marked done by work, not by a metric. The most common and most important to catch.
- **Vanity metric** — "Increase page views / impressions / signups" with no link to real value and often no baseline.
- **Binary KR** — a yes/no deliverable ("Ship feature", "Pass audit") with no measurement scale. Either reframe as a metric or, if it is a true milestone, move it to the roadmap.
- **Sandbagged KR** — a target already met or nearly so (e.g., "reach 95% uptime" when current is 94.8%). No stretch, no signal.
- **Kitchen-sink Objective** — one Objective trying to cover everything, joined by "and". Split into focused Objectives.
- **Missing baseline** — a target with no stated current state, so progress and ambition are both unknowable.
- **KR = Objective restated** — a "KR" that is just the Objective reworded with a number, proving nothing independently.
- **Roadmap leakage** — initiatives, projects, or features listed as KRs. These belong in the Now-Next-Later roadmap, the next pipeline step.

For each anti-pattern found, quote the exact text, name the pattern, and provide a concrete outcome-shaped rewrite — never just "make this measurable".

## Self-Review

Before delivering the review, confirm:

- [ ] **Every KR was individually assessed** for outcome-vs-task and baseline → target — none skipped
- [ ] **Every flagged task-as-KR has a concrete rewrite**, not generic advice
- [ ] **Severity is assigned** to each finding (Critical / Warning / Suggestion)
- [ ] **Alignment was either assessed or explicitly marked not-assessed** (no invented strategy)
- [ ] **The score is justified** by the findings and names what would raise it
- [ ] **Recommendations are prioritized** — the highest-impact change is first

## Relationship to Other Skills

- When the review concludes the OKRs need a ground-up rewrite rather than patches, hand off to the **`okr-generator`** skill to author a fresh set from Vision and Strategy.
- When alignment cannot be assessed because no strategy exists, suggest the **`vision-strategy`** skill to establish one first — OKRs cannot be meaningfully graded against a strategy that was never written.

## Reference Files

For the complete anti-pattern catalog with worked rewrites, consult:

- **`references/okr-anti-patterns.md`** — Every anti-pattern with before/after examples, the full task-to-outcome rewrite catalog, severity guidance, and sample end-to-end reviews (a strong set and a weak set, each scored).
