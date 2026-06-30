---
name: okr-generator
description: >-
  Generate outcome-oriented OKRs from Vision, Strategy, and business context.
  Use when asked to write OKRs, set quarterly objectives, or turn a
  vision/strategy into measurable goals.
argument-hint: "<vision/strategy/business context, or quarter to plan>"
---

# OKR Generation

Generate outcome-oriented OKRs from a Vision, Strategy, and business context. This is the second step in the **Vision → Strategy → OKRs → Now-Next-Later Roadmap** pipeline.

Match the output language to the user's input language.

The single rule that makes or breaks every OKR: a Key Result is a **measurable outcome**, never a task or output. If a KR can be marked "done" by shipping something — rather than by a metric moving — it is a task. Rewrite it by asking what the task is supposed to *cause*.

## Process

### 1. Discovery Interview

Interview the user until reaching shared understanding. Walk each branch, resolving dependencies one at a time.

**Rules:**

- Ask **one question at a time**. Wait for the answer before the next.
- For each question, **propose a concrete recommended answer** the user can confirm or redirect.
- If a question is answerable by **exploring the codebase**, explore instead of asking.

**Decision branches:**

1. **Vision & Strategy** — What is the Vision and Strategy? If the user ran `vision-strategy`, accept its output directly. Otherwise, establish both before proceeding — OKRs are meaningless without them.
2. **Period & Focus** — Which quarter or period? What is the single most important business goal for that window?
3. **Prior Results** — Were there OKRs last period? What was hit, missed, or abandoned, and why?
4. **Baselines & Instrumentation** — What metrics are tracked today, and what are their current values? A KR without a baseline cannot have an honest target.
5. **Resources & Constraints** — Headcount, budget, technical debt, platform limits.
6. **Pain Points & Opportunities** — What is most broken, and where is the biggest unrealized upside?
7. **Stakeholder Expectations** — What do leadership, customers, or partners expect this period?

**Done when**: every branch is resolved or explicitly deferred, and the user has confirmed a summary of the shared understanding.

### 2. Draft OKRs

Generate **2-4 Objectives**, each with **3-5 Key Results**.

**Objectives** are qualitative and inspiring — a memorable, ambitious statement of a desired end state, aligned to a strategic pillar. Fewer, sharper Objectives beat a long list.

**Key Results** are measurable outcomes with explicit baselines and targets. Use the "from X to Y" form. For each KR, provide:

- **Why it matters** — the link between this metric moving and the Objective being achieved
- **Measurement method** — source of truth and how the number is computed
- **Leading indicators** — early signals the KR is trending toward target before the lagging metric moves

Apply the outcome test to every KR during drafting: outcomes describe a change in the world; tasks describe work the team performs. "Launch new homepage" is a task. "Homepage visitor-to-signup conversion from 2.1% to 4.5%" is an outcome. Consult `references/okr-patterns.md` for the full outcome-vs-task rewrite catalog, worked examples across domains, measurement method patterns, and baselines-from-zero guidance.

### 3. Risks & Assumptions

End every OKR set with a **Risks & Assumptions** section:

- Assumptions the targets depend on
- External risks that could invalidate a KR
- Internal risks (capacity, attrition, tech debt)
- Any KR whose baseline is estimated rather than measured — flag for instrumentation

**Done when**: every assumption is specific to this plan, not generic boilerplate.

### 4. Self-Review

Validate the full set. Fix any failure before output.

- [ ] **Every KR is an outcome** — none can be completed merely by shipping
- [ ] **Every KR has baseline → target** ("from X to Y") with measurement method named
- [ ] **Objectives are inspiring and Strategy-aligned** — each traces to a strategic pillar
- [ ] **2-4 Objectives, 3-5 KRs each**
- [ ] **Targets are ambitious yet achievable** — ~70% confidence; calibrate against prior results
- [ ] **Each KR has leading indicators**
- [ ] **Risks & Assumptions** section is present and specific
- [ ] **No vanity metrics** — every KR ties to real value

**Done when**: every check passes.

## Output Format

Deliver clean Markdown. For each Objective, render KRs as a table:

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

## Reference Files

- **`references/okr-patterns.md`** — Worked OKR examples across domains (activation, retention, revenue, reliability, developer experience), outcome-vs-task rewrite catalog, KR writing checklist, leading indicators guide, measurement methods, and baselines-from-zero guidance.
