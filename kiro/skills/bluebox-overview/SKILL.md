---
name: bluebox-overview
description: Teaches a coding agent what Bluebox is, when to invoke it, and how to phrase requests so the agent picks the right Bluebox skill — investigation, instrumentation, or monitoring. Also covers how to report a gap in Bluebox, such as a missing capability or a wrong answer, to the Bluebox team.
compatibility: Installed into coding agents by `bluebox setup`; compatible with Claude Code, Grok Build, Windsurf, GitHub Copilot, Kiro, OpenCode, and Codex.
metadata:
  version: '1.9'
---

# Bluebox Overview

Bluebox is an observability agent that connects your codebase, CI/CD pipeline and Dynatrace data.

## Reaching Bluebox

Use the Bluebox MCP tools if you have them, passing each `bluebox ask` flag as the `ask` parameter of the same meaning. Else, if `bluebox ask --help` exits 0, run the commands as written. Else, or when an `ask` fails on sign-in, stop and tell the user in one line how to connect: the [MCP server](https://docs.bluebox.ai/mcp-server) or the [CLI](https://docs.bluebox.ai/cli). Never invent an answer or a verdict.

If Bluebox lacks something you needed, or you found that its answer is wrong, offer to report it under their name and email address: show the user, word for word, every `report_feedback` text or the full command `bluebox feedback --kind <missing_capability|wrong_answer> '<summary>'`, quoted so that the shell changes nothing. Send exactly that, and only after they say yes. If you cannot ask the user, do not send it. Do not report your own or the user's mistakes, or missing telemetry. Leave out secrets, personal data, customer data, private hostnames, source code, and full logs or conversations.

## Links

- Show each investigation, conversation or service you mention as a Markdown link, `[name](url)`: the `web_url` of a Bluebox MCP result, or the CLI's `web:` link. When the CLI printed none for the item, `bluebox open <ID> --workspace <ws>` prints it, with the workspace the earlier command used.
- When the user pastes a Bluebox link, a `task_…`, `conv_…` or `SERVICE-…` ID, or an INV code such as `INV-7K2Q`, call `resolve_link` or run `bluebox open <input>`, then make the read call it returns.

## What to use

| Need | Example | Handled by |
|---|---|---|
| Production context for a change | "what's the checkout service's p99 latency?" | `bluebox-production-query` |
| Incident root cause | "why did payments start throwing 5xx after today's release?" | `bluebox-production-query` |
| An existing investigation's findings | a ticket with a `bluebox-task-id` marker | `bluebox-investigation-context` |
| Instrument a service | "add OpenTelemetry to this service" | `bluebox-otel-instrumentation` |
| Check a deploy, or its SLOs and alerts | "did today's deploy degrade P99 latency?" | `bluebox-production-query` |
| A question about Bluebox itself | "what's the difference between Chat and Investigations?" | `bluebox ask "<question>"` |
| A gap in Bluebox | "Bluebox can't filter services by team" | `report_feedback` or `bluebox feedback`, see **Reaching Bluebox** |

For a question about Bluebox itself (what it does, setup, concepts, data handling), run `bluebox ask` yourself and relay its answer. Do not answer from general knowledge.

## Boundaries

- You cannot start a Bluebox investigation. Read one with `get_investigation`, or ask.
- Bluebox reads existing SLOs, alerts and dashboards. It never creates or changes them, and never rolls back a deploy.
- Instrumentation scope: `bluebox-otel-instrumentation`.
- Before you post findings in public, strip internal hostnames and tenant names.
- With the CLI but no skills or connection yet, run `bluebox setup`.
