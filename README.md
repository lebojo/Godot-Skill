# Godot-Skill

My take on building games with Godot 4.4+ (Personal opinion), packaged as a reusable
[Agent Skill](https://docs.claude.com/en/docs/claude-code/skills) for Claude Code and other AI assistants.

It defines conventions for Godot projects: scenes over code, multiplayer with `MultiplayerSynchronizer`,
self-freeing sound effects, game backend database migrations, animation retargeting traps,
and comment-free, self-explanatory GDScript.

## Installation

Symlink (recommended, so updates to this repo apply right away) or copy the skill folder into a skills directory.
Run these from the root of this repo:

```bash
# Available in all projects
mkdir -p ~/.claude/skills
ln -sfn "$PWD/godot-conventions" ~/.claude/skills/godot-conventions

# Or scoped to a single project
mkdir -p /path/to/project/.claude/skills
cp -R godot-conventions /path/to/project/.claude/skills/
```

The skill loads automatically whenever an AI writes, edits, or reviews GDScript, scenes, or resources.

## Structure

```
godot-conventions/
└── SKILL.md    # the skill (YAML frontmatter + guidelines)
```
