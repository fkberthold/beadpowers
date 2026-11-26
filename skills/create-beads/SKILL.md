---
name: create-beads
description: Use after superpowers:writing-plans saves a plan, to turn the plan into beads (an epic and one task per plan task). Also use when you have a design or requirements and need beads for implementation.
---

# Creating Beads

Convert a plan or design into beads. Verify `bd` is installed first or **STOP**.

## From a superpowers plan

This is the main path. superpowers:writing-plans saves a plan to
`docs/superpowers/plans/YYYY-MM-DD-<feature>.md`. Turn it into beads before
execution starts, so the work is tracked across sessions.

1. Read the whole plan file.
2. Create the epic. Title it from the plan's `# [Feature Name] Implementation Plan`
   heading. Put the plan's **Goal** line and the plan path in the description.
3. Create one child task per `### Task N: [Component Name]` heading, in order.
   Don't copy the task's steps into the bead. The plan stays the source of
   truth, and the bead points at it.
4. Add a dependency for each task that needs an earlier task's outcome. Leave
   independent tasks unlinked so `bd ready` shows them together.
5. Copy the plan's **Global Constraints** into the epic description, if the plan
   has them.

```bash
bd create "<Feature Name>" --type epic \
  -d "Goal: <Goal line>
Plan: docs/superpowers/plans/<file>.md
Constraints: <Global Constraints, if any>"

bd create "Task 1: <Component Name>" --parent <epic-id> \
  -d "Plan: docs/superpowers/plans/<file>.md, section 'Task 1: <Component Name>'
Files: <files the task lists>"

bd dep add <task-2-id> <task-1-id>   # task 2 needs task 1's outcome
```

Then execute with superpowers:subagent-driven-development or
superpowers:executing-plans, as the plan's handoff recommends. Claim each
task's bead when you start it (`bd update <id> --claim`) and close it when its
steps pass (`bd close <id> --reason "..."`). Close the epic when every task is
closed.

## From a design or requirements

When there is no plan file, write the task content into the beads directly.

**Multi-task features:** Epic + child tasks
```bash
bd create "Feature Name" --type epic -d "Goal and design summary"
bd create "Task 1" --parent <epic-id> -d "What to do, files to touch"
```

**Small features:** Standalone tasks
```bash
bd create "Task title" -d "Description"
```

**Epic or one bead?** When you have 2 or more candidate items, ask if they're
*independent*: no shared files and no sequential dependency.

- **Independent:** sibling tasks under one epic. `bd ready` shows them together, so an executor can run them in parallel.
- **Coupled:** a single bead with steps. Splitting them only adds dependency edges to manage.

Default to one bead when unsure. Splitting a bead later is cheaper than merging two.

### Task guidelines

- Bite-sized: 2 to 5 minutes each
- Exact file paths
- Specific code or commands (not "add validation")
- TDD: test first, implement, commit

### Task description format

```
Goal: What this accomplishes
Files: exact/paths/here
Steps: 1. Write test 2. Implement 3. Verify
Acceptance: Tests pass, no regressions
```

## After creating

```bash
bd list --parent <epic-id>  # Show tasks
bd ready                    # Find unblocked work
```
