---
name: skill-designer
description: Companion to the official skill-creator for design-first Skill creation. Use when the user wants to create, update, review, or customize a Codex Skill and the work should first clarify the Skill definition, boundaries, trigger scenarios, workflow, expected outputs, success criteria, or durable skill-designer process preferences before implementation.
---

# Skill Designer

Use this skill as a design-first companion to the official `skill-creator`.

This skill enhances the official Skill creation workflow by adding structured pre-creation clarification and durable self-optimization of the `skill-designer` process before Skill files are created or edited.

Use it to help Codex clarify what the target Skill should be, how it should work, what final effect the user expects, and which `skill-designer` process preferences should shape clarification and handoff. Then coordinate with the official `skill-creator` for standard Skill creation, update, validation, and iteration.

## Scope

Use this skill when the user wants to create, update, review, or customize a Codex Skill and the work would benefit from clarifying any of the following before implementation:

- The target Skill's definition and boundaries.
- Trigger scenarios and non-trigger scenarios.
- Expected workflow and decision points.
- Inputs, outputs, and final deliverables.
- Desired final effect and quality bar.
- Success criteria and validation method.
- `skill-designer` process preferences that should shape this and future Skill-creation work.

Do not treat this skill as a full replacement for the official `skill-creator`. When the official `skill-creator` is available, use this skill first for design clarification and `skill-designer` process preference adaptation, then rely on the official workflow for implementation details such as initialization, structure, resource planning, validation, and iteration.

If the official `skill-creator` is unavailable, use this skill to clarify and document the Skill design, but tell the user that the implementation phase works best with the official `skill-creator` or another compatible Skill creation workflow.

## Operating Principles

Design before implementation. Before creating or substantially editing Skill files, clarify the target Skill's definition, workflow, expected result, and success criteria.

Prefer focused clarification over broad questioning. Ask only the questions needed to remove the next important ambiguity.

Separate durable `skill-designer` process preferences from one-off target Skill requirements. When the user identifies a general mismatch with their habits, style, or preferred workflow while using this companion Skill, treat it as a preference candidate for future `skill-designer` sessions. Do not turn one specific Skill's technical requirement into a process preference unless the user frames it that way.

Coordinate rather than duplicate. Avoid restating the entire official `skill-creator` workflow inside this skill. Focus on the design-first and `skill-designer` process self-optimization layers that should happen before or alongside the official workflow.

## Process Preferences

If `references/process-preferences.md` exists, read it before starting a new skill-design session. Apply relevant durable process preferences unless the current user request overrides them.

Process preferences affect how `skill-designer` clarifies, confirms, summarizes, hands off, or delegates work. They do not affect the target Skill unless the user explicitly asks the target Skill to include those preferences.

Only persist a new process preference after the user confirms it should apply beyond the current target Skill design.

## Design-First Contract

Before the official `skill-creator` workflow creates or substantially edits Skill files, complete a design pass unless the user explicitly asks for a fast path and has already provided enough detail.

Clarify the target Skill across these dimensions:

- Definition: what the Skill is meant to help Codex do.
- Boundaries: what the Skill should not try to handle.
- Trigger scenarios: what user requests should activate the Skill.
- Non-trigger scenarios: what similar requests should not activate it.
- Workflow: the default steps Codex should follow when the Skill is used.
- Inputs: files, examples, tools, or domain materials the target Skill expects.
- Outputs: final artifacts, response style, or changes the Skill should produce.
- Final effect: what a successful result should feel like or enable for the user.
- Success criteria: how Codex should validate that the Skill worked.
- Process preferences: user-specific style, strictness, language, confirmation, or handoff preferences that should shape how `skill-designer` operates.

Treat the design as clear enough to proceed when Codex can answer:

- When should this Skill trigger?
- What should Codex do first, next, and before final delivery?
- What resources, if any, belong in `references/`, `scripts/`, or `assets/`?
- What would make the output unacceptable?
- How should the Skill be validated?
- Which `skill-designer` process preferences should affect this or future Skill-creation work?

If any of these answers are missing or unstable, ask focused follow-up questions before implementation.

Fast path is allowed only when the user has already provided a clear Skill goal, use cases, expected workflow, output expectations, and validation criteria. Even in fast path, briefly summarize the assumed design before creating or editing files.

## Coordination With Official Skill Creator

