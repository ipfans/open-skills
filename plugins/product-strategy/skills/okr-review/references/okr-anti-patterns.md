# OKR Anti-Patterns, Scoring, and Remediation

A reference catalog for reviewing and auditing existing OKRs. Use it to name what is wrong, judge how severe it is, and rewrite it into something that measures an outcome instead of tracking activity.

## How to use this reference

When reviewing a set of OKRs, work in three passes:

1. **Per-Objective** — Is the Objective inspiring, directional, and focused?
2. **Per-KR** — Does each Key Result measure an outcome with a baseline, a target, and a credible path?
3. **Cross-OKR** — Do the OKRs conflict, overlap, leave gaps, or fail to ladder up to strategy?

Tag every finding with a severity so the author knows what to fix first:

- **Critical** — Breaks the OKR's purpose. The KR cannot tell you whether you succeeded, or the Objective points nowhere. Fix before the cycle starts.
- **Warning** — Weakens the OKR. It will still function but invites gaming, drift, or false confidence. Fix this cycle if possible.
- **Info** — A refinement. Worth noting, low risk if left alone.

---

## 1. OKR Anti-Pattern Catalog

The core distinction underneath nearly every anti-pattern: **an Objective is a destination, a Key Result is evidence you arrived, and a task is a step you might take to get there.** Tasks belong on a roadmap, not in a KR. Most bad OKRs are roadmaps wearing OKR clothing.

