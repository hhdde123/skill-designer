# Skill Designer

`skill-designer` is a design-first companion Skill for Codex Skill creation.

It does not replace the official `skill-creator`. Instead, it helps clarify the target Skill before implementation: purpose, boundaries, trigger scenarios, workflow, expected outputs, validation, resource needs, and handoff details.

## What It Does

- Clarifies Skill ideas before files are created or edited.
- Builds a lightweight design canvas for the target Skill.
- Produces a handoff summary for the official `skill-creator` workflow.
- Keeps durable `skill-designer` process preferences separate from target Skill requirements.
- Supports optional delegated implementation with a fresh subagent when available and explicitly authorized.

## Package Contents

```text
skill-designer/
  SKILL.md
  agents/
    openai.yaml
  references/
    process-preferences.md
  README.md
  LICENSE
```

## Suggested Use

Invoke it when you want to create, update, review, or customize a Codex Skill and want the design clarified before implementation.

Example:

```text
Use $skill-designer to clarify this Skill idea and produce a handoff summary for the official skill-creator workflow.
```

## Preference Storage

Durable process preferences belong in:

```text
references/process-preferences.md
```

These preferences affect how `skill-designer` works, not the target Skill being designed, unless the user explicitly asks for that.

## Relationship to Official `skill-creator`

`skill-designer` is a companion layer:

- `skill-designer`: clarify, structure, review, and hand off the Skill design.
- official `skill-creator`: initialize, write, validate, and iterate the actual Skill package.

If the official `skill-creator` is unavailable, `skill-designer` can still clarify and document the design, but implementation works best with the official workflow or a compatible Skill creation process.
