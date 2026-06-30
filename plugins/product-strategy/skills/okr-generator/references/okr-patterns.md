# OKR Patterns and Examples

Detailed patterns, worked examples, and anti-pattern fixes for generating outcome-oriented OKRs. Load this when the parent skill needs concrete reference material beyond the core process.

## 1. OKR Fundamentals

An OKR pairs **one Objective** with **2-5 Key Results**. The two halves do different jobs and must not be written the same way.

### The Objective

The Objective is the *destination* — where the team wants to be by the end of the period. It is:

- **Inspiring** — worth rallying behind; it should create some emotional pull, not read like a line item.
- **Qualitative** — no numbers. The Objective names the change in the world; the Key Results measure it.
- **Time-bound** — achievable within the period (usually a quarter).
- **Action-oriented** — starts from intent ("Become the fastest…", "Make onboarding effortless…"), not a passive state.

A simple test: if the Objective contains a metric, you have probably collapsed a Key Result into it. Pull the number down into the KRs.

### The Key Result

A Key Result is the *evidence* that the Objective was reached. It is:

- **Measurable** — a number moves, or it does not. No interpretation required.
- **Outcome-oriented** — it measures a change in user, business, or system behavior, not work performed.
- **Specific** — unambiguous about what is counted, for whom, and over what window.
- **Baseline → target** — every KR states where the metric is today and where it must land. `X from A to B`.

### Outcome vs Output vs Activity

This distinction is the heart of good OKRs. Most bad KRs are outputs or activities wearing a metric costume.

| Layer | Definition | Example | Belongs in a KR? |
|---|---|---|---|
| **Activity** | Work the team performs | "Run 5 user interviews", "Refactor the checkout service" | No — this is a task |
| **Output** | A thing the team ships | "Launch the new homepage", "Release the mobile app" | No — shipping ≠ success |
| **Outcome** | A change in behavior or result the output causes | "Checkout completion rate from 61% to 78%" | **Yes** |

Outputs and activities are within the team's direct control, which is exactly why they make tempting — and worthless — Key Results. You can ship the homepage and still fail the business. The outcome is harder to control, and that uncertainty is the point: a KR should be a bet on impact, not a checklist of labor.

> Litmus test: *Can this KR be marked "done" by completing work, even if no user behaves differently?* If yes, it is an output. Rewrite it as the behavior change you expect the output to produce.

## 2. Good OKR Examples

Five complete examples across domains. Each shows a qualitative Objective and 3 outcome-based Key Results with explicit baselines and targets.

### Example 1 — SaaS Activation

**Objective:** Significantly improve new user activation so product value is perceived faster.

**Key Results:**
- New user 7-day core-value-action completion rate from **32% to 55%**
- Median time to first "Aha!" moment from **4 days to 1.5 days**
- Activation-flow NPS from **+12 to +35**

*Why it works:* Every KR measures what the new user *experiences and does*, not what the team builds. Improving the onboarding wizard is the likely work, but the wizard is never named — only the behavior it must produce.

### Example 2 — Revenue Growth

**Objective:** Build a healthier, more predictable revenue engine that compounds rather than churns.

**Key Results:**
- Net revenue retention (NRR) from **98% to 112%**
- Expansion revenue as a share of new MRR from **18% to 35%**
- Logo churn among accounts >$10k ARR from **2.1% to 1.0%** monthly

*Why it works:* These are outcome metrics that resist gaming. You cannot hit NRR of 112% by shipping features; customers must actually expand and stay. The KRs also balance — chasing expansion while ignoring churn would stall NRR, so the set self-corrects.

### Example 3 — Platform Reliability

**Objective:** Make the platform something customers trust to be there when it matters most.

**Key Results:**
- Availability for Tier-1 endpoints from **99.5% to 99.95%** (monthly)
- p99 API latency on the critical path from **820ms to 300ms**
- Incidents requiring customer-facing status updates from **6 to ≤1** per quarter

*Why it works:* "Improve reliability" is vague; these three numbers make it falsifiable. Note the third KR counts *customer-visible* incidents, not total incidents — it measures the outcome customers feel, not internal noise.

### Example 4 — Developer Experience

**Objective:** Make our internal platform the obviously faster way to ship, so teams choose it by default.

**Key Results:**
- Median time from first commit to production deploy for a new service from **9 days to 2 days**
- Share of eligible teams using the platform from **40% to 80%**
- Internal developer satisfaction (quarterly survey) from **6.2 to 8.0** out of 10

