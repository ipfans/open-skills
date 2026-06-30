---
name: okr-generator
description: >-
  Generate outcome-oriented OKRs from Vision, Strategy, and business context.
  Use when asked to write OKRs, set quarterly objectives, or turn a
  vision/strategy into measurable goals.
argument-hint: "<vision/strategy/business context, or quarter to plan>"
---

# OKR Generation

Generate high-quality, outcome-oriented OKRs from a Vision, a Strategy, and business context. This is the **second step** in the Vision → Strategy → OKRs → Now-Next-Later Roadmap pipeline: Vision and Strategy feed into OKRs, and the resulting OKRs feed the roadmap.

Match the output language to the user's input — write OKRs in Chinese if the user writes in Chinese, English if English. Keep these instructions in mind regardless of output language.

## When to Use

- Translating a Vision and Strategy into measurable quarterly or annual goals
- Defining Objectives and Key Results for a team, product, or company
- Converting a vague goal ("improve engagement") into outcome-based Key Results
- Reviewing or rewriting existing OKRs that read like task lists

## Core Principle

A Key Result is a **measurable outcome**, never a task or output. The single most important job of this skill is to refuse task-shaped KRs and force every Key Result to answer one question:

> **"How will we know this Objective was actually achieved?"**

If a proposed KR can be marked "done" by shipping something — rather than by a metric moving — it is a task, not a Key Result. Rewrite it.

## Process

### 1. Discovery Interview

Before generating any OKRs, interview the user until reaching shared understanding. Walk down each branch of the decision tree, resolving dependencies one by one.

**Rules:**

- Ask **one question at a time**. Wait for the answer before asking the next. Multiple questions at once are bewildering.
- For each question, **provide a recommended answer** so the user can simply confirm or redirect.
- If a question can be answered by **exploring the codebase** (e.g., what is technically feasible, what instrumentation exists, what the product does today), explore instead of asking.
- Do not generate OKRs until all critical branches are resolved.

**Decision branches to walk through:**

1. **Vision & Strategy** — What is the Vision and the Strategy? If the user ran the `vision-strategy` skill, accept its output directly. Otherwise, establish both before proceeding — OKRs are meaningless without them.
2. **Period & Focus** — Which quarter or period is this for? What is the single most important business goal for that window?
3. **Prior Results** — Were there OKRs last period? What was hit, missed, or abandoned, and why? Past grades reveal realistic targets and recurring blockers.
4. **Baselines & Instrumentation** — What metrics are tracked today, and what are their current values? A KR without a baseline cannot have an honest target.
5. **Resources & Constraints** — Headcount, budget, technical debt, platform limits. OKRs must be achievable with what the team actually has.
6. **Pain Points & Opportunities** — What is most broken, and where is the biggest unrealized upside? These become Objectives.
7. **Stakeholder Expectations** — What do leadership, customers, or partners expect this period? Surface commitments that must be reflected.

Stop interviewing when the user says they are satisfied, or every branch above is resolved or explicitly marked out of scope. Then summarize the shared understanding and get confirmation before generating.

### 2. Draft Objectives

Generate **2-4 Objectives**. Each Objective should be:

- **Qualitative and inspiring** — a memorable, ambitious statement of intent, not a metric
- **Aligned to the Strategy** — every Objective traces to a strategic pillar
- **Time-bound** to the period
- **Outcome-framed** — describes a desired end state, not an activity

Fewer, sharper Objectives beat a long list. If everything is a priority, nothing is.

### 3. Draft Key Results

For each Objective, write **3-5 Key Results**. Every KR must be a measurable outcome with a clear baseline and target. Use the form "from X to Y" wherever possible so progress is unambiguous.

For each Key Result, provide:

- **Why it matters** — the link between this metric moving and the Objective being achieved
- **Measurement method** — the source of truth and how the number is computed (analytics event, query, survey, dashboard)
- **Leading indicators** — early signals that the KR is trending toward target before the lagging metric fully moves

### 4. Distinguish Outcomes from Tasks (Critical)

Apply this test to every KR. Outcomes describe a change in the world; tasks describe work the team performs.

