# skill-optimizer

Diagnose and optimize existing skills for predictability using the **writing-great-skills** principles.

## What it does

Reads a skill's `SKILL.md` and all associated reference files, analyzes against every failure mode (sprawl, duplication, sediment, no-ops, premature completion), then rewrites the skill to be leaner, sharper, and more deterministic — without changing its intent or scope.

## Installation

Claude Code:

```shell
/plugin marketplace add ipfans/open-skills
/plugin install skill-optimizer@open-skills
```

Codex:

```shell
codex plugin marketplace add ipfans/open-skills
codex plugin add skill-optimizer@open-skills
```

## Usage

```
/skill-optimizer:optimize-skill path/to/skill-directory
```

Review mode (default) — presents diagnosis and proposed rewrites before writing any files.

```
/skill-optimizer:optimize-skill path/to/skill-directory --apply
```

Apply mode — writes optimized files directly after presenting the diagnosis.

## Skill

| Skill | Purpose |
|---|---|
| `optimize-skill` | Read, diagnose, and rewrite a skill for predictability |

## Principles applied

- **Information hierarchy** — steps and reference correctly tiered
- **Progressive disclosure** — reference behind context pointers where branches warrant
- **Completion criteria** — checkable and exhaustive
- **Leading words** — compact pretrained concepts replacing restatements
- **Pruning** — no-ops deleted, duplication collapsed, sediment cut
- **Invocation fit** — model-invoked vs. user-invoked assessed
- **Granularity** — split/merge recommendations where load is wasted
