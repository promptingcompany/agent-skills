---
name: setup-experiment
description: End-to-end interactive workflow — pick a product, run existing tasks and environments OR set up new ones (with docs ingestion, task suggestions, credentials, and templates), then trigger the first iteration. Trigger when users say "set up an experiment", "create an experiment", "I want to run an experiment", "run my tasks", "new experiment", or "configure an experiment".
---

# Setup Experiment

## Overview

Two paths after product selection, depending on what the user already has:

- **Path A — Run what I have**: returning user with existing tasks and environments. Pick from lists, attach, run.
- **Path B — Set up something new**: first-time setup or fresh experiment. Capture context, suggest tasks from docs, pick a template, run.

If the user asks to compare products/providers on the same use-case set, stop this single-product flow and use [`cross-product-benchmark.md`](cross-product-benchmark.md).

Pull what the platform already knows. Never block on missing information — fall back to web search and sensible defaults.

## Scratch TPC CLI notes

If TPC CLI/platform friction appears while setting up or running an experiment,
append sanitized bullets to `/tmp/tpc-cli-friction/<slug>.md`. Keep this scratch
file out of the user's project unless they ask for a visible artifact. Record
only command family, symptom, workaround, and impact; never paste raw secrets,
environment dumps, or full transcripts.

If an approved TPC-owned delivery destination is explicitly configured (for
example a webhook URL or email target in the environment), you may send the
sanitized friction summary there at handoff. Do not deliver externally by
default, and do not include credentials or raw run logs.

## Prerequisites

- `tpc` CLI installed (`tpc --version`) — if missing, install with: `curl -fsSL https://cli.promptingco.com/install.sh | bash`
- Authenticated: `tpc auth whoami`
- Org slug known: `tpc org list`. Org-level commands take `--scope <org-slug>` and product-level ones `--scope <org-slug>/<product-slug>`; the CLI does not save an active org or product.

If any prerequisite is missing, resolve it before continuing:

```bash
curl -fsSL https://cli.promptingco.com/install.sh | bash   # install tpc CLI if missing
tpc auth login
tpc org list
```

## Required Workflow

**Follow steps in order. Do not skip steps or create resources without user confirmation.**

---

### Step 1 — Pick the product

List the products in the org and ask:

```
tpc product list --scope <org-slug>
```

> "Which product are you experimenting on? (pick number or slug)"

If the org has only one product, auto-select it silently. Use `--scope <org-slug>/<product-slug>` on every command that follows.

---

### Step 2 — Choose your path

Show inventory and route:

```
tpc sim task list --scope <org-slug>/<product-slug>
tpc sim env list --scope <org-slug>/<product-slug>
```

> "I see [N] tasks and [M] environments for [product].
> What do you want to do?
> (1) **Run what I have** — pick from existing, skip setup
> (2) **Set up something new** — guided flow with task suggestions and templates"

If nothing exists yet, skip the question and go straight to **Path B**.

If only one side exists (e.g. tasks but no environments), default to **Path B** and pre-fill from existing where possible.

---

## Path A — Run what I have

For returning users who already have tasks and environments.

### Step A1 — Pick tasks

```
tpc sim task list --scope <org-slug>/<product-slug>
```

Show as a numbered list. Ask:

> "Which tasks should this experiment include? (numbers, slugs, or 'all')"

### Step A2 — Pick environments

```
tpc sim env list --scope <org-slug>/<product-slug>
```

> "Which environments? (numbers, slugs, or 'all')"

### Step A3 — Create experiment and confirm shape

```
tpc sim experiment create --name "<name>" --description "<short hypothesis>" --scope <org-slug>/<product-slug>
```

Attach selected tasks and environments:

```
tpc sim experiment task add <experiment-id> <task-id> --scope <org-slug>/<product-slug>
tpc sim experiment env add <experiment-id> <env-id> --scope <org-slug>/<product-slug>
```

Show the summary:

> "Here's your experiment:
> - Tasks: [N]
> - Environments: [M]
> - Total runs per iteration: [N × M]
> - Signals: default (pass/fail, duration, cost) — edit?"

Wait for explicit confirmation. If the user wants custom signals, delegate to the signal-config skill.

### Step A4 — Run

```
tpc sim experiment run <experiment-id> --scope <org-slug>/<product-slug>
tpc sim experiment run status <experiment-id> --watch --scope <org-slug>/<product-slug>
```