**Bad OKR (anti-pattern) — these are tasks, not outcomes:**

> **Objective:** Improve user engagement
> **Key Results:**
> - Launch new homepage
> - Add 3 new features
> - Optimize loading speed

Each "Key Result" above is marked done by completing work, not by a metric moving. "Launch new homepage" says nothing about whether engagement improved.

**Good OKR — outcome-based with baselines and targets:**

> **Objective:** Significantly improve new-user activation so product value is perceived faster
> **Key Results:**
> - New-user 7-day core-value-action completion rate from **32% to 55%**
> - Median time to first Aha! moment from **4 days to 1.5 days**
> - Activation-flow NPS from **+12 to +35**

Each KR names a metric, a baseline, and a target. If activation does not improve, the OKR is not met — regardless of how much was shipped.

**When a KR looks like a task, rewrite it by asking what the task is supposed to *cause*:**

| Task-shaped (reject) | Outcome-shaped (accept) |
| --- | --- |
| Launch new onboarding flow | New-user activation rate from 32% to 55% |
| Add 3 new features | Weekly active feature adoption from 1.4 to 2.3 features/user |
| Optimize loading speed | Median page load from 4.1s to under 1.5s; bounce rate from 38% to 25% |
| Migrate to new billing system | Failed-payment rate from 6% to under 2% |

### 5. Risks & Assumptions

End every OKR set with a **Risks & Assumptions** section. Capture:

- Assumptions the targets depend on (e.g., "assumes paid acquisition holds at current volume")
- External risks that could invalidate a KR (market, dependency, seasonality)
- Internal risks (capacity, attrition, unresolved tech debt)
- Any KR whose baseline is estimated rather than measured — flag it for instrumentation

### 6. Self-Review

Before delivering, validate the full set against this checklist. Fix any failure before output.

- [ ] **Every KR is an outcome, not a task** — none can be completed merely by shipping
- [ ] **Every KR has a baseline and a target** ("from X to Y"), with measurement method named
- [ ] **Objectives are inspiring and Strategy-aligned** — each traces to a strategic pillar
- [ ] **2-4 Objectives, 3-5 KRs each** — focused, not a backlog
- [ ] **Targets are ambitious yet achievable** within stated resources and constraints
- [ ] **Each KR has leading indicators** so progress is visible before the lagging metric fully moves
- [ ] **Risks & Assumptions** section is present and specific
- [ ] No vanity metrics — every KR ties to real value, not numbers that look good but mean little

## Output Format

Deliver clean Markdown, ready to paste into Notion or Linear. For each Objective, render KRs as a table:

```markdown
## Objective 1: [Inspiring, qualitative statement]

_Strategic alignment: [which strategic pillar this advances]_

| # | Key Result (from → to) | Why it matters | Measurement | Leading indicators |
| - | ---------------------- | -------------- | ----------- | ------------------ |
| 1 | Metric from X to Y | … | … | … |
| 2 | … | … | … | … |

## Objective 2: …

…

## Risks & Assumptions

- **Assumption:** …
- **Risk:** …
```

## Common Pitfalls

- **Sandbagging** — setting targets the team is certain to hit. OKRs should stretch; ~70% attainment on ambitious KRs is healthier than 100% on safe ones. Calibrate against prior results.
- **Too many Objectives** — more than 4 dilutes focus. Cut to the vital few.
- **KR = Objective restated with a number** — the KR must be a distinct, measurable proof point, not the Objective reworded.
- **Mixing in the roadmap** — initiatives and projects belong in the Now-Next-Later roadmap (the next pipeline step), not in KRs. Keep KRs purely outcome-level.
- **Unmeasurable baselines** — if no baseline exists, either pick a metric that has one or make instrumenting it an explicit prerequisite flagged in Risks & Assumptions.

## Reference Files

For detailed examples and anti-pattern remediation, consult:

- **`references/okr-patterns.md`** — Worked OKR examples across domains (activation, retention, revenue, platform reliability, developer experience), the full task-to-outcome rewrite catalog, and templates for team vs. company-level OKRs.
