---
name: using-beadpowers
description: Use when starting any conversation - establishes how beadpowers fits with superpowers for planning work as beads
---

beadpowers adds beads tracking to the superpowers planning flow. Superpowers
does the design and the plan. beadpowers turns the plan into beads.

## The flow

1. `superpowers:brainstorming` to work out what to build.
2. `superpowers:writing-plans` to write the plan file.
3. `beadpowers:create-beads` to turn the plan into an epic and one task per plan task.
4. Execute with `superpowers:subagent-driven-development` or `superpowers:executing-plans`. Claim and close each bead as its task runs.

Skip step 3 only when the project has no `.beads` directory.

## Available skills

- `beadpowers:create-beads`: turn a superpowers plan, or a design, into beads

Use the `Skill` tool with the `beadpowers:` prefix.
