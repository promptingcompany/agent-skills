# Installation Guide

## Claude Code (CLI)

```bash
cp -r skills/prove-it ~/.claude/skills/
```

Claude Code picks up skills from `~/.claude/skills/` automatically. The skill activates on a trigger phrase (see `SKILL.md`).

Other agents (Cursor, Codex and similar): copy the same `prove-it` folder into that agent's skills directory instead. The skill is a single Markdown file, so it also works pasted as project knowledge.

## claude.ai (Project Knowledge)

1. Open your Project in claude.ai
2. Go to **Project Knowledge > Add content**
3. Paste the contents of `SKILL.md`

## Uninstalling

```bash
rm -rf ~/.claude/skills/prove-it
```

Nothing else to remove: the skill ships no scripts, config or dependencies.
