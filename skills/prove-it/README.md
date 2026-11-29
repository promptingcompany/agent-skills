# Prove It

Verify before claiming done: name the claim, run the smallest real check that could prove it wrong, show the evidence, and state exactly what was checked and what was not. A single-file habit skill for commits, pull requests and every "is it done?" moment.

## Workflows

| Workflow | Triggers |
|---|---|
| Prove It (name the claim, pick the smallest check, run it after the last edit, report scope and anything unverified) | "is it done", "did you actually test it", "ship it", "mark it complete", "the fix is in", "tests are green" |

## Install

```bash
mkdir -p ~/.claude/skills && cp -r skills/prove-it ~/.claude/skills/
```

See [`INSTALL.md`](INSTALL.md) for CLI, claude.ai and uninstall steps.

Upstream: [100x Engineer Skill](https://github.com/DeadInternetStudios/100x-engineer-skill) (MIT), where prove-it is the standalone single-file skill, v0.2.0.
