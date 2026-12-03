# agent-skills

**[github.com/promptingcompany/agent-skills](https://github.com/promptingcompany/agent-skills)**

Community skill packages for Claude Code and AI agents, maintained by Prompting Company.

## What are skills?

Skills are reusable instruction sets that extend what Claude can do inside Claude Code or claude.ai. Each skill lives in its own folder under `skills/` and ships with a `SKILL.md` agent prompt, `README.md` human docs, `INSTALL.md` setup notes, and `metadata.json`.

## Available skills

| Skill | Description |
|---|---|
| [analyze-experiment](skills/analyze-experiment/) | Turn a completed experiment iteration into a data dump, an evidence-backed report, and a branded PDF |
| [exa-cao-metric](skills/exa-cao-metric/) | Weekly or monthly tracker for a coding-agent prompt set: scores each run and writes a report with week-over-week deltas, deciding pages and citations |
| [generative-engine-optimization](skills/generative-engine-optimization/) | Agent simulation and GEO simulation prompt generation for AI visibility auditing |
| [prompting-company](skills/prompting-company/) | Replaced by [improve-agent-visibility](https://promptingcompany.com/SKILL.md); kept so existing installs update to a pointer |
| [setup-benchmark](skills/setup-benchmark/) | Guided head-to-head vendor benchmarks — key-isolated arms, gate-based grading, snapshots, and a receipts-first report |
| [setup-experiment](skills/setup-experiment/) | Interactive workflow to set up agent simulation experiments end-to-end |
| [signal-config](skills/signal-config/) | Generate YAML signal configs for agent simulation experiments |
| [skills-admin](skills/skills-admin/) | Open PRs and update installed skills in the agent-skills repository |

## Improve agent visibility

TPC's main skill, [improve-agent-visibility](https://promptingcompany.com/SKILL.md), gets a product seen, cited and recommended by AI agents and answer engines. It is published from promptingcompany.com, not from this repository. Install it with:

```bash
npx skills add https://promptingcompany.com --skill improve-agent-visibility -g
```

## Installing a skill from this repository

```bash
npx skills add promptingcompany/agent-skills --skill <skill-name> -g
```

Most skills' `INSTALL.md` also covers claude.ai and MCP server setup.

## Contributing

We welcome new skills and improvements to existing ones. See [CONTRIBUTING.md](CONTRIBUTING.md) for full guidelines.

Quick path:

1. [Fork the repo](https://github.com/promptingcompany/agent-skills/fork)
2. Create a branch: `git checkout -b skills/your-skill-name`
3. Add your skill under `skills/<your-skill-name>/` following the structure in [AGENTS.md](AGENTS.md)
4. Open a pull request against `main`

## License

[MIT](LICENSE)
