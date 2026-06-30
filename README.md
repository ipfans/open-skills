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

## Structure

```
open-skills/
├── .claude-plugin/
│   └── marketplace.json       # Marketplace catalog
├── plugins/
│   └── pm-tools/              # PM toolkit plugin
│       ├── .claude-plugin/
│       │   └── plugin.json    # Plugin manifest
│       └── skills/
│           └── user-story/    # User story writing skill
│               ├── SKILL.md
│               └── references/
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
