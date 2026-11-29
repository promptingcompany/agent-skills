# Installation Guide

## Claude Code (CLI)

```bash
mkdir -p ~/.claude/skills && cp -r skills/prove-it ~/.claude/skills/
```

Claude Code picks up skills from `~/.claude/skills/` automatically. The skill activates on a trigger phrase (see `SKILL.md`). The `mkdir -p` makes the skills folder on a fresh install, so the copy lands in `~/.claude/skills/prove-it`.

## Other agents

The author uses this skill in Claude Code and Cursor. The folder is a plain `SKILL.md` skill, so any app that loads `SKILL.md` folders can take it from the folder it reads:

| Agent | Folder | Status |
|---|---|---|
| Cursor | `~/.cursor/skills/` or `~/.agents/skills/` | used by the author of the upstream skill |
| Codex | `~/.codex/skills/` or `~/.agents/skills/` | folder from its docs, not tested |

Copy the same `prove-it` folder there, the same way as above with that folder in place of `~/.claude/skills`.

## claude.ai (Project Knowledge)

1. Open your Project in claude.ai
2. Go to **Project Knowledge > Add content**
3. Paste the contents of `SKILL.md`

## Uninstalling

```bash
rm -rf ~/.claude/skills/prove-it
```

Nothing else to remove: the skill ships no scripts, config or dependencies.
