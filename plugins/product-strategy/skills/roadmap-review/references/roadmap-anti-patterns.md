# Roadmap Anti-Patterns and Remediation

Detailed reference for auditing existing product roadmaps. Loaded on demand when a review needs the full anti-pattern catalog, scoring rubric, format-conversion guidance, review dimensions, or output templates.

A healthy roadmap communicates **intent** (what outcomes the team is chasing and why) rather than a **manifest** (a list of features and dates). Most roadmap defects trace back to a single root cause: the roadmap describes *outputs* instead of *outcomes*. The anti-patterns below are the recurring shapes that root cause takes.

## 1. Roadmap Anti-Pattern Catalog

Each anti-pattern lists a description, a bad example, why it harms the team, the fixed version, and a severity. Severity guides triage:

- **Critical** — the roadmap cannot function as a strategic artifact until this is fixed. Misleads stakeholders or commits the team to the wrong work.
- **Warning** — meaningfully degrades the roadmap; fix before the next planning cycle.
- **Info** — a quality or polish gap; worth noting but not blocking.

### 1.1 Feature Factory

**Description:** The roadmap is a long enumeration of features with no strategic rationale connecting them. It reads like a backlog that was promoted to a roadmap by changing the title.

**Bad example:**
> Q1: Dark mode, CSV export, SSO login, bulk delete, new dashboard widget, API rate limiting, profile avatars, Slack notifications, two-factor auth.

**Why it's harmful:** Stakeholders cannot tell which features matter or why. Engineering cannot make trade-offs because nothing states the goal each feature serves. The roadmap becomes a promise-tracking device, so any cut reads as a broken promise rather than a re-prioritization. Teams ship features nobody adopts because output, not outcome, is the unit of progress.

**Fix (good version):**
> **Theme: Reduce time-to-first-value for new teams (Now).** New workspaces take 4+ days to reach an "aha" moment; we want under 1 day. Candidate work: guided onboarding, sample data import (CSV), Slack notifications to pull teams back in. We will measure activation rate at day 1.

Group features under outcome-oriented themes. Each feature becomes a *candidate solution* to a stated problem, not a commitment.

**Severity: Critical**

### 1.2 Date-Driven

**Description:** Rigid calendar commitments ("ships March 15") attached to items whose scope and discovery are still uncertain. Precision of dates exceeds precision of knowledge.

**Bad example:**
> Mobile app: April 3. Payments v2: May 19. AI assistant: June 30.

**Why it's harmful:** False precision creates false accountability. When discovery reveals the real shape of the work, the team either misses the date (eroding trust) or ships something worse to hit it (eroding quality). Dates also crowd out learning — the roadmap stops being a hypothesis and becomes a contract.

**Fix (good version):** Use time *horizons* with decreasing certainty (Now / Next / Later), or coarse buckets ("this quarter" for committed Now items only). Reserve hard dates for genuine external constraints (regulatory deadline, contractual launch, conference). State the constraint explicitly when a date is real.

**Severity: Warning** (Critical when dates are presented to customers as firm commitments)

### 1.3 Everything-is-Now

**Description:** No prioritization is visible. Every item is implicitly urgent; the Now column holds most of the roadmap.

**Bad example:**
> Now: [17 items]. Next: [2 items]. Later: (empty)

**Why it's harmful:** A priority that applies to everything applies to nothing. Teams thrash between items, finish few, and context-switch constantly. Stakeholders cannot trust the roadmap because "Now" clearly cannot all happen now. It signals an unwillingness to make hard choices.

**Fix (good version):** Constrain Now to what the team can realistically pursue in the current cycle (see *Overcommitted Now*). Force-rank. Move everything that is not actively staffed to Next or Later. A good Now is small enough that the team could recite it from memory.

**Severity: Critical**

### 1.4 Empty Later

**Description:** The Later (or long-term) section is blank, filled with vague placeholders, or used as a dumping ground for everything anyone ever mentioned.

**Bad example:**
> Later: "Misc improvements", "Tech debt", "Other ideas", "TBD".

**Why it's harmful:** Later is where strategic direction lives — it shows where the product is heading once current bets pay off. An empty Later signals no long-term vision; a dumping-ground Later signals no curation. Either way stakeholders cannot see the trajectory, and the team has no north star to align Now against.