*Why it works:* Adoption ("share of eligible teams") is an outcome, not the output of "migrate 12 teams." Pairing adoption with satisfaction prevents a hollow win where teams are forced on and hate it.

### Example 5 — Market Expansion

**Objective:** Establish a credible, self-sustaining foothold in the DACH market.

**Key Results:**
- Paying customers in DACH from **0 to 120**
- Localized-funnel signup-to-paid conversion from **(no data) to ≥3.5%**, matching the global baseline within 1 point
- Month-3 retention of DACH cohorts from **(no data) to ≥70%**

*Why it works:* New markets often have no baseline. The example handles this honestly — it names the missing baseline, sets the first measurement period as baseline-discovery, and anchors the target to a known comparable (the global funnel). See §6 on baselines from zero.

## 3. Anti-Pattern Catalog

The most common ways KRs go wrong, with a concrete fix for each. When reviewing a draft, scan for these.

| Anti-Pattern | Bad Example | Why It's Wrong | Fixed Version |
|---|---|---|---|
| **Task-as-KR** | "Launch new homepage" | Output, not outcome — shipping it proves nothing changed | "Homepage visitor-to-signup conversion from 2.1% to 4.5%" |
| **Vanity metric** | "Increase page views" | Bigger number, no business impact; easy to inflate | "Pages-per-session for activated users from 3 to 7" |
| **Binary KR** | "Ship mobile app" | Yes/No has no gradient — you learn nothing about *how well* | "Mobile DAU reaches 15% of total DAU" |
| **Sandbagged target** | "Maintain 99% uptime" (already at 99.5%) | Not a stretch; banks a guaranteed win | "Achieve 99.95% uptime for Tier-1 endpoints" |
| **Kitchen-sink Objective** | "Improve everything about the product" | No focus; can't prioritize or grade | Split into 2-3 focused Objectives, each with its own KRs |
| **Sales-target-as-Objective** | "Hit $2M in Q3 revenue" | A number is not an Objective; it has no "why" or direction | Objective: "Prove the enterprise motion is repeatable"; KR: "Closed-won enterprise deals from 4 to 12" |
| **Effort-as-metric** | "Spend 200 engineer-hours on performance" | Measures input/cost, not result; rewards burning time | "p95 page load from 3.1s to 1.2s" |
| **Vague qualifier** | "Significantly improve customer satisfaction" | "Significantly" is not measurable; no baseline | "CSAT from 7.4 to 8.5; week-4 retention from 41% to 55%" |
| **Uncontrollable moonshot** | "Become the #1 app in the App Store" | No baseline path, not influenceable in one period; demotivating | "Organic install rate from 8k/mo to 25k/mo; app rating from 4.1 to 4.6" |
| **KR that's really a milestone** | "Complete SOC 2 audit" | A date-driven deliverable, not a moving metric | Track as a project milestone; if it must be a KR: "Enterprise deals blocked on security review from 5 to 0" |
| **Counting deliverables** | "Ship 10 new integrations" | Output count; 10 unused integrations is failure | "Share of accounts using ≥1 integration from 22% to 45%" |
| **Metric with no segment** | "Increase conversion rate" | Whose? Which step? Unmeasurable as stated | "New-visitor trial-start conversion (paid traffic) from 3.2% to 5.0%" |

The unifying fix across the catalog: **replace the thing you will do with the change you expect to see.** If you cannot name a change, the work may not be worth doing — or you have not yet understood why you are doing it.

## 4. KR Writing Checklist

Run every drafted Key Result through these six questions. A KR that fails any one of them needs a rewrite.

1. **Outcome, not activity?** Does it measure a change in behavior/result, rather than work performed or a thing shipped?
2. **Baseline and target?** Does it state both where the metric is now and where it must land (`from A to B`)? A target with no baseline hides whether it is ambitious or trivial.
3. **Measurable within the period?** Can the metric actually be read by the end of the quarter? (A 6-month retention KR cannot be graded in a 3-month OKR.)
4. **Ambitious but achievable?** Is the target set at roughly **60-70% confidence** — a genuine stretch, not a sure thing and not a fantasy?
5. **Answers the Objective question?** Does hitting this KR provide real evidence that the Objective was achieved? If the Objective could be "met" while this KR fails (or vice versa), the pairing is wrong.
6. **Gameable check.** Could someone hit this number while making the actual goal *worse*? (e.g., boosting "tickets closed" by closing tickets prematurely.) If so, add a balancing/counter KR or pick a harder-to-game metric.