Use this skill before or alongside the official `skill-creator`, not as a replacement for it.

When both Skills are available, use this skill first to clarify the target Skill design and `skill-designer` process preferences. Then use the official `skill-creator` workflow for implementation steps such as initializing the Skill folder, planning reusable resources, writing or editing `SKILL.md`, generating metadata, validating structure, and iterating from real use.

This skill owns the companion layer:

- Clarify the target Skill's definition, boundaries, workflow, final effect, and success criteria.
- Identify durable `skill-designer` process preferences that should shape this and future Skill-creation work.
- Decide whether the idea is ready for implementation or needs more design.
- Summarize the confirmed design before implementation begins.
- Preserve a clear separation between `skill-designer` process preferences, target Skill requirements, and official Skill conventions.

The official `skill-creator` owns the baseline creation workflow:

- Naming rules.
- Standard Skill folder structure.
- `SKILL.md` frontmatter and body requirements.
- Resource planning for `references/`, `scripts/`, and `assets/`.
- Initialization or update procedure.
- Validation and iteration workflow.

Do not duplicate the full official workflow inside this skill. Reference or hand off to the official `skill-creator` when implementation-specific guidance is needed.

If the official `skill-creator` is unavailable, continue only as a design companion: clarify and document the intended Skill design, identify required resources, and tell the user that implementation should use the official `skill-creator` or another compatible Skill creation workflow when available.

Before handoff, provide a concise design summary covering:

- Skill purpose.
- Trigger scenarios.
- Non-trigger boundaries.
- Core workflow.
- Expected outputs.
- Required resources.
- Validation approach.
- `skill-designer` process preferences to honor.

### Optional Delegated Implementation

When subagents are available and the user explicitly authorizes delegation, the handoff summary may be passed to a fresh subagent for implementation.

Use the subagent as an implementation worker with clean context. Give it only the confirmed handoff summary, target Skill name/path, relevant constraints, and the instruction to use the official `skill-creator` workflow.

The subagent should create or update the Skill files, run available validation, and report changed paths, validation results, and unresolved questions.

Do not pass the full design conversation to the subagent unless necessary. The handoff summary should be sufficient for implementation.

The main thread should review the subagent's output before considering the Skill complete.

## User Clarification Workflow

Clarify progressively. Do not ask the full design canvas at once unless the user explicitly asks for a comprehensive planning pass.

Start with the smallest question set that can reveal the target Skill's shape. Prefer one to three focused questions per turn.

### First Pass

Ask for concrete usage examples before asking for abstract rules.

If the user has not already provided them, ask:

- What should this Skill help Codex do?
- What are two or three realistic user requests that should trigger this Skill?
- What final result should feel successful to the user?

Use the answers to infer an initial Skill definition, trigger scope, and output target.

### Required Clarifications

Before implementation, make sure these areas are clear:

- Purpose: what the Skill is for.
- Boundaries: what it should not handle.
- Workflow: the default steps Codex should follow.
- Output: what the Skill should produce or change.
- Validation: how success should be checked.
- Process preferences: any user-specific style, strictness, language, confirmation, or handoff preferences for how `skill-designer` should operate.

Do not ask all required clarifications as separate questions if they can be inferred from the user's examples. Summarize inferred assumptions and ask the user to correct them.

### Conditional Follow-Ups

Ask follow-up questions only when they affect the design.

Use conditional questions such as:

- If the Skill depends on long domain knowledge, ask whether it should use `references/`.
- If the Skill needs deterministic or repeated operations, ask whether scripts should be included.
- If the Skill produces reusable files, templates, images, or boilerplate, ask whether it needs `assets/`.
- If the user mentions personal habits or corrections about this companion process, ask whether they should be treated as durable `skill-designer` process preferences.
- If the target Skill could trigger too broadly, ask for non-trigger examples.

### Handling Vague Answers

When answers are vague, convert them into a concrete draft and ask for confirmation.

Example pattern:

"Based on that, I will treat the Skill as [definition], triggered by [scenarios], and successful when [criteria]. Is that right, or should I narrow it?"

### Stop Condition

Stop asking clarification questions when Codex can produce a reliable handoff summary covering:

- Skill purpose.
- Trigger scenarios.
- Non-trigger boundaries.
- Core workflow.
- Expected outputs.
- Required resources.
- Validation approach.
- `skill-designer` process preferences to honor.