**Fix (good version):** Populate Later with *directional themes* tied to strategy, expressed as problems/opportunities rather than features ("Expand from single-team to org-wide deployments", "Move upmarket to enterprise security needs"). It is fine for Later to be uncertain — it should not be empty or incoherent.

**Severity: Warning**

### 1.5 Solution-First

**Description:** Items describe *how* (the chosen solution) without stating *what problem* it solves or *what value* it creates.

**Bad example:**
> Build a Kafka pipeline. Add a recommendation carousel. Migrate to GraphQL.

**Why it's harmful:** Locking the solution before the problem prevents better solutions from surfacing and makes it impossible to know when the item is "done" in any meaningful sense. It also hides whether the work is worth doing at all — a solution with no stated problem cannot be prioritized or cut on merit.

**Fix (good version):** Lead with the problem and value; treat the named solution as one option.
> **Problem:** Users abandon checkout because recommendations feel irrelevant (28% drop-off). **Outcome:** Lift attach rate 10%. **Possible approach:** recommendation carousel (to be validated against alternatives).

**Severity: Warning**

### 1.6 Missing Trade-offs

**Description:** The roadmap shows what's in but never what was deliberately left out, or why one bet won over another.

**Bad example:** A roadmap with three populated columns and no note anywhere about what was deprioritized.

**Why it's harmful:** Trade-offs are the actual strategy. Without them, stakeholders re-litigate settled decisions ("why aren't we doing X?") in every review, and the team loses the rationale that justified the focus. Invisible trade-offs also let pet projects creep back in, since nobody recorded why they were cut.

**Fix (good version):** Add a short "Not now, and why" or "Explicit non-goals" section. Name the most-requested or most-tempting items that were cut and give the one-line reason (capacity, strategic fit, sequencing, evidence).

**Severity: Warning**

### 1.7 No OKR Linkage

**Description:** Roadmap items float free with no connection to company or product objectives / key results.

**Bad example:** A roadmap that never references any goal, metric, or objective — items justified only by "we should build this".

**Why it's harmful:** Without linkage you cannot tell whether the roadmap will move the needle on anything the business cares about. Work gets justified by opinion or seniority rather than contribution to objectives. At review time there is no way to assess whether the roadmap is *right*, only whether it is *busy*.

**Fix (good version):** Annotate every theme with the objective and key result it advances ("→ O2: Activation, KR2.1: D1 activation 25%→40%"). If an item maps to no objective, that is itself a finding (see *Scope Creep Signal* / *Pet Project*). Maintain a Theme ↔ OKR alignment matrix (template below).

**Severity: Critical**

### 1.8 Scope Creep Signal

**Description:** Themes or items appear that do not connect to any stated goal, strategic pillar, or objective — work that crept in without a home.

**Bad example:** A strategy focused on enterprise activation, with a roadmap theme "Consumer referral program" that maps to none of the stated pillars.

**Why it's harmful:** Orphaned work dilutes focus and consumes capacity that the stated strategy needs. It often indicates strategy drift (the real strategy changed but the document didn't) or unmanaged stakeholder pressure. Left unflagged, it normalizes adding work without justification.

**Fix (good version):** For each orphaned item, force a decision: (a) tie it to an existing/new objective with explicit rationale, (b) move it to Later as an exploratory bet, or (c) cut it. Surface every orphan as a review finding rather than silently leaving it.

**Severity: Warning** (Critical when the orphan is large enough to threaten committed work)

### 1.9 Overcommitted Now

**Description:** The Now column contains more work than the team's known capacity can deliver in the cycle.

**Bad example:** A 4-engineer team with 9 substantial initiatives in Now, several requiring the same two specialists.

**Why it's harmful:** Guarantees missed expectations and forces silent de-scoping that nobody planned. It hides the real constraint (capacity) and pushes the team into permanent firefighting. Stakeholders calibrate on the stated plan, then lose trust when reality diverges.

**Fix (good version):** Right-size Now against actual capacity, accounting for support load, on-call, holidays, and dependency contention. If everything in Now is genuinely required, that is a staffing or scope conversation to escalate — not something to paper over. State the capacity assumption on the roadmap.

