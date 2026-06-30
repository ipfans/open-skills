# Open Skills

Open marketplace of Claude Code skills and plugins.

## Installation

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

```shell
/pm-tools:user-story
```

Or just ask Claude to "write user stories for [your feature]" — the skill activates automatically.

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

```shell
/plugin install product-strategy@open-skills
/product-strategy:strategy-full
```

Or use step by step: `vision-strategy` → `okr-generator` → `roadmap-generator`. Use `okr-review` and `roadmap-review` to audit existing artifacts.

## Structure

```
open-skills/
├── .claude-plugin/
│   └── marketplace.json           # Marketplace catalog
├── plugins/
│   ├── pm-tools/                  # PM toolkit plugin
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── skills/
│   │       └── user-story/
│   └── product-strategy/          # Strategy & OKR toolkit
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           ├── vision-strategy/
│           ├── okr-generator/
│           ├── roadmap-generator/
│           ├── strategy-full/
│           ├── okr-review/
│           └── roadmap-review/
└── README.md
```

## Contributing

1. Create your plugin under `plugins/<plugin-name>/` with a `.claude-plugin/plugin.json` manifest
2. Add a plugin entry to `.claude-plugin/marketplace.json`
3. Submit a pull request

## Updating

Users refresh the marketplace with:

```shell
/plugin marketplace update open-skills
```

## License

MIT
