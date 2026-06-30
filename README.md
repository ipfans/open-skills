# Open Skills

Open Skills is a Codex and Claude Code plugin marketplace for product management, agile workflows, and product strategy.

Codex uses `.agents/plugins/marketplace.json` and each plugin's `.codex-plugin/plugin.json` manifest. Claude Code uses `.claude-plugin/marketplace.json` and each plugin's `.claude-plugin/plugin.json` manifest. Keep both surfaces aligned.

## Installation

### Codex

Add the marketplace:

```shell
codex plugin marketplace add ipfans/open-skills
```

Then install a plugin:

```shell
codex plugin add pm-tools@open-skills
```

### Claude Code

Add the marketplace:

```shell
/plugin marketplace add ipfans/open-skills
```

Then install a plugin:

```shell
/plugin install pm-tools@open-skills
```

## Available Plugins

### pm-tools

Product management toolkit for agile teams.

| Skill | Description |
|-------|-------------|
| `user-story` | Generate INVEST-compliant user stories with Gherkin acceptance criteria from feature descriptions, PRDs, or epics |

**Usage** (after installing):

In Codex, invoke the `pm-tools` plugin or its `user-story` skill with `@`, or ask naturally:

```text
Use @pm-tools to write user stories for this feature.
```

In Claude Code, invoke the skill directly:

```shell
/pm-tools:user-story
```

You can also ask either agent to "write user stories for [your feature]" and let it choose the installed skill automatically.

### product-strategy

Vision → Strategy → OKRs → Now-Next-Later Roadmap toolkit.

| Skill | Description |
|-------|-------------|
| `vision-strategy` | Interactive discovery interview to define or refine company/product Vision and Strategy |
| `okr-generator` | Generate outcome-oriented OKRs from Vision, Strategy, and business context |
| `roadmap-generator` | Generate a Now-Next-Later roadmap from OKRs, organized by value themes |
| `strategy-full` | One-shot: OKRs + Now-Next-Later Roadmap + execution recommendations in a single pass |
| `okr-review` | Audit existing OKRs for anti-patterns (task-as-KR, vanity metrics, missing baselines) |
| `roadmap-review` | Audit existing roadmaps for anti-patterns (feature lists, missing OKR linkage, scope creep) |

**Usage** (after installing):

In Codex, invoke the `product-strategy` plugin or one of its bundled skills with `@`, or ask naturally for a strategy artifact.

In Claude Code, invoke a bundled skill directly, for example:

```shell
/product-strategy:strategy-full
```

Use the flow step by step: `vision-strategy` → `okr-generator` → `roadmap-generator`. Use `okr-review` and `roadmap-review` to audit existing artifacts.

### skill-optimizer

Diagnose and optimize existing skills for predictability using writing-great-skills principles.

| Skill | Description |
|-------|-------------|
| `optimize-skill` | Read a skill + references, diagnose failure modes (sprawl, duplication, sediment, no-ops, premature completion), and rewrite for predictability |

**Usage** (after installing):

In Codex, invoke the `skill-optimizer` plugin with `@`:

```text
Use @skill-optimizer to optimize this skill.
```

In Claude Code, invoke the skill directly:

```shell
/skill-optimizer:optimize-skill path/to/skill/directory
```

Pass `--apply` to write optimized files directly instead of reviewing first.

## Structure

```
open-skills/
├── .agents/
│   └── plugins/
│       └── marketplace.json       # Codex marketplace catalog
├── .claude-plugin/
│   └── marketplace.json           # Claude Code marketplace catalog
├── plugins/
│   ├── pm-tools/                  # PM toolkit plugin
│   │   ├── .codex-plugin/
│   │   │   └── plugin.json
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── skills/
│   │       └── user-story/
│   ├── product-strategy/          # Strategy & OKR toolkit
│   │   ├── .codex-plugin/
│   │   │   └── plugin.json
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── skills/
│   │       ├── vision-strategy/
│   │       ├── okr-generator/
│   │       ├── roadmap-generator/
│   │       ├── strategy-full/
│   │       ├── okr-review/
│   │       └── roadmap-review/
│   └── skill-optimizer/           # Skill optimization toolkit
│       ├── .codex-plugin/
│       │   └── plugin.json
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           └── optimize-skill/
└── README.md
```

## Contributing

1. Create your plugin under `plugins/<plugin-name>/` with a `.codex-plugin/plugin.json` manifest
2. Create matching `.claude-plugin/plugin.json` metadata for Claude Code
3. Add plugin entries to both `.agents/plugins/marketplace.json` and `.claude-plugin/marketplace.json`
4. Update `README.md` to list the new plugin
5. Submit a pull request

## Updating

Codex users refresh the marketplace with:

```shell
codex plugin marketplace upgrade open-skills
```

Claude Code users should use the corresponding marketplace update flow in Claude Code.

```shell
/plugin marketplace update open-skills
```

## License

MIT
