---
name: user-story
description: >-
  Write INVEST-compliant user stories with Gherkin acceptance criteria.
  Use when asked to "write user stories", "break down a feature/epic",
  "create backlog items".
argument-hint: "<feature/epic/PRD description>"
---

# User Story Writing

Generate high-quality, INVEST-compliant user stories with structured acceptance criteria from feature descriptions, PRDs, or epics.

## When to Use

- Breaking features or epics into actionable user stories
- Creating backlog items with clear acceptance criteria
- Refining vague requirements into testable, estimable stories
- Story slicing when a story is too large for a single sprint

## Process

### 1. Discovery Interview

Before writing any stories, interview the user relentlessly until reaching shared understanding. Walk down each branch of the decision tree, resolving dependencies between decisions one by one.

**Rules:**

- Ask **one question at a time**. Wait for the answer before asking the next. Multiple questions at once are bewildering.
- For each question, **provide a recommended answer** so the user can simply confirm or redirect.
- If a question can be answered by **exploring the codebase**, explore instead of asking.
- Do not generate stories until all critical branches are resolved.

**Decision branches to walk through:**

1. **Users & Personas** — Who are the distinct user roles? What are their goals and pain points?
2. **Core Value** — What problem does this solve? What business outcome matters?
3. **Scope Boundaries** — What is explicitly in scope? What is out? Where is the MVP line?
4. **User Journeys** — What are the key flows? What triggers them? Where do they end?
5. **Business Rules** — What constraints, validations, or conditional logic apply?
6. **Edge Cases** — What happens when things go wrong? Empty states? Concurrent access? Permissions?
7. **Integration Points** — What systems, APIs, or services does this touch?
8. **Design References** — Are there mockups, wireframes, or Figma links?
9. **Non-Functional Requirements** — Any performance, security, accessibility, or i18n constraints?
10. **Dependencies & Sequencing** — Does anything need to ship before this? Any external blockers?

Stop interviewing when: the user says they are satisfied, or every branch above has been resolved or explicitly marked as out of scope. Then summarize the shared understanding and get confirmation before proceeding.

### 2. Identify User Roles and Journeys

Extract distinct user roles from the discovery interview. Map each role to its primary journeys through the feature. Each journey often maps to one or more stories.

### 3. Apply the 3 C's Framework

Structure each story using the 3 C's:

- **Card** — A concise title and one-line description
- **Conversation** — The "As a / I want / So that" statement capturing intent and value
- **Confirmation** — Acceptance criteria that define "done"

### 4. Write Stories in Standard Format

Use this structure for every story:

```markdown
## User Story X: [Short Title]

**Story:** As a [specific user role/persona], I want [action] so that [business value/benefit].

**Acceptance Criteria:**

- Given [precondition]
  When [action]
  Then [expected result]
- Given ...

**Story Points:** [Fibonacci: 1 / 2 / 3 / 5 / 8 / 13]
**Priority:** Critical / High / Medium / Low
**Dependencies:** [if any]
```

### 5. Enforce INVEST Compliance

Validate every story against all six INVEST criteria before output:

| Criterion       | Check                                                   |
| --------------- | ------------------------------------------------------- |
| **I**ndependent | Can be developed and delivered without other stories    |
| **N**egotiable  | Details can be discussed; not an implementation spec    |
| **V**aluable    | Delivers clear value to the user or business            |
| **E**stimable   | Team can estimate effort (not too vague, not too large) |
| **S**mall       | Completable within one sprint                           |
| **T**estable    | Acceptance criteria have clear pass/fail outcomes       |

If a story violates any criterion, slice it further or rewrite before including it.

### 6. Write Acceptance Criteria

Prefer **Given-When-Then (Gherkin)** format for testable, unambiguous criteria. Each story needs 3-6 criteria covering:

- Happy path behavior
- Input validation and error states
- Edge cases and boundary conditions
- Performance or accessibility considerations (when relevant)

For non-behavioral requirements, clear bullet points are acceptable.

### 7. Estimate and Prioritize

Assign story points using the Fibonacci scale (1, 2, 3, 5, 8, 13). Any story rated 13 or above should be sliced into smaller stories. Assign priority based on business value and dependencies.

## Story Slicing Techniques

When a story is too large, apply these slicing strategies:

- **By workflow step** — Separate create / read / update / delete
- **By user role** — Split per persona when behaviors differ
- **By data variation** — Handle simple case first, then complex
- **By interface** — Split API, web UI, mobile
- **By business rule** — Isolate each rule into its own story
- **By acceptance criteria** — If AC list grows beyond 6, split

## Output Checklist

Before delivering stories, verify:

- [ ] Every story uses "As a / I want / So that" format
- [ ] Every story has 4-6 Gherkin acceptance criteria
- [ ] No story exceeds 8 story points
- [ ] Stories are independent and can be developed in any order
- [ ] Each story delivers testable, user-facing value
- [ ] Edge cases and error states are covered
- [ ] Stories collectively cover the full scope of the input

## Optional Enhancements

When the user requests it (or the input warrants it):

- **Edge case stories** — Generate 3-5 negative / edge case user stories
- **Self-review** — After generation, review each story against INVEST and flag any issues
- **Epic summary** — Provide an epic-level overview with success metrics and timeline

## Reference Files

For detailed patterns, templates, and examples, consult:

- **`references/story-patterns.md`** — Complete examples across domains (e-commerce, SaaS, API, bug fix, NFR), Job Story alternative format, and Epic template
- **`references/invest-checklist.md`** — Detailed INVEST validation guide with common anti-patterns and remediation strategies
