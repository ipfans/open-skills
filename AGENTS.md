# AGENTS.md

This file provides guidance to Codex (Codex.ai/code) when working with code in this repository.

## What this repo is

A **Codex plugin marketplace** — a catalog of plugins and skills distributed via `.Codex-plugin/marketplace.json`. Users install with:

```shell
/plugin marketplace add ipfans/open-skills
/plugin install <plugin-name>@open-skills
```

This is a markdown-and-JSON repo with no runtime code, no build step, and no tests.

## Structure

```
.Codex-plugin/marketplace.json    # Marketplace catalog (name, owner, plugins array)
plugins/<plugin-name>/
  .Codex-plugin/plugin.json       # Plugin manifest (name, version, description)
  skills/<skill-name>/
    SKILL.md                       # Skill definition (YAML frontmatter + instructions)
    references/                    # Detailed docs loaded on demand
```

## Adding a new plugin

1. Create `plugins/<plugin-name>/.Codex-plugin/plugin.json` with at least `name` and `version`
2. Create skills under `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`
3. Add a plugin entry to `.Codex-plugin/marketplace.json` in the `plugins` array with `name` and `source: "./plugins/<plugin-name>"`
4. Update `README.md` to list the new plugin

## Skill conventions

- SKILL.md frontmatter requires `name` and `description`; `description` uses third-person ("This skill should be used when...")
- SKILL.md body uses imperative form, not second person; target ~1500-2000 words
- Move detailed content to `references/` files; keep SKILL.md lean
- All naming uses kebab-case

## Local testing

```shell
Codex --plugin-dir ./plugins/<plugin-name>
```

Or test the full marketplace:

```shell
/plugin marketplace add ./
/plugin install <plugin-name>@open-skills
```

Validate with:

```shell
Codex plugin validate .
Codex plugin validate ./plugins/<plugin-name>
```

## Conventions

- Conventional Commits: `feat:`, `fix:`, `chore:`
- Primary branch: `master`
- Branch naming: `feat/*`, `fix/*`, `chore/*`

## Reference

- @plugins/pm-tools/skills/user-story/SKILL.md — example of a well-structured skill
- Official docs: https://code.Codex.com/docs/en/plugin-marketplaces