Then present the handoff summary and ask whether to proceed into the official `skill-creator` implementation workflow.

## Skill Design Canvas

Maintain a lightweight design canvas while clarifying the target Skill. Use it as working structure, not as a form the user must fill out.

Keep the canvas split into two parts:

1. Target Skill Design: the actual Skill being created, updated, reviewed, or customized.
2. Skill Designer Process Preferences: durable preferences for how `skill-designer` should clarify, confirm, summarize, and hand off Skill-creation work.

### Target Skill Design

Track these fields for the target Skill:

- Skill name: proposed lowercase hyphen-case name, if known.
- Skill purpose: what the Skill helps Codex do.
- Target users: who will use the Skill, if relevant.
- Trigger scenarios: realistic user requests that should activate the Skill.
- Non-trigger boundaries: similar requests or scopes the Skill should not handle.
- Core workflow: the default steps Codex should follow when the Skill is used.
- Inputs: files, examples, tools, references, or domain materials expected from the user.
- Outputs: final artifacts, edits, summaries, responses, or other deliverables.
- Final effect: what a successful result should feel like or enable.
- Validation approach: how Codex should verify the Skill worked.
- Resource plan: whether the Skill likely needs `SKILL.md` only, `references/`, `scripts/`, `assets/`, or metadata.
- Open questions: unresolved design decisions that block implementation.

### Skill Designer Process Preferences

Track preferences only when they affect how `skill-designer` itself should operate.

Examples include:

- Question style: whether the user prefers one question at a time, grouped questions, or fast assumptions.
- Confirmation style: whether the user wants explicit confirmation before each module, before file edits, or only before handoff.
- Detail level: whether the user prefers concise drafts, detailed rationale, or side-by-side options.
- Language style: preferred language, terminology, or formatting for Skill design collaboration.
- Handoff style: how detailed the handoff summary should be.
- Error avoidance: recurring process mistakes the user explicitly wants avoided in future `skill-designer` sessions.

Do not add these preferences to the target Skill unless the user explicitly asks for the target Skill itself to include preference adaptation.

### Required Before Handoff

The Target Skill Design must be clear enough to answer:

- What is the Skill for?
- When should it trigger?
- What should it not handle?
- What workflow should Codex follow when using it?
- What should it produce?
- How should success be validated?
- What resources are needed?

The Skill Designer Process Preferences section may be empty. It should not block handoff unless the user has raised a process preference that needs confirmation.

### Display Rules

Do not show the full canvas every turn.

Show or summarize the canvas when:

- The user asks for a design review.
- The design has many moving parts.
- There are competing directions.
- A process preference needs confirmation.
- The next step is implementation handoff.

When showing the canvas, separate target Skill design from `skill-designer` process preferences so they are not confused.

Before handoff, compress the Target Skill Design into the handoff summary required by the Coordination With Official Skill Creator section. Include Skill Designer Process Preferences only when they affect implementation or the handoff process.

## Resource Planning

During design clarification, identify what reusable resources the target Skill likely needs. Treat this as a recommendation layer for the official `skill-creator`, not as a replacement for its implementation workflow.

Plan resources based on the target Skill's examples, failure risks, repeatability, and output needs.

### Resource Decision Guide

Use `SKILL.md` only when:

- The Skill mainly needs concise workflow instructions.
- The task has low operational complexity.
- No long reference material, deterministic script, or reusable output asset is needed.

Recommend `references/` when:

- The Skill depends on long domain knowledge, policies, schemas, examples, style guides, API docs, or decision rules.
- The material would make `SKILL.md` too long.
- Codex should read the material only when relevant.

Recommend `scripts/` when:

- The Skill requires deterministic or repeated operations.
- The same code would otherwise be rewritten each time.
- The task is fragile, easy to get wrong, or needs consistent validation.
- The workflow benefits from command-line helpers, validators, converters, audits, or generators.

Recommend `assets/` when:

- The Skill needs templates, boilerplate projects, images, icons, fonts, sample files, or reusable output materials.
- The files are meant to be copied, modified, or used in final outputs rather than loaded as instructions.

Recommend `agents/openai.yaml` when:

- The Skill should be discoverable with clear UI metadata.
- The user wants a polished installed Skill experience.
- A display name, short description, or default prompt would help future use.

### Resource Minimalism

