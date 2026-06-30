---
name: optimize-skill
description: Diagnose and rewrite a skill for predictability using writing-great-skills principles.
argument-hint: "<path/to/skill/directory> [--apply]"
disable-model-invocation: true
---

# Skill Optimizer

Diagnose and rewrite an existing skill for **predictability** — the agent taking the same process every run. Read the target skill and its references, analyze against every failure mode, then produce an optimized rewrite that is leaner, sharper, and more deterministic.

Accept the path to a skill directory as argument. Default to review mode (present diagnosis + proposed rewrites before writing). Pass `--apply` to write optimized files directly.

## Process

### Step 1: Ingest

Read the target skill directory:

1. Read `SKILL.md` at the given path
2. List the directory; read every file in `references/`, `scripts/`, `examples/`, `assets/` if they exist

**Done when**: every file in the skill directory has been read. No file skipped.

### Step 2: Load Principles

Read the optimization reference material — the full principles and domain model that drive diagnosis:

- **`references/writing-great-skills.md`** — principles: predictability, invocation, information hierarchy, pruning, leading words, splitting, failure modes
- **`references/glossary.md`** — domain model: every term defined with axis, related concepts, failure-mode pairings

**Done when**: both files are loaded into context.

### Step 3: Diagnose

Produce a diagnosis report covering every failure mode and structural axis.

**Failure modes** — for each, verdict (present/absent) with cited lines:

| Mode | Signal |
|---|---|
| **Sprawl** | Line count vs. content density; reference that should be disclosed |
| **Duplication** | Same meaning in more than one place |
| **Sediment** | Lines that no longer bear on what the skill does |
| **No-op** | Instructions the model already follows by default |
| **Premature completion** | Vague completion criteria; visible post-completion steps pulling forward |

**Structural axes** — assess each:

- **Information hierarchy** — steps and reference correctly tiered? In-file reference burying steps?
- **Progressive disclosure** — reference that should move behind a context pointer? Disclosed reference that should come inline (pointer fires unreliably on must-have material)?
- **Co-location** — related concepts grouped or scattered?
- **Completion criteria** — for each step, checkable and exhaustive?
- **Leading words** — restatements a single pretrained word could collapse?
- **Invocation fit** — model-invoked vs. user-invoked the right choice? Description earning its context load?
- **Granularity** — should the skill split (by invocation or sequence) or merge?

**Done when**: every failure mode has a verdict with evidence, every structural axis has been assessed, and the diagnosis is a complete written report.

### Step 4: Rewrite

Apply the diagnosis. For each change, name the principle that drives it.

Rules:

- **Prune no-ops** — delete the whole sentence, not just words from it
- **Collapse duplication** — into a single source of truth; use a leading word if one retires a restated meaning
- **Cut sediment** — remove lines that lost relevance
- **Cure sprawl** — move reference behind context pointers where branches warrant; keep what every path needs inline
- **Sharpen completion criteria** — checkable and, where it matters, exhaustive
- **Introduce leading words** — where a compact pretrained concept anchors behavior in fewer tokens
- **Fix co-location** — group scattered fragments under a single heading
- **Adjust invocation** — recommend changing model-invoked / user-invoked if the current choice wastes load

**Done when**: every finding from the diagnosis has been addressed — applied as a change, or explicitly noted as intentionally kept. Rewritten SKILL.md and any modified reference files are complete.

### Step 5: Deliver

**Review mode** (default):

1. Present the diagnosis report
2. Present each rewritten file with a change summary
3. Ask for confirmation before writing

**Apply mode** (`--apply`):

1. Present the diagnosis report
2. Write all optimized files
3. Summarize changes

**Done when**: diagnosis and all output have been presented (or written).