**Severity: Critical**

### 1.10 Wishful Later

**Description:** Critical, time-sensitive, or foundational items are parked in Later — often to avoid a hard or unglamorous problem now.

**Bad example:** "Authentication hardening" and "data migration off the deprecated DB" sitting in Later while net-new features fill Now, despite a known end-of-life date for the old DB.

**Why it's harmful:** This is avoidance disguised as sequencing. The deferred work usually blocks other items or carries a deadline that Later-placement ignores, so the team pays a larger cost when it can no longer be postponed. It also misleads stakeholders about real risk.

**Fix (good version):** Pull genuinely-critical or deadline-bound items into Now even when they are unappealing. Distinguish "deferred because lower value" (legitimate Later) from "deferred because hard/unpleasant" (a smell). Make the cost of delay explicit for anything foundational.

**Severity: Critical**

### 1.11 Pet Project

**Description:** Items present primarily because a single influential stakeholder wants them, without strategic alignment or evidence.

**Bad example:** "Redesign the admin settings page" prioritized in Now because an executive dislikes its look, while higher-impact activation work waits.

**Why it's harmful:** Pet projects displace evidence-based priorities and signal that influence beats strategy — which corrodes prioritization discipline across the team. They are hard to cut later because the sponsor is invested, so they tend to persist past their justification.

**Fix (good version):** Subject every item to the same bar: which objective does it serve and what evidence supports it? If a sponsor-driven item clears the bar, keep it on merit and record the rationale. If not, surface it as a finding and route it through the same trade-off discussion as everything else.

**Severity: Warning**

### 1.12 Tech-Only Roadmap

**Description:** Every item is framed as a technical task with no user or business value stated. Common on platform/infra roadmaps but the defect is the missing *why*, not the technical nature.

**Bad example:**
> Upgrade to Node 22. Refactor auth module. Introduce a service mesh. Shard the primary database.

**Why it's harmful:** Without articulated value, technical work cannot be prioritized against product work and is the first thing cut under pressure — even when it is load-bearing. Stakeholders see cost with no benefit. Engineers lose the connection between their work and outcomes, which hurts decision quality at the edges.

**Fix (good version):** State the user/business value or risk each technical item addresses.
> **Shard the primary DB** → enables onboarding enterprise accounts >100k users (blocks O1: move upmarket); current ceiling causes p99 latency breaches at peak. Risk if deferred: churn of two pipeline accounts.

**Severity: Warning** (Critical when load-bearing technical work is invisible to decision-makers who are cutting it)

### 1.13 Catalog Summary Table

| Pattern | Example (bad) | Severity | Fix (in one line) |
|---|---|---|---|
| Feature Factory | "Q1: dark mode, CSV export, SSO, bulk delete…" | Critical | Group under outcome themes; features become candidate solutions |
| Date-Driven | "Payments v2: May 19" with scope unknown | Warning | Use Now/Next/Later horizons; reserve dates for real external constraints |
| Everything-is-Now | 17 items in Now, 2 in Next | Critical | Force-rank; constrain Now to current capacity |
| Empty Later | "Later: misc, tech debt, TBD" | Warning | Populate with directional, strategy-linked themes |
| Solution-First | "Build a Kafka pipeline" | Warning | Lead with problem + value; solution is one option |
| Missing Trade-offs | Three full columns, nothing cut named | Warning | Add an explicit "Not now, and why" section |
| No OKR Linkage | Items with no goal/metric reference | Critical | Annotate each theme with objective + key result |
| Scope Creep Signal | Theme tied to no stated pillar | Warning | Tie to an objective, defer, or cut — and flag it |
| Overcommitted Now | 9 initiatives, 4 engineers | Critical | Right-size to real capacity; escalate if all required |
| Wishful Later | EOL DB migration parked in Later | Critical | Pull deadline/foundational work into Now |
| Pet Project | Exec-driven redesign over activation work | Warning | Hold to the same objective + evidence bar as all items |
| Tech-Only Roadmap | "Upgrade Node, refactor auth, add mesh" | Warning | State user/business value or risk per item |

## 2. Roadmap Scoring Rubric

