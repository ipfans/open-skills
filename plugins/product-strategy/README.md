# product-strategy

Vision → Strategy → OKRs → Now-Next-Later Roadmap toolkit for Claude Code.

## Skills

### Pipeline (step by step)

Use these in sequence with human review between each step:

1. **`vision-strategy`** — Interactive discovery interview to define or refine Vision and Strategy
2. **`okr-generator`** — Generate 2-4 outcome-oriented OKRs with measurable Key Results
3. **`roadmap-generator`** — Generate a Now-Next-Later roadmap organized by value themes

### One-shot

- **`strategy-full`** — Combines all three pipeline steps into a single deliverable: OKRs + Roadmap + execution recommendations

### Review / Audit

- **`okr-review`** — Audit existing OKRs for anti-patterns (task-as-KR, vanity metrics, missing baselines, sandbagging)
- **`roadmap-review`** — Audit existing roadmaps for anti-patterns (feature lists, missing OKR linkage, overcommitted Now, empty Later)

## Installation

```shell
/plugin marketplace add ipfans/open-skills
/plugin install product-strategy@open-skills
```

## Usage

Step-by-step pipeline:

```shell
/product-strategy:vision-strategy
# review and confirm → then:
/product-strategy:okr-generator
# review and confirm → then:
/product-strategy:roadmap-generator
```

One-shot (all at once):

```shell
/product-strategy:strategy-full
```

Review existing artifacts:

```shell
/product-strategy:okr-review
/product-strategy:roadmap-review
```

Or describe what you need naturally — skills activate on phrases like "write OKRs", "create a roadmap", "review my OKRs", etc.

## Key Principles

- **OKR Key Results are outcomes, not tasks.** "Launch new homepage" is a task; "homepage conversion rate from 2.1% to 4.5%" is an outcome.
- **Roadmaps use value themes, not feature lists.** "Build login page" is a feature; "Activation Flow Restructuring" is a theme.
- **Now-Next-Later, not fixed dates.** Horizons express confidence and sequence, not calendar commitments.
- **Bilingual output.** All skills detect input language and produce output in English or Chinese accordingly.

## Local Testing

```shell
claude --plugin-dir ./plugins/product-strategy
```