| # | Pattern | Bad Example | Severity | Fix (Good Version) |
|---|---------|-------------|----------|--------------------|
| 1 | **Task-as-KR** — the KR is a deliverable that is either done or not, with no outcome behind it | "Launch the new homepage" | Critical | Measure the outcome the launch is *for*: "Increase homepage visitor-to-signup conversion from 3.1% to 5.0%" |
| 2 | **Vanity Metric** — a number that rises easily but carries no business meaning | "Increase total page views to 1M/month" | Warning | Tie to value: "Increase pages-per-engaged-session from 2.4 to 3.5 and signup rate from 3% to 4%" |
| 3 | **Binary KR** — a yes/no with no measurement scale, so partial progress is invisible | "Ship the mobile app" | Critical | Add a graded outcome: "Reach 10,000 monthly active mobile users and a 4.3+ store rating within the quarter" |
| 4 | **Sandbagged KR** — the target is already nearly met, so it demands no stretch | "Maintain 99.9% uptime" when you are already at 99.95% | Warning | Set a real stretch above current state, or reframe as a harder reliability goal: "Cut customer-impacting incidents from 7/quarter to 2" |
| 5 | **Kitchen-Sink Objective** — one Objective tries to cover everything, so nothing is prioritized | "Improve product, grow revenue, delight customers, and reduce costs" | Critical | Split into focused Objectives, each with a single theme; pick the 1-3 that matter most this cycle |
| 6 | **Vague Objective** — not inspiring, not directional, gives no sense of where you are going | "Improve things" / "Do better on quality" | Critical | Make it a memorable destination: "Make onboarding so smooth that new users reach value on day one" |
| 7 | **Too Many KRs** — 6+ KRs under one Objective dilute focus and hide what matters | An Objective with 8 KRs | Warning | Reduce to 2-4 KRs that, if all hit, *prove* the Objective is met; demote the rest to tasks |
| 8 | **Too Few KRs** — a single KR can't triangulate success and invites gaming that one number | One Objective, one KR | Warning | Add 2-3 complementary KRs (often a mix of leading and lagging, plus a counter-balance) |
| 9 | **Conflicting KRs** — KRs that pull against each other so winning one loses another | "Cut support response time to <1h" *and* "Reduce support headcount by 30%" with no efficiency lever | Warning | Reconcile with an explicit trade-off, or add the missing enabler: "Cut response time to <1h *via* deflection: raise self-serve resolution from 20% to 45%" |
| 10 | **Missing Baseline** — a target with no current value, so you can't tell if it's a stretch or a gimme | "Get NPS to 50" (current NPS unknown) | Warning | State the baseline: "Raise NPS from 32 to 45"; if the baseline is unknown, the first KR is to establish it |
| 11 | **Aspirational Inflation** — every KR is a 10x moonshot with no credible path, so the team disengages | "Grow revenue 1000% in one quarter" across every KR | Warning | Reserve moonshots for 1 KR with a real hypothesis; make the rest ambitious-but-achievable (~70% confidence) |
| 12 | **Activity Metric** — counts effort or motion rather than the result of that effort | "Hold 5 customer meetings" / "Publish 12 blog posts" | Critical | Measure what the activity should produce: "Convert 3 enterprise pilots to paid contracts" / "Grow organic blog-attributed signups from 80 to 200/month" |
| 13 | **Unmeasurable KR** — names a real outcome but no method to measure it, so it can't be scored | "Improve developer happiness" | Critical | Define the instrument: "Raise the quarterly developer-experience survey score from 6.2 to 7.5 (n>=40 responses)" |
| 14 | **Copy-Paste OKR** — the same OKR recycled every cycle, signaling no learning or re-prioritization | Identical "Improve performance" Objective for four quarters running | Warning | Either retire it (it's now BAU — track on a health dashboard) or sharpen it with a fresh, higher target and new KRs |
| 15 | **Orphan Objective** — an Objective with no visible line to the team or company strategy | A platform team's "Adopt GraphQL" with no stated business reason | Warning | Connect to strategy or kill it: "Cut median client integration time from 3 weeks to 5 days (enables the partner-growth strategy)" |
| 16 | **Feature-Driven Objective** — the Objective *is* the output, framing shipping as the goal | "Build the recommendations engine" | Critical | Frame the outcome the feature serves: "Make discovery effortless — lift items-found-per-session and add-to-cart rate from recommended items" |
| 17 | **Set-and-Forget** — OKRs written once, never checked in on, scored only at the end (bonus pattern) | No mid-cycle reviews; first look at progress is week 12 | Warning | Schedule weekly/biweekly check-ins with a confidence score (e.g., 0.0-1.0) per KR |
| 18 | **Bottom-of-Funnel-Only** — only lagging outcomes, nothing leading you can act on early (bonus pattern) | "Grow ARR by $2M" as the sole KR | Info | Pair the lagging KR with leading indicators you can influence weekly (qualified pipeline, activation rate, trial-to-paid) |

### Notes on the trickier patterns

- **Task-as-KR vs Activity Metric** — both are about doing rather than achieving. Task-as-KR is a single binary deliverable ("Launch X"); Activity Metric is a *count* of recurring effort ("Hold 5 meetings"). The fix for both is the "So What?" test (§4).
- **Vanity vs Unmeasurable** — a vanity metric is precisely measurable but meaningless; an unmeasurable KR is meaningful but has no instrument. Opposite failures, different fixes: vanity needs a *better metric*, unmeasurable needs a *measurement method*.
- **Sandbagged vs Aspirational Inflation** — the two ends of the calibration spectrum. Healthy stretch KRs sit around 70% expected attainment: hard enough to require new approaches, plausible enough to motivate. Sandbagged sits near 100% expected; inflated sits near 0%.
- **Conflicting KRs are not always bad** — a deliberate counter-balance KR (a "guardrail") is healthy: pairing "increase shipping velocity" with "keep change-failure rate below 15%" protects against winning one metric by wrecking another. The anti-pattern is *unacknowledged* conflict with no resolution.

---

## 2. OKR Scoring Rubric (1-10)

Score the OKR set as written — judge quality of construction, not whether the targets were ultimately hit. A well-constructed OKR can still be missed; a badly constructed one can be "hit" and mean nothing.

| Band | Score | What it looks like |
|------|-------|--------------------|
| **Exemplary** | 9-10 | Objectives are inspiring, qualitative, and directional. Every KR measures an outcome, has a baseline and a target, and triangulates the Objective. Clear line to strategy. Calibrated stretch (~70%). Includes guardrails where trade-offs exist. |
| **Good** | 7-8 | Mostly well-formed. Objectives are clear; KRs are outcome-oriented with targets. Minor issues: a missing baseline or two, one KR slightly task-like, or one Objective with a borderline-high KR count. Easily fixed. |
| **Needs Work** | 5-6 | Several anti-patterns present. Some KRs are tasks or activity counts; at least one Objective is vague or kitchen-sink. Baselines inconsistent. The set still gestures at the right outcomes but needs real rewriting. |
| **Poor** | 3-4 | Mostly tasks disguised as KRs. Objectives are vague or feature-driven. Few or no baselines. Little connection to strategy. You could "complete" most KRs without moving any business outcome. |
| **Fundamental Issues** | 1-2 | No outcome orientation at all — a roadmap relabeled as OKRs. No measurement, no targets, or targets with no meaning. Objectives describe outputs. Start over rather than patch. |

**Scoring procedure:**

1. Start at 10.
2. Subtract for each finding by severity: Critical −2 to −3, Warning −1, Info −0.5. (Cap the deduction for repeated instances of the same pattern — three task-as-KRs is one structural problem, not three independent ones.)
3. Sanity-check against the band descriptions; adjust to the band that best matches the *overall character* of the set.
4. Report the score with the top 3 findings driving it and the single highest-leverage fix.

---

## 3. Common Review Findings by Team Type

Different functions fail in characteristic ways. Knowing the team's bias helps you predict the anti-pattern before you read the OKR.

| Team type | Characteristic bias | Typical anti-patterns | What to push for |
|-----------|--------------------|-----------------------|------------------|
| **Engineering / Platform** | Output- and delivery-oriented; thinks in shipped artifacts | Task-as-KR (#1), Feature-Driven Objective (#16), Orphan Objective (#15) — "migrate to X", "ship Y", "refactor Z" | Connect work to a user or business outcome (latency the user feels, integration time saved, incident reduction). Ask "who is better off when this ships, and by how much?" |
| **Sales** | Results-driven but reports only lagging numbers | Bottom-of-Funnel-Only (#18), Sandbagged KR (#4 — quota-anchored targets), Vanity Metric (#2 — activity counts like "calls made") | Add leading indicators (qualified pipeline coverage, conversion rate by stage). Stretch beyond the comfortable quota number. Distinguish pipeline activity from won outcomes. |
| **Product** | Roadmap-anchored; equates shipping with success | Feature-Driven Objective (#16), Task-as-KR (#1), Binary KR (#3 — "release feature") | Reframe every "build/ship" KR as the adoption, retention, or activation outcome it is meant to drive. A feature that ships and isn't used is a failed KR. |
| **Marketing** | Funnel-volume oriented | Vanity Metric (#2 — impressions, followers, traffic), Activity Metric (#12 — "publish N posts") | Anchor to qualified outcomes (attributed signups, CAC, MQL→SQL rate). Volume only counts if it converts. |
| **Leadership / Exec** | Wants to capture the whole strategy in one place | Kitchen-Sink Objective (#5), Aspirational Inflation (#11), Vague Objective (#6) | Force prioritization to 3-5 company Objectives. Make stretch credible with at least one path per Objective. Vague inspiration is fine for the Objective *only if* the KRs underneath are razor-sharp. |
| **Support / Success** | Operationally focused; measures volume handled | Activity Metric (#12 — tickets closed), Conflicting KRs (#9 — speed vs cost) | Measure customer outcomes (resolution rate, CSAT, retention of supported accounts), not just throughput. Surface speed/cost trade-offs explicitly with a guardrail. |

---

## 4. Remediation Strategies

### The "So What?" test — converting tasks to outcomes

For any KR that describes doing something, ask **"So what? If we do this perfectly, what changes for a user or the business?"** Keep asking until you reach a number someone outside the team would care about. That number is the real KR; the original task moves to the roadmap.

```
KR (task):       "Launch the referral program"
So what?         More users invite friends.
So what?         We acquire users more cheaply.
KR (outcome):    "Drive 1,500 referral-sourced signups and cut blended CAC from $42 to $32"
```

### The "How Would We Know?" test — fixing measurability

For any KR that names an outcome but can't be scored, ask **"At the end of the cycle, exactly what data would tell us we hit this, and where does it come from?"** If the answer is "we'd just feel it" or "we don't have that data," you have one of two fixes:

- Name the instrument and the threshold ("the Q-end DX survey, score ≥ 7.5, n ≥ 40").
- If no instrument exists, the *first* KR becomes establishing the measurement, and the outcome KR moves to next cycle.

### Rewriting guide — 5 steps to fix a bad KR

1. **Identify the anti-pattern.** Name it from the catalog so the fix is targeted, not vibes.
2. **Find the intended outcome.** Run "So What?" until you hit a business- or user-meaningful change.
3. **Choose a metric for that outcome.** Prefer one that is already instrumented, hard to game, and moves on the cycle's timescale. Add a guardrail metric if winning it could cause harm.
4. **Set baseline → target.** State today's value and the target. Calibrate to ~70% expected attainment for stretch KRs; be honest if it's a committed (must-hit) KR instead.
5. **Verify measurability and independence.** Confirm you can score it from a known data source, and that hitting it doesn't depend on a sibling KR also being hit.

### When to merge vs split Objectives

**Split an Objective when:**
- It contains multiple unrelated themes (Kitchen-Sink, #5) — each theme deserves its own destination.
- Its KRs naturally cluster into two groups that don't reinforce each other.
- Different owners are accountable for different KRs under it.
- The KR count crept past ~4-5 because the Objective is secretly two goals.

**Merge Objectives when:**
- Two Objectives chase the same outcome from different angles and share KRs.
- One Objective is so narrow it has a single KR (Too Few, #8) and that KR fits naturally under a broader sibling.
- The set has more than ~5 Objectives at one level — focus is lost; consolidate the overlapping ones.

**Rule of thumb:** a team carries **3-5 Objectives**, each with **2-4 Key Results**. More than that is a prioritization failure, not an ambition signal.

---

## 5. Review Checklist Template

Work top-down: Objectives first, then each KR, then the set as a whole. Mark each item ✅ pass / ⚠️ warning / ❌ critical.

### Per-Objective checks

- [ ] **Directional** — describes a destination or change of state, not a task or feature (not #16, #1)
- [ ] **Inspiring & memorable** — a person could repeat it from memory and feel it matters (not #6)
- [ ] **Focused** — covers a single theme, not a bundle of everything (not #5)
- [ ] **Qualitative** — the Objective itself is words, not a number (the numbers live in the KRs)
- [ ] **Strategically anchored** — there is a visible line to a higher-level or company goal (not #15)
- [ ] **Time-bound** — scoped to a clear cycle (quarter/cycle), not open-ended
- [ ] **Fresh** — not a verbatim copy of a prior cycle with no change (not #14)

### Per-KR checks

- [ ] **Outcome, not output** — measures a result, not a deliverable or an activity count (not #1, #12)
- [ ] **Graded, not binary** — has a scale so partial progress is visible (not #3)
- [ ] **Has a baseline** — current value is stated (or establishing it is the KR) (not #10)
- [ ] **Has a target** — a specific number to reach, with a direction (from X to Y)
- [ ] **Measurable** — a named data source and method can score it at cycle end (not #13)
- [ ] **Meaningful** — moving it actually matters to users or the business (not #2)
- [ ] **Calibrated** — stretch KRs sit near ~70% expected attainment; committed KRs are labeled as such (not #4, #11)
- [ ] **Hard to game** — can't be hit in a way that betrays the Objective's intent
- [ ] **Independent** — hitting it doesn't strictly depend on a sibling KR also being hit

### Cross-OKR checks

- [ ] **Count discipline** — 3-5 Objectives, each with 2-4 KRs (not #7, #8)
- [ ] **No unacknowledged conflicts** — KRs don't silently pull against each other; deliberate trade-offs are stated with a guardrail (not #9)
- [ ] **Leading + lagging balance** — the set isn't all bottom-of-funnel lagging metrics; there are leading indicators to act on early (not #18)
- [ ] **No gaps** — the KRs under each Objective, if all hit, genuinely *prove* the Objective is achieved (nothing essential left unmeasured)
- [ ] **No overlap** — two Objectives aren't secretly the same goal (candidate for merge)
- [ ] **Ownership clear** — every Objective and KR has a single accountable owner
- [ ] **BAU separated** — keep-the-lights-on metrics live on a health dashboard, not as OKRs (recurring "maintain X" → not #14)

### Output of the review

For each set reviewed, produce:

1. A **score (1-10)** with its band label (§2).
2. The **top 3 findings**, each with: pattern name, severity, the offending line, and the rewritten version.
3. The **single highest-leverage fix** — the one change that most improves the set.
4. A **rewritten draft** of any Critical-severity OKRs, applying the 5-step guide (§4).