Score the roadmap on a 1–10 scale. Anchor to the bands below; pick the band whose description best matches the *dominant* character of the roadmap, then adjust ±1 within the band for secondary factors.

| Score | Band | Characteristics |
|---|---|---|
| **9–10** | Exemplary | Organized by value themes, each tied to a clear outcome and metric. Well-balanced Now/Next/Later with Now sized to capacity. Explicit OKR linkage on every theme. Trade-offs and non-goals stated. Reads as strategy, not a task list. |
| **7–8** | Good | Mostly outcome-structured with clear themes; minor issues — a few solution-first items, partial OKR linkage, or a slightly thin Later. Direction is legible; gaps are polish-level. |
| **5–6** | Needs Work | A mix of themes and bare features. Rationale present but weak or inconsistent. Prioritization exists but Now may be overcommitted. OKR linkage sparse. Stakeholders can follow it but must ask why for many items. |
| **3–4** | Poor | Mostly feature lists with little strategic framing. Little or no prioritization rationale, trade-offs, or goal linkage. Reads as a backlog with section headers. |
| **1–2** | Fundamental | A raw backlog, ticket dump, or Gantt chart. No themes, no outcomes, no strategy visible. Cannot be used to make or defend prioritization decisions. |

**Scoring procedure:**
1. Tally anti-patterns by severity. Any single **Critical** anti-pattern caps the score at **6**; two or more Criticals cap it at **4**.
2. Set the base band from the rubric description that best fits.
3. Adjust within the band for the count of Warning/Info findings and the strength of OKR linkage and trade-off transparency.
4. Record the top three findings that most constrain the score so the author knows what would move it up a band.

## 3. Format Conversion Guide

Reviews frequently end with a recommendation to restructure. Use these step-by-step procedures.

### 3.1 Timeline / Gantt → Now-Next-Later

1. **Inventory** every item on the timeline with its current implied date.
2. **Strip dates**; replace with horizon intent — Now (committed, in progress this cycle), Next (likely soon, shape forming), Later (directional, uncertain).
3. **Assign by confidence, not by calendar.** High-confidence + actively staffed → Now. Plausible but undiscovered → Next. Strategic direction → Later.
4. **Re-express each item as an outcome** ("reduce checkout drop-off") rather than a deliverable ("checkout redesign").
5. **Size Now to capacity** (Section 1.9). Demote overflow to Next.
6. **Preserve real dates** as annotations only where an external constraint exists.

### 3.2 Feature List → Value Themes

1. **Cluster** features by the underlying user problem or business outcome they serve. Features that share a "so that…" belong together.
2. **Name each cluster** as an outcome theme ("Faster team onboarding", "Enterprise-grade security"), not a feature group ("Onboarding features").
3. **State the problem and target metric** for each theme.
4. **Demote individual features** to *candidate solutions* listed under the theme, explicitly provisional.
5. **Orphan check:** any feature that fits no theme is a *Scope Creep Signal* — flag it for tie/defer/cut.
6. **Order themes** by contribution to objectives, not by feature count.

### 3.3 Adding OKR Linkage to an Existing Roadmap

1. **List the active objectives and key results** for the period (from the strategy or OKR doc).
2. **For each theme/item, ask** "which key result does completing this move, and by how much?" Record the mapping.
3. **Annotate** each theme with `→ Objective / KR`.
4. **Find unlinked items** — these are findings (orphans or pet projects).
5. **Find uncovered objectives** — key results with no roadmap theme pointing at them. This is a *coverage gap*: the roadmap will not advance that objective.
6. **Build the alignment matrix** (template in Section 5.3) so coverage and orphans are visible at a glance.

### 3.4 General Rewrite Process

1. Run the full anti-pattern catalog against the source roadmap; record findings with severity.
2. Score it (Section 2) to set a baseline.
3. Convert structure (3.1 / 3.2) to value themes on Now-Next-Later.
4. Add outcomes and metrics to every theme.
5. Add OKR linkage (3.3) and surface coverage gaps.
6. Add a "Not now, and why" trade-off section.
7. Re-size Now to capacity.
8. Re-score and report the delta with the specific changes that moved it.

## 4. Review Dimensions