A healthy OKR usually needs a **counter-metric** somewhere in its KR set — a guardrail that prevents the headline metric from being won at the cost of something important (speed vs. quality, growth vs. retention, activation vs. long-term engagement).

## 5. Leading Indicators Guide

### What they are and why they matter

A **lagging indicator** confirms an outcome after it has happened (revenue, quarterly retention, NRR). A **leading indicator** is an earlier, faster-moving signal that *predicts* the lagging one. You cannot steer by lagging indicators alone — by the time they move, the quarter is often over.

Leading indicators let a team answer mid-quarter: *"Are we on track?"* They are not replacements for the outcome KR; they are the early instrumentation you watch weekly so you can course-correct before the lagging KR is locked in.

### How to identify them

For any outcome KR, ask: *"What smaller, sooner behavior reliably happens before this metric moves?"* Trace the causal chain backward one step from the lagging result to the earliest point you can measure.

### KR → Leading Indicator pairs

| Lagging KR (the outcome) | Leading Indicator (watch weekly) |
|---|---|
| Quarterly net revenue retention from 98% → 112% | Weekly count of accounts adopting a second product module |
| 90-day new-cohort retention from 40% → 60% | Day-1 and Day-3 return rate of this week's signups |
| Annual enterprise revenue from $4M → $7M | Number of qualified opportunities entering "proposal" stage per week |
| Activation rate (7-day) from 32% → 55% | Share of signups completing the first setup step within 1 hour |
| Logo churn from 2.1% → 1.0% monthly | Weekly count of accounts whose usage dropped >40% week-over-week (at-risk signal) |
| App store rating from 4.1 → 4.6 | Weekly in-app CSAT prompt score after key flows |

When the lagging KR is slow (retention, churn, revenue), define at least one leading indicator alongside it and review it in weekly check-ins. The OKR is graded on the lagging metric; the team is *managed* on the leading one.

## 6. Measurement Methods

A KR is only as honest as the measurement behind it. Decide *how* each KR will be measured before the period starts — retrofitting measurement mid-quarter usually means inventing a flattering definition.

### Approaches by KR type

| KR type | Primary method | Notes |
|---|---|---|
| Behavioral (conversion, activation, retention, feature adoption) | **Product analytics** (event instrumentation) | Confirm the events exist *before* committing the KR; an un-instrumented behavior is unmeasurable |
| Perception (satisfaction, NPS, CSAT, ease-of-use) | **Surveys** (in-app prompts, periodic panels) | Watch sample size and selection bias; fix the survey timing and wording for the whole period |
| Operational (latency, uptime, error rate, deploy frequency) | **System/operational metrics** (monitoring, logs) | Define percentile (p95/p99) and measurement window explicitly |
| Financial (revenue, NRR, churn, expansion) | **Finance / billing systems** | Use the finance-blessed definition, not an analytics approximation, or numbers will diverge |
| Quality (defect rate, support contacts) | **Operational + support tooling** | Normalize per-user or per-session so growth doesn't distort the rate |

### Surveys vs analytics vs operational metrics

- **Analytics** for *what users did* — objective, continuous, but only captures instrumented behavior.
- **Surveys** for *how users felt* — the only way to measure perception, but noisy, lower-frequency, and prone to bias. Reserve for things behavior cannot reveal.
- **Operational metrics** for *how the system performed* — precise and real-time; insist on an exact definition (which endpoints, which percentile, what window).

When two methods disagree (e.g., usage is up but satisfaction is down), that tension is signal, not error — it often reveals a hollow metric win.

### Setting baselines when none exist

New initiatives, new markets, and new features frequently have no historical baseline. Handle it honestly rather than inventing a number:

1. **Measure first, target later.** Spend the first 1-2 weeks (or the first period) establishing the baseline, and write the KR as `from (no data) to ≥ X`, making the discovery explicit.
2. **Anchor to a comparable.** Borrow a baseline from an analogous segment, product, or market ("match the global funnel's 3.5% conversion within 1 point"), and state the comparison.
3. **Use an external benchmark.** Where a credible industry benchmark exists, anchor the target to it and note the source.
4. **Set a directional first target, then recalibrate.** For genuinely novel work, commit to a rough target, flag it as low-confidence, and revise once the baseline lands — recalibrating a baseline mid-quarter is legitimate; redefining the metric to flatter the result is not.

Never fabricate a precise baseline to make a KR look rigorous. `from (no data) to ≥ X` is more credible than a made-up "from 12% to 30%" that no one can source.
