---
name: roadmap-review
description: >-
  Review and critique an existing product roadmap, flagging anti-patterns like
  feature lists instead of value themes, missing OKR linkage, and overloaded
  Now phase. Use when asked to review or audit a roadmap.
argument-hint: "<roadmap text/file> [+ OKRs for alignment check]"
---

# Roadmap Review

Critique an existing product roadmap and return a structured, severity-rated assessment with concrete fixes. No discovery interview — take the roadmap as direct input.

Match the output language to the user's input language.

## Inputs

- **Required:** the roadmap, in any format — Now-Next-Later, quarterly timeline, Gantt, themed board, or flat backlog.
- **Optional:** OKRs or strategic pillars for the alignment dimension (C). When absent, skip and note alignment was not assessed.
- **Optional:** known constraints (team size, deadlines, dependencies) for the feasibility check.

## Process

1. **Parse and classify.** Read end to end. Identify format (Now-Next-Later / Timeline / Mixed / Feature List) and list every distinct item or theme before judging.
2. **Run dimensions A–E.** Record findings with severity and the named item.
3. **Run alignment table** if OKRs supplied. Otherwise note: "OKR alignment not assessed — no OKRs supplied."
4. **Score** 1–10 using the rubric below.
5. **Prioritize recommendations** by impact — Criticals first.
6. **Offer a rewrite** only if the user asked, or the roadmap is a flat feature list where restructuring is the core recommendation.

**Done when**: all dimensions assessed, score justified, recommendations prioritized.

## Review Dimensions

For every finding, attach a severity: **Critical** (undermines purpose), **Warning** (weakens it), or **Minor** (polish). Cite the specific roadmap item by name.

### A. Format & Structure

- Organized by **value themes** or by individual features/tasks?
- Uses Now-Next-Later or equivalent strategic bucketing?
- Fixed date commitments ("Q3: ship X") — flag as anti-pattern; recommend horizons.
- When the roadmap is a feature list, state it plainly.

### B. Value Articulation

- Does each item explain **WHY** — the user or business value?
- Or only **WHAT** — a feature name with no outcome?
- Flag pure deliverables ("Notifications v2") with no value context.

### C. OKR Alignment (only if OKRs provided)

- Does every theme trace to at least one OKR?
- OKRs with no roadmap coverage?
- Roadmap items that support no OKR?
- Capture as a traceability table.

### D. Feasibility & Balance

- **Now realism** — achievable given constraints?
- **Now load** — too many concurrent items signals overcommitment
- **Later substance** — genuinely strategic, or a dumping ground?
- **Pillar coverage** — any strategic area getting zero attention?

### E. Anti-Pattern Detection

Scan for recurring failure modes. Consult `references/roadmap-anti-patterns.md` for the full catalog with detection signatures, severity, and remediation.

Key patterns: **Feature factory**, **Date-driven**, **Everything-is-Now**, **Empty Later**, **Missing trade-offs**, **Solution-first**, **Overcommitted Now**, **No OKR linkage**.

## Scoring Rubric

| Score | Meaning |
| ----- | ------- |
| 9–10  | Theme-driven, every theme traces to an OKR, balanced phases, explicit trade-offs |
| 7–8   | Mostly strategic; minor gaps in value articulation or balance |
| 5–6   | Mixed — some themes, some feature-listing; alignment partial |
| 3–4   | Largely a feature list or date-driven; weak strategic rationale |
| 1–2   | Backlog masquerading as a roadmap; no prioritization, value, or trade-offs |

## Output Format

```markdown
## Roadmap Review Summary

**Overall Score:** X/10
**Format:** Now-Next-Later / Timeline / Mixed / Feature List
**Critical Issues:** N
**Improvement Opportunities:** N

## Detailed Findings

### Structure
- [Severity] Finding referencing a named item

### Now Phase
- [Severity] Findings about current commitments

### Next Phase
- [Severity] Findings

### Later Phase
- [Severity] Findings

### Alignment
| Theme | Linked OKR | Issue |
| ----- | ---------- | ----- |
| ...   | ...        | ...   |

## Recommendations
1. [Highest-impact change]
2. ...
```

## Self-Review

- [ ] **Format classified** explicitly
- [ ] **Every finding names** the specific roadmap item with severity
- [ ] **Dimensions A, B, D, E applied**; C applied iff OKRs given
- [ ] **Score consistent** with findings
- [ ] **Recommendations prioritized** by impact, stating the change not just the problem
- [ ] **No unsolicited rewrite** unless warranted by a feature-list roadmap

**Done when**: every check passes.

## Reference Files

- **`references/roadmap-anti-patterns.md`** — Full anti-pattern catalog (12 patterns with examples, severity, remediation), scoring rubric, format conversion guide (timeline→NNL, feature list→themes), review output templates, and alignment matrix template.
