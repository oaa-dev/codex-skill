---
name: kg
description: Maintain a project's Knowledge Garden and use its documented modules, past fixes, and critical patterns during development. Use for Knowledge Garden setup, capture, lookup, planning, implementation, review, audits, and browser tests, or development in a project already using docs/knowledge. Does not initialize a knowledge base for unrelated coding requests.
---

# Knowledge Garden for Codex

Use a project's `docs/knowledge/` to connect development with verified past solutions.
This is a Codex adaptation of the Claude Knowledge Garden 0.6.0 workflows.

## Select a workflow

Invoke as `$kg <mode> <details>`, or infer the mode from the user's request.
The mode and input are ordinary instructions, not a registered slash command or CLI.
Load only the selected workflow and the references it needs. All paths in this table
are relative to this skill directory.

| Mode | Read | Outcome |
|---|---|---|
| setup | [Setup](references/skills/setup/SKILL.md) | Stack schema, knowledge directories, local config |
| generate-module-docs | [Generate modules](references/commands/generate-module-docs.md), then [Module docs](references/skills/module-docs/SKILL.md) | Module maps traced from source references |
| compound | [Capture entrypoint](references/commands/compound.md), then [Knowledge docs](references/skills/knowledge-docs/SKILL.md) | A verified problem, root cause, and solution |
| reindex | [Knowledge index](references/skills/knowledge-index/SKILL.md) | Rebuilt lookup index |
| ask | [Ask](references/skills/ask/SKILL.md) | Evidence-backed answers; optional saved answer |
| brainstorm | [Brainstorm](references/commands/brainstorm.md) | Options and a saved brainstorm |
| plan | [Plan](references/commands/plan.md) | A saved implementation plan |
| work | [Work](references/commands/work.md) | Implemented and verified tasks |
| quickfix | [Quickfix](references/skills/quickfix/SKILL.md) | A small fix informed by past issues |
| review | [Review](references/commands/review.md) | Findings about a diff |
| audit | [Audit](references/skills/audit/SKILL.md) | Findings about the existing codebase |
| playwright-test | [Browser tests](references/skills/playwright-test/SKILL.md) | Project-convention E2E tests and results |
| knowledge-insights | [Insights](references/skills/knowledge-insights/SKILL.md) | Patterns across captured solutions |
| knowledge-prune | [Prune](references/skills/knowledge-prune/SKILL.md) | Cleanup candidates and approved actions |

Internal workflows `module-docs`, `knowledge-docs`, and `knowledge-index` can also be
selected directly; use their corresponding references above.

For ordinary development in a project with an existing Knowledge Garden, read the
[learnings lookup procedure](references/learnings-researcher.md) and apply relevant
findings to the requested work. Do not automatically run setup, audits, or cleanup.
Capture only resolved, verified problems when the user requests capture; otherwise
suggest `compound` when it would be useful.

## Codex execution conventions

These conventions govern all bundled workflows:

- Resolve bundled `references/` and `assets/` paths against this skill directory.
  Resolve `docs/knowledge/`, `kg.local.md`, source paths, and generated output against
  the target project root. Links inside references are relative to that reference.
  Generated-document example links are relative to the generated document.
- References to another named skill or workflow mean read its bundled reference and
  perform it directly. They do not depend on another installed skill or plugin.
- `Read`, `Write`, `Edit`, `Glob`, `Grep`, and `Bash` in the references describe
  operations, not callable tool names. Use the available filesystem/shell tools;
  prefer `rg` and `rg --files` for searches and scoped patches for edits.
- Perform learnings research directly using `references/learnings-researcher.md`.
  No named Claude agents or model overrides are required. Use serial work unless
  the user selects parallel execution and available tools and active instructions
  permit it. Do not treat mention of an agent as authorization to delegate.
- Ask needed questions in the available conversation interface. A reference cannot
  enable a tool or change collaboration mode. Use an available task tracker or a
  concise progress list instead of assuming a particular planning tool exists.
- Follow active instructions and applicable `AGENTS.md` first. Read `CLAUDE.md` as
  additional project context when present. Project-specific critical patterns and
  consistent existing practice precede the bundled stack rules. Read
  [rule precedence](references/rules/README.md) before applying a stack ruleset.
- Existing user authorization governs workflow confirmation steps. Do not request
  approval again for actions already authorized. Commit only when authorized;
  do not let a commit prompt block remaining authorized implementation work.
- A review or audit does not authorize fixes or publication of findings. Audit
  report files are the documented output; application source remains unchanged.
  Use existing Playwright configuration and dependencies; ask before actions beyond
  the requested scope. Never claim tests passed without executing them.
- Keep the existing `docs/knowledge/` schema, layout, and legacy local config
  compatible. Do not overwrite established knowledge or reset configuration.

## Port scope

The references preserve the upstream schemas, templates, and workflow structure.
This first port does not redesign stack detection, index extraction, documentation
change detection, stack rules, or confirmation flows. Those are follow-up work;
see the package README for the known limitations. Codex execution conventions above
are compatibility adaptations, not a new development policy.
