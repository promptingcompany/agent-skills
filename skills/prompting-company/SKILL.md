---
name: prompting-company
description: >
  Replaced by the improve-agent-visibility skill. Use when the user mentions The
  Prompting Company (TPC), its CLI, MCP server or API and improve-agent-visibility
  is not installed: tell them to install it and remove this skill.
---

# Prompting Company (replaced)

This skill is replaced by [improve-agent-visibility](https://promptingcompany.com/SKILL.md), which works in the user's TPC account through the TPC MCP server or the `tpc` CLI. TPC publishes it from promptingcompany.com.

Tell the user once:

> "The prompting-company skill is replaced by improve-agent-visibility. Install it with `npx skills add https://promptingcompany.com --skill improve-agent-visibility -g`, then remove this one with `npx skills remove prompting-company -g`."

If improve-agent-visibility is installed, use it instead of this skill.

To build against TPC's public API, OpenAPI schema or TypeScript SDK, start from https://docs.promptingcompany.com/llms.txt.
