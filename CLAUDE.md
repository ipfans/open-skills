# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A **Codex and Claude Code plugin marketplace** — a catalog of plugins and skills distributed through parallel marketplace metadata.

Codex users install with:

```shell
codex plugin marketplace add ipfans/open-skills
codex plugin add <plugin-name>@open-skills
```

Claude Code users install with:

```shell
/plugin marketplace add ipfans/open-skills
/plugin install <plugin-name>@open-skills
```

Codex uses `.agents/plugins/marketplace.json` and `.codex-plugin/plugin.json`. Claude Code uses `.claude-plugin/marketplace.json` and `.claude-plugin/plugin.json`. Keep both surfaces aligned.

This is a markdown-and-JSON repo with no runtime code, no build step, and no tests.

## Structure

```
.agents/plugins/marketplace.json   # Codex marketplace catalog
.claude-plugin/marketplace.json    # Claude Code marketplace catalog
plugins/<plugin-name>/
  .codex-plugin/plugin.json        # Codex plugin manifest
  .claude-plugin/plugin.json       # Claude Code plugin manifest
  skills/<skill-name>/
    SKILL.md                       # Skill definition (YAML frontmatter + instructions)
    references/                    # Detailed docs loaded on demand
```

## Adding a new plugin

1. Create `plugins/<plugin-name>/.codex-plugin/plugin.json` with at least `name`, `version`, `description`, `skills`, and `interface`
2. Create matching `plugins/<plugin-name>/.claude-plugin/plugin.json` metadata for Claude Code
3. Create skills under `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`
4. Add plugin entries to both `.agents/plugins/marketplace.json` and `.claude-plugin/marketplace.json`
5. Update `README.md` to list the new plugin

## Skill conventions

- SKILL.md frontmatter requires `name` and `description`; `description` uses third-person ("This skill should be used when...")
- SKILL.md body uses imperative form, not second person; target ~1500-2000 words
- Move detailed content to `references/` files; keep SKILL.md lean
- All naming uses kebab-case

## Local testing

Codex:

```shell
tmpdir=$(mktemp -d)
CODEX_HOME="$tmpdir" codex plugin marketplace add . --json
CODEX_HOME="$tmpdir" codex plugin add <plugin-name>@open-skills --json
```

Codex full marketplace:

```shell
tmpdir=$(mktemp -d)
CODEX_HOME="$tmpdir" codex plugin marketplace add . --json
CODEX_HOME="$tmpdir" codex plugin list --available --json --marketplace open-skills
CODEX_HOME="$tmpdir" codex plugin add <plugin-name>@open-skills --json
```

Claude Code:

```shell
claude --plugin-dir ./plugins/<plugin-name>
```

Validate JSON with:

```shell
jq . .agents/plugins/marketplace.json
jq . plugins/<plugin-name>/.codex-plugin/plugin.json
jq . .claude-plugin/marketplace.json
jq . plugins/<plugin-name>/.claude-plugin/plugin.json
```

## Conventions

- Conventional Commits: `feat:`, `fix:`, `chore:`
- Primary branch: `master`
- Branch naming: `feat/*`, `fix/*`, `chore/*`

## Reference

- @plugins/pm-tools/skills/user-story/SKILL.md — example of a well-structured skill
- Official Codex docs: https://developers.openai.com/codex/plugins/build
- Official Claude Code docs: https://code.claude.com/docs/en/plugin-marketplaces
