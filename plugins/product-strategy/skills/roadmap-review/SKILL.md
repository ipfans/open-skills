---
name: roadmap-review
description: >-
  Review and critique an existing product roadmap, flagging anti-patterns like
  feature lists instead of value themes, missing OKR linkage, and overloaded
  Now phase. Use when asked to review or audit a roadmap.
argument-hint: "<roadmap text/file> [+ OKRs for alignment check]"
---

# Roadmap Review

Critique an existing product roadmap and return a structured, severity-rated assessment. This skill takes a roadmap as direct input — no discovery interview. Reviewing means diagnosing what is weak and prescribing concrete fixes, not rewriting unless asked.

## When to Use

- Auditing a roadmap before a leadership or stakeholder review
- Checking whether a roadmap traces to OKRs or strategic pillars
- Diagnosing why a roadmap feels like a backlog rather than a strategy
- Pressure-testing a Now-Next-Later board for overcommitment or scope creep

## Inputs

- **Required:** the roadmap, in any format — Now-Next-Later, quarterly timeline, Gantt, themed board, or a flat backlog list.
- **Optional:** OKRs or strategic pillars. When provided, run the alignment check (dimension C). When absent, skip it and note that alignment was not assessed.
- **Optional:** known constraints (team size, deadlines, dependencies). Use them to ground the feasibility check; otherwise reason from what the roadmap implies.

Detect the language of the roadmap and write the review in that same language. Support English and Chinese output; match the user's input. Keep section headers and the scoring scaffold consistent regardless of language.

## Review Dimensions

Assess the roadmap against five dimensions. For every finding, attach a severity: **Critical** (undermines the roadmap's purpose), **Warning** (weakens it), or **Minor** (polish). Cite the specific roadmap item by name so the finding is actionable.

### A. Format & Structure

- Is the roadmap organized by **value themes** or by **individual features/tasks**? Themes group work around an outcome; feature lists enumerate deliverables.
- Does it use **Now-Next-Later** or an equivalent strategic bucketing (horizons, confidence bands)?
- If it uses **fixed date commitments** (e.g., "Q3: ship X"), flag as a potential anti-pattern and recommend Now-Next-Later, which communicates sequence and confidence without over-promising dates.
- When the roadmap is a feature list, state it plainly: *"This roadmap lists features instead of value themes."*

### B. Value Articulation

- Does each item or theme explain **WHY** — the user or business value it creates?
- Or does it only state **WHAT** — a feature name with no outcome attached?
- Flag any item that is a pure deliverable ("Notifications v2") with no value context ("...so users act on time-sensitive events without re-checking the app").

### C. OKR Alignment (only if OKRs provided)

- Does every roadmap theme trace to **at least one OKR**?
- Are there **OKRs with no roadmap coverage** — objectives the roadmap silently fails to serve?
- Are there **roadmap items that support no OKR** — a scope-creep signal worth questioning?
- Capture this as a traceability table (see Output). One row per theme; flag orphans on both sides.

### D. Feasibility & Balance

- **Now phase realism:** Is the committed work achievable given stated or implied constraints?
- **Now phase load:** Too many concurrent items signals overcommitment and a team spread thin.
- **Later phase substance:** Is Later genuinely strategic, or a dumping ground for everything deferred?
- **Pillar coverage:** Is any strategic pillar or product area getting **zero** roadmap attention? Silence on a stated priority is itself a finding.

### E. Anti-Pattern Detection

Scan for these recurring failure modes (detailed signatures and remedies in `references/roadmap-anti-patterns.md`):

- **Feature factory** — a long list of features with no strategic rationale connecting them.
- **Date-driven** — rigid timeline commitments presented as certainties, with no flexibility for learning.
- **Everything-is-Now** — no prioritization; every item is urgent, so nothing is.
- **Empty Later** — the Later section is blank or vague, exposing a lack of long-range vision.
- **Missing trade-offs** — no statement of what was deprioritized and why; a roadmap is as much about what is excluded.
- **Solution-first** — items name a solution without ever stating the problem it solves.

## Process

1. **Parse and classify.** Read the roadmap end to end. Identify its current format (Now-Next-Later / Timeline / Mixed / Feature List) and list every distinct item or theme before judging anything.
2. **Run each dimension A–E.** Record findings with severity and the named item. Do not invent issues to pad the review; an item with no problem needs no finding.
3. **Run the alignment table** if OKRs were supplied. Otherwise note alignment was not assessed and why.
4. **Score.** Assign an overall 1–10 using the rubric below. The score must be consistent with the findings — a roadmap with two Critical findings cannot score 8.
5. **Prioritize recommendations.** Order fixes by impact: Critical findings first, then Warnings. Each recommendation states the change, not just the problem.
6. **Offer a rewrite** only if the user asked for one, or the roadmap is a flat feature list where a restructure is the core recommendation. Otherwise, end after recommendations.

## Scoring Rubric

| Score | Meaning |
| ----- | ------- |
| 9–10  | Theme-driven, every theme traces to an OKR, balanced phases, explicit trade-offs |
| 7–8   | Mostly strategic; minor gaps in value articulation or balance |
| 5–6   | Mixed — some themes, some feature-listing; alignment partial; one structural weakness |
| 3–4   | Largely a feature list or date-driven plan; weak or absent strategic rationale |
| 1–2   | Backlog masquerading as a roadmap; no prioritization, value, or trade-offs |

## Output Format

Produce the review in this structure. Keep findings terse and item-specific.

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

## Suggested Rewrite (only if requested)
[Restructured roadmap in proper Now-Next-Later format, themes with WHY, trade-offs noted]
```

When OKRs were not provided, replace the Alignment table with a single line: *"OKR alignment not assessed — no OKRs supplied."*

## Review Checklist

Before delivering, verify:

- [ ] Format classified explicitly (Now-Next-Later / Timeline / Mixed / Feature List)
- [ ] Every finding carries a severity and names the specific roadmap item
- [ ] Each of dimensions A, B, D, E was applied; C applied iff OKRs were given
- [ ] Overall score is consistent with the count and severity of findings
- [ ] Recommendations are prioritized by impact and state the change, not just the problem
- [ ] No rewrite was produced unless requested or warranted by a feature-list roadmap
- [ ] Output language matches the input language

## Reference Files

- **`references/roadmap-anti-patterns.md`** — Full catalog of roadmap anti-patterns with detection signatures, why each is harmful, and the remediation for each, plus before/after examples and a worked sample review.
