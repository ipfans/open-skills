# pm-tools

Product management toolkit for agile teams.

## Skills

### user-story

Generate INVEST-compliant user stories with Gherkin acceptance criteria from feature descriptions, PRDs, or epics.

**Usage:** Ask Codex or Claude Code to write user stories, break down a feature, or create backlog items. Paste your feature/epic/PRD description and the skill handles the rest.

**Trigger examples:**
- "Write user stories for this feature"
- "Break this epic into user stories"
- "Create INVEST-compliant stories with acceptance criteria"

## Installation

Codex:

```bash
codex plugin marketplace add ipfans/open-skills
codex plugin add pm-tools@open-skills
```

Claude Code:

```shell
/plugin marketplace add ipfans/open-skills
/plugin install pm-tools@open-skills
```

After installing in Codex, invoke the plugin or skill with `@`, or ask naturally:

```text
Use @pm-tools to write user stories for this feature.
```

After installing in Claude Code, invoke the skill directly:

```shell
/pm-tools:user-story
```

## License

MIT