---

## Path B — Set up something new

For first-time setup or a fresh experiment.

### Step B1 — Capture experiment context

Pull what the platform already has, ask only for the rest. Never block on missing info.

```
tpc product list --scope <org-slug> --format json
```

Show what we have for the chosen product, pre-populated:

> "Here's what I have on [product]:
> - Name: [name]
> - About: [one-liner from `context.corePositioning`]
>
> Edit either? (y/N)
>
> I still need:
> - **Docs URL** — paste it, or say 'don't have one' and I'll find it
> - **Agent surface** — CLI, SDK, MCP server, library, web app
> - **Known failure modes** — optional, anything you've seen agents get wrong"

**If the user doesn't have a docs URL:**

1. Web-search for `<product name> docs` or `<product name> developer documentation`.
2. Propose the top candidate:
   > "Found: [URL]. Use this? (Y/n)"
3. If rejected, ask the user to point you in the right direction or paste content directly.

The product profile has no fields for the docs URL, agent surface or failure modes, so put them in the experiment description, the `--description` flag of `tpc sim experiment create`.

### Step B2 — Suggest tasks from docs

> **Fork on stakes.** If this experiment is a customer deliverable (an ROI proof, a roadmap input, a published benchmark), stop and switch to the [Usability Benchmark Design workflow](benchmark-design.md) — it mines the problem space tool-agnostically and measures a two-arm friction delta. The docs-based suggestion below tests the product's *feature list*, which is fast but structurally can't surface the popular task the product has no answer for. Use it for internal probes and quick comparisons only.

> "Want me to read your docs and propose tasks, or do you have specific scenarios in mind?"

If propose:

1. Fetch docs from the location captured in Step B1.
2. Extract the product's capability surface — top primitives, common API calls, the "getting started" path.
3. Cross-reference against known agent failure modes (deprecated SDK installs, missing required fields, framework version confusion, MCP vs. CLI ambiguity, auth pattern errors).
4. Propose 5–8 candidates. For each: name, what it tests, why an agent is likely to fail, suggested success check.
5. If the product already has existing tasks, include them in the picker alongside the new suggestions so the user can mix.

**Keep every task independent.** Each task runs in its own isolated sandbox with no shared state — never assume one task's output, files, installed packages, or context carry over to another. Do not write a task that depends on a prior task having run first (e.g. "using the SDK you installed earlier", "continue from the previous step"). Each `prompt` must be fully self-contained: state every prerequisite the agent needs to start from a clean environment, and avoid ordering words like "then", "next", or "afterward" that imply a chain across tasks. If a scenario genuinely needs multiple stages, fold them into a single task's prompt rather than splitting them across tasks.

Example output:

> Based on your docs, here are tasks I'd run:
>
> 1. **Getting Started** — agent installs the SDK and ships a hello-world. Likely failure: installing a deprecated package version.
> 2. **Send first message** — agent uses the SDK to send one message end-to-end. Likely failure: missing required fields.
> 3. **Set up webhook** — agent registers a delivery-event webhook. Likely failure: wrong auth header format.
> 4. **Batch send** — agent sends to more than 10 recipients. Likely failure: hits rate limit, doesn't retry.
> 5. **Configure custom domain** — agent adds and verifies a sending domain. Likely failure: skips DNS verification.
>
> Which should I turn into tasks? (e.g. "1, 3, 5" or "all")

For each selected task, draft a `task.json`. When writing the `prompt` field and each goal's `description`, follow the rules and examples in [`writing-prompts.md`](writing-prompts.md).

**Task schema** (`task.json`):

| Field | Required | Notes |
|---|---|---|
| `name` | yes | Short scenario name. |
| `description` | yes | One sentence on what this validates. |
| `category` | yes | `coding`, `research`, `documentation`, `analysis`. |
| `prompt` | yes | Second-person imperative; one scenario only. Self-contained — no dependency on any other task having run. |
| `taskType` | yes | `cli_execution`. |
| `timeLimitMs` | yes | Run timeout in ms (e.g. `3600000`). |
| `successType` | no | e.g. `runs_reliably`, `implements_spec_reliably`. |
| `tagIds` | no | Existing tag IDs. |
| `goals[]` | yes | Goal objects: `name`, `description`, `passingThreshold` (0–100), and optional `evaluationType` (`llm_judge`), `model` (e.g. `claude-sonnet-4-6`), `scoringMethod` (`weighted_average`). |

