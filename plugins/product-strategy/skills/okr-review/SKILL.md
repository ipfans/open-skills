---
name: okr-review
description: >-
  Audit existing OKRs for anti-patterns, weak Key Results, vague Objectives,
  and strategic misalignment, then suggest concrete rewrites. Use when asked to
  review, critique, or grade OKRs.
argument-hint: "<existing OKRs to review; optionally Vision/Strategy for alignment>"
---

# OKR Review

Audit existing OKRs and return a structured critique with concrete rewrites. The review counterpart to `okr-generator` — use it to harden OKRs that already exist, not to author new ones.

Match the output language to the user's input language.

## Inputs

Take OKRs as **direct input** — no discovery interview. Accept from pasted text, a file path, or conversation context. Optionally accept a **Vision and/or Strategy** to enable the alignment dimension; if none is provided, skip alignment and note it was not assessed.

If the input is ambiguous, restate the parsed structure and proceed on the most reasonable reading.

## Review Dimensions

Audit every OKR set against these five dimensions. Assign each finding a severity: **Critical** (breaks the OKR), **Warning** (meaningfully weakens it), or **Suggestion** (a refinement).

### A. Key Result Quality

For **each** Key Result, apply the outcome test — can this KR be marked "done" by shipping something rather than by a metric moving? If yes, it is a **task-as-KR**. Flag it with the exact text and supply an outcome-shaped rewrite with baseline → target.

Also check:

- **Baseline → target** — does it state current value and target ("from X to Y")? Flag missing baselines.
- **Ambitious but achievable** — genuine stretch, or sandbagged?
- **Measurement method** — is the source of truth identifiable?

### B. Objective Quality

For **each** Objective:

- **Inspiring and outcome-framed** — a desired end state, not a metric, task, or department name
- **Focused** — one coherent intent, not a kitchen-sink Objective joined by "and"
- **Strategic connection** — the reason this matters is evident

### C. Structure

- **2-4 Objectives** — fewer under-scopes; more than 4 dilutes focus
- **3-5 KRs per Objective** — one or two rarely prove an Objective; six or more signals scope leak
- **Overlap and conflict** — KRs that duplicate or pull against each other
- **Independence** — Objectives are distinct, not restating one another

### D. Alignment (only if Vision/Strategy provided)

- **Objective → Strategy traceability** — does each Objective advance a strategic pillar?
- **Coverage gaps** — is any pillar left with no OKR coverage?
- **Orphan OKRs** — does any Objective pursue something the strategy does not call for?

If no Vision/Strategy supplied: "Alignment not assessed — no Vision/Strategy provided."

### E. Completeness

- **Perspective balance** — customer, revenue, operational/quality, learning/growth lenses represented?
- **Leading indicators** — are early signals identified, or are all KRs lagging?
- **Risks and dependencies** — assumptions and instrumentation gaps acknowledged?

Consult `references/okr-anti-patterns.md` for the full 18-item anti-pattern catalog with severity guidance, scoring rubric, "So What?" and "How Would We Know?" remediation tests, and team-type bias patterns.

## Output Format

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

## Key Results Audit

| KR (as written) | Type | Issue | Suggested Rewrite |
| --------------- | ---- | ----- | ----------------- |
| "Launch new dashboard" | Task | No metric; done by shipping | Dashboard weekly active usage from 0 to 40% of accounts |

(Type: Outcome / Task / Vanity / Binary / Sandbagged / Missing-baseline)

## Recommendations

1. **[Highest priority]** [the change that most improves the set]
2. ...
```

Score 1-10: weight Criticals heavily (each task-as-KR pulls the score down materially). Every KR is an outcome with baseline and measurement → 8+. Most KRs are tasks → 3 or below. State what would raise the score.

## Self-Review

- [ ] **Every KR individually assessed** for outcome-vs-task and baseline → target — none skipped
- [ ] **Every flagged task-as-KR has a concrete rewrite** with baseline → target, not generic advice
- [ ] **Severity assigned** to each finding
- [ ] **Alignment assessed or explicitly marked not-assessed**
- [ ] **Score justified** by findings; names what would raise it
- [ ] **Recommendations prioritized** — highest-impact first

When the review concludes the OKRs need a ground-up rewrite rather than patches, recommend `okr-generator`. When alignment cannot be assessed because no strategy exists, recommend `vision-strategy`.

## Reference Files

- **`references/okr-anti-patterns.md`** — Full anti-pattern catalog (18 patterns with severity, before/after, remediation), scoring rubric, review findings by team type, rewriting guide, and review checklist template.
