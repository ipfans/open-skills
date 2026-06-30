# product-strategy

Vision → Strategy → OKRs → Now-Next-Later Roadmap toolkit for Codex and Claude Code.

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

Codex:

```shell
codex plugin marketplace add ipfans/open-skills
codex plugin add product-strategy@open-skills
```

Claude Code:

```shell
/plugin marketplace add ipfans/open-skills
/plugin install product-strategy@open-skills
```

## Usage

In Codex, invoke the plugin or a bundled skill with `@`, or describe what you need naturally.

Step-by-step pipeline:

```text
Use @product-strategy to define vision and strategy.
Use @product-strategy to generate OKRs from this strategy.
Use @product-strategy to build a Now-Next-Later roadmap from these OKRs.
```

One-shot (all at once):

```text
Use @product-strategy to create the full strategy deliverable.
```

Review existing artifacts:

```text
Use @product-strategy to review these OKRs.
Use @product-strategy to review this roadmap.
```

In Claude Code, invoke bundled skills directly:

```shell
/product-strategy:vision-strategy
/product-strategy:okr-generator
/product-strategy:roadmap-generator
/product-strategy:strategy-full
/product-strategy:okr-review
/product-strategy:roadmap-review
```

Or describe what you need naturally in either agent — skills activate on phrases like "write OKRs", "create a roadmap", "review my OKRs", etc.

## Key Principles

- **OKR Key Results are outcomes, not tasks.** "Launch new homepage" is a task; "homepage conversion rate from 2.1% to 4.5%" is an outcome.
- **Roadmaps use value themes, not feature lists.** "Build login page" is a feature; "Activation Flow Restructuring" is a theme.
- **Now-Next-Later, not fixed dates.** Horizons express confidence and sequence, not calendar commitments.
- **Bilingual output.** All skills detect input language and produce output in English or Chinese accordingly.

## Local Testing

Codex:

```shell
tmpdir=$(mktemp -d)
CODEX_HOME="$tmpdir" codex plugin marketplace add . --json
CODEX_HOME="$tmpdir" codex plugin add product-strategy@open-skills --json
```

Claude Code:

```shell
claude --plugin-dir ./plugins/product-strategy
```