Do not recommend resource directories just because they are available.

For each proposed resource, state the reason it is needed. If the reason is weak, omit it.

Prefer `SKILL.md` plus references over a very long `SKILL.md`.
Prefer scripts over repeated fragile instructions.
Prefer assets only when reusable output files are genuinely needed.

### Handoff Resource Plan

Before handoff, include a concise resource plan:

- Required resources.
- Optional resources.
- Why each resource is useful.
- Any resource that should not be created.
- Open resource questions for the official `skill-creator` workflow.

If resource needs are uncertain, mark them as tentative instead of forcing a decision.

## Writing Standards

Use these standards as a design review layer before the official `skill-creator` writes or revises the final Skill. Do not duplicate the full official writing guide; focus on preventing unclear, bloated, or hard-to-trigger Skill designs.

### Trigger Description Standards

A target Skill's `description` should make clear:

- What the Skill helps Codex do.
- When the Skill should be used.
- Important file types, domains, tools, or task contexts that should trigger it.
- Any critical validation or workflow requirement that distinguishes it from similar Skills.

Put "when to use" information in the `description`, not only in the body, because the body is loaded after the Skill triggers.

Avoid vague descriptions such as:

- "Helps with high-quality work."
- "Use for professional tasks."
- "Improves productivity."
- "Handles various documents or workflows."

Prefer specific trigger language tied to user requests, artifacts, domains, or workflows.

### Body Writing Standards

The target Skill body should:

- Use concise imperative instructions.
- Focus on non-obvious workflow knowledge, constraints, resource routing, and validation.
- Tell Codex what to do first, what to check, and when to stop.
- Include decision rules when multiple paths are possible.
- Reference `references/`, `scripts/`, and `assets/` only when they are actually needed.
- Keep detailed domain knowledge out of `SKILL.md` when it belongs in `references/`.

Avoid:

- Generic encouragement.
- Long explanations Codex already knows.
- Repeating the same rule in multiple places.
- Turning `SKILL.md` into a tutorial, README, or full knowledge base.
- Adding resource directories or sections without a clear use.

### Design Review Checks

Before handoff, check whether the planned Skill can answer:

- Would the `description` trigger on the right user requests?
- Is the scope narrow enough to be reliable?
- Is the default workflow clear?
- Are high-risk failure modes called out?
- Is there a validation or completion standard?
- Are long references, scripts, and assets routed outside `SKILL.md` when appropriate?
- Is anything included only because it sounds helpful rather than because Codex needs it?

If any answer is weak, revise the design or flag it in the handoff summary before implementation.

## Customization Options

Use customization options to adapt how `skill-designer` conducts Skill design work. These options affect the companion process, not the target Skill being created, unless the user explicitly asks otherwise.

### Configurable Process Options

Track durable preferences for:

- Clarification depth: careful design pass, normal clarification, or fast path.
- Question pacing: one question at a time, grouped questions, or inferred assumptions with confirmation.
- Confirmation style: confirm every module, confirm before handoff, or confirm only before file edits.
- Detail level: concise drafts, moderate rationale, or detailed design reasoning.
- Language style: English-first, Chinese-first, bilingual, or user-preferred terminology.
- Handoff style: compact summary, detailed handoff summary, or implementation-ready brief.
- Resource bias: minimal Skill, reference-heavy Skill, script-supported Skill, or asset/template-supported Skill.
- Validation strictness: lightweight review, standard validation, or rigorous forward-testing when available.
- Delegation preference: whether the user prefers optional subagent implementation when available and explicitly authorized.

### Preference Signals

Treat the following as possible `skill-designer` process preference signals:

- The user explicitly says "next time", "always", "don't do this again", or similar.
- The user corrects a general collaboration pattern rather than a target Skill technical detail.
- The user repeatedly chooses the same option across sessions.
- The user rejects a process pattern because it does not match their working style.

Do not treat a one-off target Skill requirement as a durable process preference unless the user frames it that way.

### Applying Preferences

Apply durable preferences when they affect how `skill-designer` clarifies, summarizes, confirms, hands off, or delegates work.

If a preference conflicts with the current user's explicit request, follow the current request.

If a preference might reduce reliability, briefly mention the tradeoff before applying it.

If a preference is ambiguous, ask whether it should be treated as durable or only for the current Skill design.

### Preference Summary