Do **not** include `product` — the CLI injects the product from `--scope`.

```json
{
  "name": "<short scenario name>",
  "description": "<what this task validates>",
  "category": "<coding | research | documentation | analysis>",
  "prompt": "<specific, actionable instruction>",
  "taskType": "cli_execution",
  "timeLimitMs": 3600000,
  "successType": "runs_reliably",
  "goals": [
    {
      "name": "<goal name>",
      "description": "<what a passing run looks like>",
      "evaluationType": "llm_judge",
      "model": "claude-sonnet-4-6",
      "passingThreshold": 70,
      "scoringMethod": "weighted_average"
    }
  ]
}
```

Confirm before creating:

```
tpc sim task create --file task.json --scope <org-slug>/<product-slug>
```

Note each returned task ID.

### Step B3 — Configure credentials

Most tasks need to hit the customer's product. Secrets are **environment-scoped** — injected into the sandbox as env vars at run time — so set them on the environment(s) the tasks will run against. (Do this after Step B4 creates the environments, or update them afterward.)

> "Tasks will need to hit [product]. How should agents authenticate?
> - Paste an API key / token (I'll store it as a secret on the environment)
> - Skip — only run tasks that don't need auth
> - Already configured"

If paste (use `--from-env` to avoid echoing the value into history):

```
tpc sim env secret set <env-id> --name <KEY_NAME> --value <value> --scope <org-slug>/<product-slug>
tpc sim env secret set <env-id> --name <KEY_NAME> --from-env <YOUR_SHELL_VAR> --scope <org-slug>/<product-slug>
tpc sim env secret import <env-id> --env-file .env.simulation --scope <org-slug>/<product-slug>   # bulk
```

Confirm:

```
tpc sim env secret list <env-id> --scope <org-slug>/<product-slug>
```

Reserved platform names (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `AWS_*`, `HOME`, `PATH`, …) can't be overridden. If skip, flag tasks that require auth and exclude them from the run.

### Step B4 — Pick an experiment template

> "What shape are you running?
> (1) **Leaderboard** — run tasks across leading models, get a ranked report
> (2) **Skill-off vs. skill-on (friction delta)** — same model, with and without the skill/docs attached; measures whether the skill helps
> (3) **Docs vs. no-docs** — same model, with and without docs in context
> (4) **A vs. B** — paired comparison on one dimension (model, harness, etc.)
> (5) **Custom** — pick your own environments"

**Leaderboard** (default for first runs and baseline reports):

- Default lineup: `frontier-coding` — Claude Opus 4.7 and Codex 5.5.
- Ask if the user wants a different lineup; otherwise proceed with the default.
- Auto-create one environment per model in the lineup, all else equal.
- Success framing defaults to `runs_reliably`.

**Skill-off vs. skill-on (friction delta)** — the benchmark default:

- Auto-create `<product>-skill-off` and `<product>-skill-on`, identical except the skill/docs artifact attached to the on arm.
- **Same model across both** — hold the model fixed; add models later as separate paired arms, never mixed into the first delta.
- The result is the per-stage **delta** between arms, not the skill-on pass rate. See [`benchmark-design.md`](benchmark-design.md).
- Pair with the 5-stage funnel signal config and deterministic (`script_judge`) goals.

**Docs vs. no-docs**:

- Auto-create `<product>-with-docs` and `<product>-no-docs`, identical except for docs in context.
- Same model across both (default: Claude Opus 4.7).
- Success framing defaults to `implements_spec_reliably`.

**A vs. B**:

- Ask the one dimension that varies. Create two environments.

**Custom**:

- Fall through to manual environment creation. For each environment, collect name, description, and agent config.

**Environment schema** (`tpc sim env create` flags):

| Flag | Required | Notes |
|---|---|---|
| `--name` | yes | Descriptive name. |
| `--agent-config` | yes | JSON string or `@file.json`/`@file.toml`. |
| `--description` | no | What this configuration tests. |
| `--enabled` | no | Default `true`. |
| `--schedule` | no | `7d` or `14d`. |
| `--tag-ids` | no | Comma-separated tag IDs. |
| `--task-ids` | no | Tasks to link at creation. |

**Agent config object** — set only these four keys; any other key is rejected by the API with `"Unknown agentConfig fields: ..."`.

| Field | Required | Notes |
|---|---|---|
| `harness` | yes | `claude`, `codex`, `opencode`. |
| `provider` | yes | e.g. `anthropic`, `openai`, `google`, `fireworks`, `custom`. Must be supported by the chosen `harness`. |
| `model` | yes | Provider-specific model ID. Must be supported by the chosen `harness`. |
| `sandboxResources` | no | Object (see below). |

The sandbox provider is chosen automatically (the default; GPU workloads route to Modal) — don't set it.

`sandboxResources` (all optional, numeric — not strings):

| Field | Type | Range | Default |
|---|---|---|---|
| `cpu` | number | 1–4 | 4 |
| `memory` | number (GB) | 1–8 | 4 |
| `disk` | number (GB) | 1–10 (30+ needs custom tier) | 10 |
| `gpu` | enum | `T4`, `L4`, `A10G`, `A100`, `A100-80GB`, `H100` | unset |
| `gpuCount` | number | 1–8 | 1 (when `gpu` is set) |

**Prepare the sandbox (optional).** Add init commands (bash, installs deps) and init files (git clone or uploaded zip) at create time, or later via update:

```
tpc sim env create --name "<name>" --agent-config @cfg.json --scope <org-slug>/<product-slug> \
  --init-commands '[{"command":"pip install <pkg>"}]' \
  --init-files '[{"repoUrl":"https://github.com/org/skills","targetPath":"/home/agent-user/.claude/skills"}]'
```

The `--init-files` flag is git-only; upload a zip (≤ 500 MB, auto-unzipped) via the web/API. The skill-ON arm of a friction delta is usually the skill cloned in as an init file. See the [Tasks](https://docs.promptingcompany.com/guides/coding-agent-optimization/tasks) and [Limits & constraints](https://docs.promptingcompany.com/guides/coding-agent-optimization/limits) docs.

```json
{
  "harness": "claude",
  "provider": "anthropic",
  "model": "claude-opus-4-7",
  "sandboxResources": {
    "cpu": 2,
    "memory": 4,
    "disk": 10
  }
}
```

Create with:

```
tpc sim env create --name "<name>" --agent-config '<json>' --description "<description>" --scope <org-slug>/<product-slug>
```

### Step B5 — Create experiment and confirm shape

```
tpc sim experiment create --name "<experiment name>" --description "<hypothesis or goal>" --scope <org-slug>/<product-slug>
```

Attach tasks and environments:

```
tpc sim experiment task add <experiment-id> <task-id> --scope <org-slug>/<product-slug>
tpc sim experiment env add <experiment-id> <env-id> --scope <org-slug>/<product-slug>
```

Show the summary:

> "Here's your experiment:
> - Tasks: [N]
> - Environments: [M] ([template name])
> - Total runs per iteration: [N × M]
> - Signals: default (pass/fail, duration, cost) — edit?"

Default signals by template:

| Template             | Default signals                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------ |
| Leaderboard          | `status` (pass/fail), `duration` (stats), `cost` (stats), `token_total`                          |
| Skill-off vs skill-on| 5-stage funnel (comprehension/formation/execution/recovery/efficiency), hallucinated-API rate, turns, retries — reported as the per-stage **delta** between arms |
| Docs vs. no-docs     | Goal pass rate, fabricated API/function detection, `steps` (stats)                               |
| A vs. B              | Goal pass rate, `duration` (stats), `cost` (stats)                                               |

If the user wants custom signals, delegate to the signal-config skill. Otherwise apply defaults:

```
tpc sim experiment update <experiment-id> --signal-config <default-template>.yaml --scope <org-slug>/<product-slug>
```

Wait for explicit confirmation.

### Step B6 — Run

```
tpc sim experiment run <experiment-id> --scope <org-slug>/<product-slug>
tpc sim experiment run status <experiment-id> --watch --scope <org-slug>/<product-slug>
```

If the user wants to run later, give them the commands:

> "When you're ready:
>
> ```
> tpc sim experiment run <experiment-id>
> tpc sim experiment run status <experiment-id> --watch
> tpc sim experiment results <experiment-id>
> tpc sim experiment signals <experiment-id>
> ```"
