# Knowledge Garden for Codex

Codex port of the local `claude-skill/plugins/kg` Knowledge Garden 0.6.0.
The package contains one discoverable skill with separate workflow references,
including all 7 upstream commands and 10 upstream skills, the learnings lookup,
Laravel/Next.js rules, scanning guides, audit checklists, and capture templates.
The upstream MIT license and copyright are retained in `kg/LICENSE`.

## Install

Copy the complete `kg` folder into your Codex skills directory
(usually `~/.agents/skills/`). Restart the Codex session to load the new skill.
This repository copy is the source package; creating it does not install it.

## Use

Invoke in Codex chat as `$kg <mode> <details>`. For example:

```text
$kg brainstorm Add order cancellation
```

```text
$kg setup
$kg generate-module-docs
$kg ask How does checkout work?
$kg plan Add order cancellation
$kg work docs/plans/<plan-file>.md
$kg quickfix Fix the order status label
$kg review
$kg audit security
$kg compound
$kg reindex
```

The entrypoint lists every supported mode. Existing `docs/knowledge/` files,
`kg.local.md`, and the legacy `knowledge-garden.local.md` remain usable.
The skill loads only relevant workflow references. Claude tool allowlists,
plugin environment variables, slash commands, and named-agent calls are replaced
with Codex execution conventions. No Claude plugin installation is required.
No model is pinned and delegation is optional.

## Deferred enhancements

This is the baseline port. Keep these follow-up changes separate so they can be
reviewed against the original behavior:

- Streamline confirmation and commit prompts while respecting existing authorization.
- Include staged, unstaged, and untracked changes in documentation refresh detection;
  the upstream workflow compares commits and skips refresh when no commits were made.
- Parse complete frontmatter and module tables instead of fixed line limits.
- Make stack rules configurable for each project's architecture and dependencies.
- Detect Laravel from actual framework evidence instead of any `composer.json`.

The structural validator does not prove development effectiveness. Trial the skill
on a real project before relying on its generated knowledge and findings.
