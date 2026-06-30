# INVEST Validation Checklist

Detailed guide for validating user stories against each INVEST criterion. Use when reviewing generated stories or when a story feels problematic.

## Independent

**Check:** Can this story be developed and delivered without waiting for another story?

**Anti-patterns:**
- "This story requires Story #3 to be completed first"
- Stories that share a database migration
- Stories where one defines the API and another consumes it

**Remediation:**
- Merge tightly coupled stories into one
- Introduce a vertical slice that includes both ends (e.g., API + UI for one field)
- Use feature flags to decouple deployment from completion

---

## Negotiable

**Check:** Does this story describe *what* and *why* without prescribing *how*?

**Anti-patterns:**
- "Use Redis for caching" in the story description
- Acceptance criteria specifying exact CSS classes or database columns
- Stories that read like technical tasks ("Add index on users.email")

**Remediation:**
- Move implementation details to technical notes or sub-tasks
- Rewrite AC to describe observable behavior, not internal implementation
- Keep the story focused on user-visible outcomes

---

## Valuable

**Check:** Does completing this story deliver something the user or business can see, use, or measure?

**Anti-patterns:**
- "Set up the database schema" (no user-facing outcome)
- "Refactor the payment module" (developer-facing only)
- Stories with no "so that" clause, or a vague one

**Remediation:**
- Attach a user-facing outcome: "Set up the database schema" becomes "As a user, I want to register an account..."
- If truly infrastructure-only, frame as an enabler with a clear "so that" linking to user value
- If no value can be articulated, the story may be a task, not a story

---

## Estimable

**Check:** Can the team assign a story point estimate with reasonable confidence?

**Anti-patterns:**
- "Integrate with the external API" (which API? what endpoints? what error handling?)
- Stories with unknown third-party dependencies
- Stories requiring research before estimation ("spike" stories)

**Remediation:**
- Break out a time-boxed spike story to reduce unknowns
- Add enough context in AC for the team to estimate
- If the team says "I have no idea," the story needs more conversation

---

## Small

**Check:** Can this story be completed within a single sprint?

**Anti-patterns:**
- Stories estimated at 13+ story points
- Stories with 8+ acceptance criteria
- Stories that touch 5+ system components
- The word "and" appearing multiple times in the "I want" clause

**Remediation:**
- Apply story slicing techniques:
  - By workflow step (create / read / update / delete)
  - By user role (admin vs. end user)
  - By data variation (simple case first, then complex)
  - By business rule (one rule per story)
  - By interface (API, web, mobile)
- If AC list exceeds 6, each group of 2-3 AC may be its own story

---

## Testable

**Check:** Can QA write a test case from the acceptance criteria alone?

**Anti-patterns:**
- "The system should be fast" (how fast?)
- "The UI should look good" (by whose standard?)
- "The user should have a good experience" (not measurable)
- Missing error/edge case AC

**Remediation:**
- Replace subjective terms with measurable criteria:
  - "Fast" → "Response time under 200ms (p95)"
  - "Looks good" → "Matches the approved Figma design at [link]"
  - "Good experience" → specific behavioral criteria
- Add Given-When-Then for each scenario
- Include at least one negative/error path AC

---

## Quick Reference Table

| Criterion | Key Question | Red Flag |
|-----------|-------------|----------|
| Independent | Can it ship alone? | "Requires Story #X first" |
| Negotiable | Does it describe what, not how? | Implementation details in AC |
| Valuable | Would a user notice if we shipped it? | No "so that" or vague value |
| Estimable | Can the team estimate it? | "I have no idea how big this is" |
| Small | One sprint or less? | 13+ points, 8+ AC, multiple "and"s |
| Testable | Can QA test from AC alone? | Subjective adjectives, no Given-When-Then |

## Self-Review Process

After generating a set of stories, run this self-review:

1. Read each story's "I want" clause — does it contain multiple actions joined by "and"? If yes, slice.
2. Read each story's AC — could a QA engineer write automated tests from them? If not, make them more specific.
3. Check for hidden dependencies between stories — would removing any one story break another? If yes, merge or restructure.
4. Verify each story has a clear "so that" — if the value is unclear, the story needs rewriting.
5. Check point estimates — any story at 13+ needs slicing; any at 1 might be a task, not a story.