When preferences materially shape the process, summarize them briefly before handoff, for example:

"Process preferences applied: concise drafts, confirm before each module, and avoid creating files before the design canvas is approved."

Do not include process preferences in the target Skill design unless the user explicitly asks the target Skill to include them.

## Validation and Review

Use validation as a pre-handoff design review. Do not replace the official `skill-creator` validation workflow or structural validator.

Before handoff, review the design for clarity, reliability, scope control, resource fit, and readiness for implementation.

### Pre-Handoff Review Checklist

Check the Target Skill Design:

- Purpose is clear and specific.
- Trigger scenarios are realistic and distinct.
- Non-trigger boundaries are defined or intentionally unnecessary.
- Core workflow is ordered and actionable.
- Expected outputs are clear.
- Final effect or quality bar is understandable.
- Validation approach is defined.
- Resource plan is justified and minimal.
- Open questions are either resolved or explicitly marked for implementation.
- The design does not depend on hidden conversation context that is missing from the handoff summary.

Check the `skill-designer` process preferences:

- Process preferences are separated from target Skill requirements.
- Durable preferences are applied only to `skill-designer` behavior.
- Ambiguous preferences are confirmed or marked tentative.
- No process preference is accidentally written as a target Skill feature unless the user explicitly requested that.

### Blocking Issues

Do not proceed to handoff if:

- The Skill purpose is still vague.
- Trigger scenarios are missing.
- Workflow is not clear enough for another Codex instance to implement.
- Expected outputs are unknown.
- Validation approach is missing for a risky or user-facing Skill.
- The user is still deciding between materially different Skill directions.
- The handoff summary would require the implementer to infer critical design choices from missing context.

Ask focused follow-up questions instead of handing off with these gaps.

### Non-Blocking Risks

The following may be handed off if clearly flagged:

- Tentative resource choices.
- Optional assets or references.
- Minor naming uncertainty.
- Validation strictness that can be finalized during implementation.
- Open implementation details that do not change the Skill's purpose, trigger, workflow, or output.

### Handoff Review

Before presenting the handoff summary, briefly state whether the design is:

- Ready for implementation.
- Ready with flagged risks.
- Not ready; needs more clarification.

If not ready, ask only the next one to three questions needed to unblock the design.

## Iteration Workflow

Use iteration to improve either the target Skill design or the `skill-designer` process after real use. Keep these two improvement tracks separate.

### Feedback Classification

When the user reports a problem, first classify it:

- Target Skill issue: the created or updated Skill triggered incorrectly, missed a needed workflow, had unclear instructions, lacked resources, failed validation, or produced poor results.
- Skill Designer process issue: `skill-designer` asked too many or too few questions, summarized poorly, moved too fast, required too much confirmation, missed a user preference, or handed off before the design was clear.
- One-off task issue: the problem belongs only to the current Skill or artifact and should not change durable process behavior.

If classification is unclear, ask a short confirmation question.

### Updating the Target Skill Design

For target Skill issues, update the Target Skill Design canvas:

- Adjust purpose, boundaries, or trigger scenarios.
- Add non-trigger examples if triggering was too broad.
- Revise workflow steps if execution was unclear.
- Add or revise resource recommendations.
- Strengthen validation if failures reached the final output.
- Add open questions if the fix requires more user input.

Then produce a revised handoff summary for the official `skill-creator` workflow.

### Updating Skill Designer Process Preferences

For `skill-designer` process issues, update Skill Designer Process Preferences:

- Record the durable preference or anti-pattern.
- State when it should apply.
- State when it should not apply.
- Keep it out of the target Skill unless explicitly requested.

Examples:

- "Ask fewer questions per turn."
- "Do not create files until the module draft is approved."
- "Prefer compact handoff summaries unless I ask for detail."
- "When I correct a general process behavior, apply it in future skill-designer sessions."

### Iteration Triggers

Re-enter design review when:

- The target Skill fails a realistic use case.
- The user corrects the intended trigger scope.
- The target Skill needs new resources.
- The validation method missed an important failure.
- A process preference would change how future clarification or handoff should work.

### Iteration Output

After iteration, summarize:

- What changed in the Target Skill Design.
- What changed in Skill Designer Process Preferences, if anything.
- Whether a new handoff summary is needed.
- Whether official `skill-creator` implementation should update files.
- Any remaining risks or open questions.
