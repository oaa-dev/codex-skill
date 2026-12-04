# Knowledge-Guarded Work Execution

Execute a plan or task systematically with knowledge guardrails that surface relevant learnings before touching each module.

<instructions>

## Phase 1: Knowledge Context

Surface relevant institutional knowledge -- but only if there's knowledge to surface.

1. **Read the work input.** If the workflow input points to a file (plan, spec, or todo), read it fully. Otherwise treat the workflow input as the task description.

2. **Quick-check the index.** Read the first 10 lines of `docs/knowledge/index.md`.
   - **If not found:** suggest running `$kg setup`. STOP.
   - **If both `<!-- Solutions: 0 -->` and `<!-- Modules: 0 -->`:** skip to Phase 2. No knowledge to surface.
   - **Otherwise:** proceed to step 3.

3. **Retrieve relevant learnings.** Perform the learnings lookup directly using the work context:

   Read `references/learnings-researcher.md` from this skill and perform that lookup directly for the current task. Use its results as the knowledge context.

4. **Use response.** Use the retrieved learnings, watch-outs, critical patterns, and module context for Phase 2.

## Phase 2: Task Breakdown & Dependency Analysis

1. **Parse tasks.** Break the work into discrete, ordered tasks. If the input is a plan file, extract steps directly from it.

2. **Annotate file scope.** For each task, identify which files it will create or modify:
   - Extract file references from the plan (paths, module names, component names)
   - If the plan doesn't specify files, infer from task descriptions using Glob/Grep to locate relevant code

3. **Build dependency graph.** Analyze tasks for dependencies:
   - **Explicit ordering**: task descriptions that say "after X", "requires Y", "once Z is done"
   - **Data dependencies**: task B uses a type/function/export that task A creates
   - **File overlap**: if two tasks modify the same file, they MUST be sequential (never parallel)

4. **Form parallel waves.** Group tasks into waves of independent work:
   - **Wave 1**: tasks with no dependencies (can all run in parallel)
   - **Wave 2**: tasks that depend only on Wave 1 tasks
   - **Wave N**: tasks that depend only on tasks in earlier waves
   - Tasks within a wave have zero dependencies on each other and zero file overlap

5. **Create task list.** Use the available task tracker (or a concise progress list) to track progress:
   - Each task should be small enough for one commit
   - Include wave assignment and file scope per task
   - Flag tasks that touch modules with documented issues

6. **Present execution plan.** Show the user the wave structure:

   ```
   ## Execution Plan

   **Wave 1** (parallel - N tasks):
   - Task A: [description] → files: [list]
   - Task B: [description] → files: [list]

   **Wave 2** (parallel - N tasks, after Wave 1):
   - Task C: [description] → files: [list]

   **Wave 3** (serial - depends on Wave 2):
   - Task D: [description] → files: [list]
   ```

   Ask the user:
   - **Parallel mode** (recommended when 2+ tasks in any wave): dispatch independent tasks as parallel agents
   - **Serial mode**: execute all tasks one at a time (classic behavior)

   If all tasks are in a single wave chain (every task depends on the previous), skip the question and use serial mode automatically.

## Phase 3: Execute Tasks

**Before starting any task**, snapshot the current HEAD so Phase 4 can diff against it:
```bash
WORK_BASELINE=$(git rev-parse HEAD 2>/dev/null || echo "no-git")
```

### Serial Mode

Use when the user chooses serial, or when all tasks are dependent.

For each task in order:

0. **Load the coding rules once**, before the first task: read `references/rules/` (relative to this skill) for the
   stack in `kg.local.md` — or `knowledge-garden.local.md` for projects set up before 0.4.0 —
   loading `laravel.md`, `nextjs.md`, or both. Skip for a `generic` stack. They stay in context for
   every task in the run.

1. **Apply knowledge context.** Cross-reference this task's module/component against the learnings and module context produced by the lookup in Phase 1. Note any relevant gotchas before starting.

2. **Execute the task.** Implement the change following established patterns and knowledge guardrails.

3. **Verify.** Run relevant tests or checks after each task:
   ```bash
   # Run tests if available
   # Lint if configured
   # Type-check if applicable
   ```

4. **Commit incrementally.** After each completed task, suggest a commit with a descriptive message. Ask the user if they want to commit now or continue.

5. **Update progress.** Mark the task as complete in the todo list.

### Parallel Mode

Use only when the user chooses parallel execution, delegation is allowed by the active
instructions, and agent tools are available. Otherwise use Serial Mode.

For each dependency wave, give each worker its task, exclusive file scope, relevant knowledge,
and applicable project rules. Workers implement and verify within their scope; they do not
commit, ask the user questions, or spawn agents. Collect results, inspect the combined changes,
and run the project's integration checks before moving to the next wave. Present results and
ask whether to commit the wave or continue, respecting existing authorization.

## Phase 4: Auto-Maintain Knowledge Base

After all tasks are complete, the AI assesses the work and auto-maintains the knowledge base. Uses `$WORK_BASELINE` captured at the start of Phase 3.

### Step 1: Summarize Work

Summarize the work completed: tasks done, files changed, any knowledge-backed decisions made during execution.

### Step 2: Detect Structural Changes (auto, silent)

Compare against the pre-work baseline to find structural changes:

```bash
git diff --name-status $WORK_BASELINE HEAD
```

If not in a git repo or no commits were made, skip to Step 3.

**Trigger module docs regeneration if ANY of these are true:**
- New files added (`A`) in module directories (models, controllers, services, repositories, pages, components)
- Files renamed (`R`) or deleted (`D`) in module directories
- New migration files added
- New route files added

If triggered, follow `references/skills/module-docs/SKILL.md` for the affected modules,
then `references/skills/knowledge-index/SKILL.md` to rebuild the index. Complete this directly
before reporting; do not assume background agents exist.

If not triggered: skip silently.

### Step 3: Recommend Knowledge Capture (if warranted)

Review the work execution (the full Phase 3) for signals of non-trivial problem-solving.

**Recommend running `$kg compound` if 2+ of these signals are present:**
- Errors were encountered and resolved during execution (failed tests, runtime errors, unexpected behavior)
- Multiple attempts were needed to get something working (debugging loops, reverts, retries)
- The root cause was different from the initially suspected cause
- The fix required reading framework source code or documentation to understand internal behavior
- A non-obvious workaround was needed (not just following established patterns)

**Skip entirely if ALL of these are true:**
- All tasks completed on first attempt without errors
- Changes were straightforward (adding new files, simple CRUD, following documented patterns)
- No debugging or investigation was needed

If signals detected, **recommend** (don't auto-run) with a one-line summary of what would be documented:

```
Tip: This session hit [brief description of the non-trivial problem].
Run $kg compound to capture it while the context is fresh.
```

This keeps the user in control -- they decide whether to spend the time documenting. The AI just makes sure they don't forget.

### Step 4: Report

```
## Work Complete

**Tasks:** N completed
**Files changed:** [list]
**Knowledge maintenance:**
- Module docs: [updating in background for X, Y | no structural changes]
- Knowledge capture: [recommended -- see above | not needed]
```

## Arguments

- the workflow input (required): path to a plan file, task description, or inline specification.

</instructions>