Assess every roadmap along these six dimensions. Rate each (e.g., Strong / Adequate / Weak) and cite specific evidence from the roadmap.

| Dimension | Question | What "Strong" looks like | Common failure |
|---|---|---|---|
| **Structure** | Is it organized by value themes? | Outcome themes on Now/Next/Later horizons | Feature Factory, timeline/Gantt |
| **Value Articulation** | Does each item explain WHY? | Problem + outcome + metric per theme | Solution-First, Tech-Only |
| **Balance** | Appropriate distribution across Now/Next/Later? | Sized Now, populated Next, directional Later | Everything-is-Now, Empty Later |
| **Feasibility** | Is Now realistic given constraints? | Now ≤ capacity, dependencies accounted for | Overcommitted Now, Wishful Later |
| **Strategic Coverage** | Does it cover all strategic pillars? | Every pillar/objective has a theme; no orphans | No OKR Linkage, Scope Creep, coverage gaps |
| **Trade-off Transparency** | Is deprioritization explained? | Explicit non-goals with reasons | Missing Trade-offs, Pet Project |

When dimensions conflict (e.g., strong Structure but weak Strategic Coverage), report each independently — do not average them away. The weakest dimension usually points to the highest-value fix.

## 5. Review Output Templates

Use these to deliver review results consistently.

### 5.1 Summary Scorecard

```markdown
## Roadmap Review — [Roadmap name / date]

**Overall score: X/10** ([Band])

| Dimension | Rating | Note |
|---|---|---|
| Structure | Strong/Adequate/Weak | … |
| Value Articulation | … | … |
| Balance | … | … |
| Feasibility | … | … |
| Strategic Coverage | … | … |
| Trade-off Transparency | … | … |

**Anti-patterns found:** N Critical, N Warning, N Info

**Top 3 findings constraining the score:**
1. [Critical] … — fix: …
2. [Warning] … — fix: …
3. [Warning] … — fix: …

**What would move this up a band:** …
```

### 5.2 Per-Section Findings

```markdown
### Findings: [Now | Next | Later | <theme name>]

- **[Severity] [Anti-pattern name]** — <where it appears / quoted item>
  - Why it matters: <one line>
  - Recommended fix: <concrete action>
  - Rewritten example: <the item, fixed>
```

### 5.3 Alignment Matrix (Theme ↔ OKR)

```markdown
### Strategic Alignment Matrix

| Theme | Horizon | Objective | Key Result advanced | Coverage |
|---|---|---|---|---|
| Faster team onboarding | Now | O2 Activation | KR2.1 D1 activation 25→40% | ✓ |
| Enterprise security | Next | O1 Move upmarket | KR1.2 Land 3 enterprise logos | ✓ |
| Consumer referral program | Now | — | — | ⚠ ORPHAN |

**Coverage gaps (objectives with no theme):**
- O3 Retention — KR3.1 (D30 retention) has no roadmap theme. The roadmap will not advance this objective.

**Orphans (themes with no objective):**
- Consumer referral program — recommend tie/defer/cut.
```

### 5.4 Recommended Rewrite

```markdown
### Recommended Rewrite

**Before (excerpt):**
> <original items>

**After:**

#### Now — [Theme: outcome]  → [Objective / KR]
Problem: … | Target metric: … | Capacity assumption: …
- Candidate: …
- Candidate: …

#### Next — [Theme]  → [Objective / KR]
…

#### Later — [Directional theme]  → [Objective]
…

#### Not now, and why
- <tempting item> — deferred because <capacity / fit / sequencing / evidence>.

**Score delta:** X → Y. Changes that moved it: …
```

## 6. Quick Reference: Severity at a Glance

When triaging fast, these findings are almost always **Critical** and should lead the review: Feature Factory, Everything-is-Now, No OKR Linkage, Overcommitted Now, Wishful Later. These are almost always **Warning**: Date-Driven, Empty Later, Solution-First, Missing Trade-offs, Scope Creep Signal, Pet Project, Tech-Only Roadmap — each escalates to Critical when it directly threatens committed work or misleads external commitments. Start the report with Criticals, then Warnings, then Info, and always pair each finding with a concrete, rewritten fix.
