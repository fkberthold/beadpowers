# Beadpowers
Claude Code skills for [Beads](https://github.com/steveyegge/beads) based workflows. Largely inspired by [Superpowers](https://github.com/obra/superpowers) with beads specific modifications. 

## Why?
Superpowers writes its plans as markdown files, and those don't carry state
across sessions. Beads does. The original beadpowers replaced the plan file
with beads. This fork keeps the plan file as the source of truth for each
task's steps, and adds beads on top to track which tasks are open, claimed
or done.

## How it fits with superpowers

This fork no longer ships its own brainstorming. Superpowers keeps improving
its brainstorming and planning skills, and a copy here would fall behind. So
superpowers does the design and the plan, and beadpowers turns the plan into
beads:

1. `superpowers:brainstorming` works out what to build.
2. `superpowers:writing-plans` writes the plan file.
3. `beadpowers:create-beads` turns the plan into an epic and one task per plan task.
4. `superpowers:subagent-driven-development` or `superpowers:executing-plans` runs it. Each bead is claimed and closed as its task runs.

## Install
### Claude Code
Install [superpowers](https://github.com/obra/superpowers) first. Then register this marketplace:

```/plugin marketplace add fkberthold/beadpowers```

Then install the plugin from it:

```/plugin install beadpowers@beadpowers-dev```

## Skills

 - `create-beads`: turns a superpowers plan, or a design, into an epic and tasks.

## Updating
Skills update automatically when you update the plugin:

```/plugin update beadpowers```

## Licence
MIT License - see LICENSE file for details.