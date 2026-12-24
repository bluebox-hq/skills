<p align="center">
  <a href="https://bluebox.ai/?utm_source=github&utm_medium=repo_readme&utm_content=skills">
    <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bluebox-hq/.github/main/profile/assets/hero-dark.png">
    <img src="https://raw.githubusercontent.com/bluebox-hq/.github/main/profile/assets/hero-light.png" width="800" alt="The Bluebox wordmark and the headline “Scale your software factory. Trust what ships.” beside a card in which a coding agent’s Plan, Code, Test steps exchange context and pull requests with Bluebox’s Brief, Check, Fix.">
    </picture>
  </a>
</p>

<h1 align="center">Bluebox skills</h1>

<p align="center">Bluebox skills and plugins for coding agents.</p>

<p align="center">
  <a href="https://docs.bluebox.ai/?utm_source=github&utm_medium=repo_readme&utm_content=skills">Docs</a> ·
  <a href="https://app.bluebox.ai/signup?utm_source=github&utm_medium=repo_readme&utm_content=skills">Get started</a> ·
  <a href="https://discord.gg/yzNyBPvNVB">Discord</a> ·
  <a href="https://github.com/bluebox-hq">All Bluebox repos</a>
</p>

<p align="center">
  <a href="https://agentskills.io"><img alt="Agent Skills format" src="https://img.shields.io/badge/Agent_Skills-format-0051FF?style=flat-square"></a>
  <a href="https://github.com/bluebox-hq/skills/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/bluebox-hq/skills?style=flat-square&color=5E6479"></a>
</p>

Agent skills that connect your coding agent to [Bluebox](https://bluebox.ai). With them, your agent checks production before it plans a change, picks up a Bluebox investigation's root cause, and adds OpenTelemetry to your services.

The skills work with Claude Code, Grok Build, GitHub Copilot, Codex, OpenCode, Windsurf, Kiro, and other agents that read the [Agent Skills](https://agentskills.io) format.

## Skills

| Skill                                                                                      | What it does                                                                                                                  |
| ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| [bluebox-overview](skills/bluebox-overview/SKILL.md)                                       | Explains Bluebox to your agent and which Bluebox skill fits a request.                                                        |
| [bluebox-production-query](skills/bluebox-production-query/SKILL.md)                       | Gets production context (error rates, latency, callers, active problems) before your agent designs or ships a change.         |
| [bluebox-investigation-context](skills/bluebox-investigation-context/SKILL.md)             | Loads the root cause and evidence of the Bluebox investigation that filed a GitHub issue, so your agent builds the fix on it. |
| [bluebox-otel-instrumentation](skills/bluebox-otel-instrumentation/SKILL.md)               | Adds OpenTelemetry to a service or repository and sends its telemetry to Bluebox.                                             |
| [bluebox-otel-instrumentation-guided](skills/bluebox-otel-instrumentation-guided/SKILL.md) | The same instrumentation as a step-by-step flow. Install it together with `bluebox-otel-instrumentation`.                     |

## Before you start

You need a Bluebox account. The skills use the [Bluebox MCP server](https://docs.bluebox.ai/mcp-server) when your agent has it, and the [`bluebox` CLI](https://docs.bluebox.ai/cli) otherwise. The [Bluebox docs](https://docs.bluebox.ai) show how to set up either.

**If you use `bluebox setup`, you already have these skills.** It installs them into your agents and keeps them up to date. You don't need this repository.

## Install

In your project, run:

```bash
npx skills add bluebox-hq/skills
```

It asks which skills to install and for which agents. To choose without the questions, for example in a script or when your coding agent runs the install, name them:

```bash
npx skills add bluebox-hq/skills --skill '*' --agent claude-code cursor
```

Name one or more skills after `--skill` to install only those; `bluebox-otel-instrumentation-guided` needs `bluebox-otel-instrumentation` too. Add `-g` to install for your user instead of the current project. Prefer `--agent` over `--all`: `--all` installs for every agent `skills` supports and adds a skills folder for each to your project.

For Grok Build, use `--agent cursor`. A project install puts the skills in `.agents/skills`, which both the desktop app and the terminal UI read.

## Plugins

Claude Code, Codex, the ChatGPT desktop app, Grok Build, Devin, Google Antigravity and Kiro can install Bluebox as one plugin instead. The plugin also connects your agent to the [Bluebox MCP server](https://docs.bluebox.ai/mcp-server). In Kiro, the plugin is a power; see [Kiro](#kiro). You sign in to Bluebox in your browser the first time the agent connects, so you don't need an access token.

Install the skills with one tool only. If you use the plugin, don't also install the skills with `npx skills` or `bluebox setup`, or your agent loads each skill twice.

If you added a `bluebox` MCP server by hand before, Claude Code and Codex keep using it and skip the plugin's. Remove it first with `claude mcp remove bluebox` or `codex mcp remove bluebox`.

### Claude Code

```bash
claude plugin marketplace add bluebox-hq/skills
claude plugin install bluebox@bluebox
```

You don't need the `bluebox` CLI. Once the marketplace is added, `/plugin install bluebox` in Claude Code works too.

To sign in, run `/mcp` in Claude Code, select `plugin:bluebox:bluebox` and log in to Bluebox. To get updates, turn on auto-update for the `bluebox` marketplace under `/plugin` → **Marketplaces**, or run `claude plugin update bluebox@bluebox`.

The plugin gives Claude Code the skills and the MCP server. It registers no hooks, because Anthropic's plugin directory does not accept hook commands from this plugin. The scripts for the earlier session-start note and prompt hint stay in [hooks/](hooks/), with an example registration in `hooks/hooks.example.json`, but Claude Code does not load them.

A headless run (`claude -p`) can't ask you to approve a tool. In CI, where nobody signed in to the plugin, the skills use the `bluebox` CLI, so allow its commands in the job:

```bash
claude -p "Is this service healthy in production?" --allowedTools "Bash(bluebox ask:*)" "Bash(bluebox services:*)"
```

Or add both rules to `permissions.allow` in the job's settings. Where the plugin is signed in, the skills call its MCP tools instead, so also allow `mcp__plugin_bluebox_bluebox`. The CLI reads its token from `BLUEBOX_TOKEN`. Don't pass the token to a run on an untrusted pull request: that checkout's Claude Code settings and hooks run with it.

### Codex

```bash
codex plugin marketplace add bluebox-hq/skills
codex plugin add bluebox@bluebox
```

Codex opens the Bluebox sign-in when you install the plugin. If you skip it, run `codex mcp login bluebox`. To update, run `codex plugin marketplace upgrade bluebox`.

### ChatGPT

- **ChatGPT desktop app (Work mode):** add the marketplace with `codex plugin marketplace add bluebox-hq/skills`, restart the app, then install **Bluebox** from the `Bluebox` source in the Plugins Directory.
- **ChatGPT web and mobile:** install Bluebox from the ChatGPT plugin directory once it's listed. Until then, add only the MCP server: open [ChatGPT Plugins](https://chatgpt.com/plugins), select **+** → **Add custom MCP server**, enter `https://app.bluebox.ai/v1/mcp` with OAuth, and select **Create as a plugin**. Your workspace policies decide whether custom MCP servers are allowed.

### Grok Build

1. In the Grok Build desktop app, open **Customize** → **Plugins**, select **+ Add** → **From GitHub Repository**, enter `https://github.com/bluebox-hq/skills`, keep the **User** scope and select **Import**.
2. Find **Bluebox** under the **Personal** marketplaces and select **Add**.
3. Under **MCPs**, select **Sign In** next to `bluebox` and log in to Bluebox.

To remove the marketplace later, select **⋯** next to it on the **Personal** tab.

To install the plugin in the Grok Build terminal UI, run:

```bash
grok plugin install bluebox-hq/skills --trust
```

This installs the skills and the `bluebox` MCP server. To sign in, run `/mcps` in the terminal UI, select `bluebox` and sign in to Bluebox in your browser.

### Devin

```bash
devin plugins install bluebox-hq/skills
```

In Devin Cloud, select **Add plugin → From repository** and enter `bluebox-hq/skills`. Devin opens the Bluebox sign-in when a session first uses the `bluebox` MCP server.

### Google Antigravity

```bash
agy plugin install https://github.com/bluebox-hq/skills
```

Antigravity opens the Bluebox sign-in when it first connects to the `bluebox` MCP server.

### Kiro

Kiro installs Bluebox as a power: the MCP server, the skills and a guide for the agent ([INSTRUCTIONS.md](kiro/dev.kiro/INSTRUCTIONS.md)). Open the **Powers** panel, select **Add Custom Power**, choose **Import power from a repository URL** (**Import power from GitHub** before Kiro IDE 1.4.236) and enter `https://github.com/bluebox-hq/skills/tree/main/kiro`. Kiro opens the Bluebox sign-in when it first connects.

The power brings the skills with it. If you added them with `npx skills add bluebox-hq/skills --agent kiro-cli` before, remove those copies first, as in [Update and remove](#update-and-remove), so Kiro doesn't load each skill twice.

If you imported `https://github.com/bluebox-hq/skills` without `/tree/main/kiro` before, you have the older power with the MCP server only. Remove it in the **Powers** panel and import the URL above.

## Postman

[postman/bluebox-mcp.postman_collection.json](postman/bluebox-mcp.postman_collection.json) has requests for the core tools of the Bluebox MCP server, the tools every account has, so you can try the server without a coding agent. Tools behind account features are not included. In Postman, select **Import** and choose the file, or paste its raw GitHub URL.

To sign in with OAuth, first send **Setup → Register the Postman client** once. It saves the `client_id` that sign-in needs: without it, sign-in fails with "Cannot sign in: The app that sent you here is not registered or has been disabled." A registration that never gets a token is deleted after 30 days, so if sign-in shows that message later, send Register again. Then select **Get New Access Token** on the collection's **Authorization** tab and sign in to Bluebox. Then send the requests in **MCP**. Where a browser can't open, [create an access token](https://docs.bluebox.ai/mcp-server#create-an-access-token) and set it as `access_token` in a Postman environment, as the **current value** only. Postman syncs and exports initial values, so never put the token there. When `access_token` is set, every request sends it instead of the OAuth token.

`ask` starts a Bluebox run that counts against your workspace's AI usage. The other tools only read.

## Update and remove

```bash
npx skills update
npx skills remove bluebox-production-query
```

To switch to `bluebox setup`, first remove the copies you installed here (add `-g` for a user install), then run `bluebox setup`:

```bash
npx skills remove bluebox-investigation-context bluebox-otel-instrumentation bluebox-otel-instrumentation-guided bluebox-overview bluebox-production-query
```

Name the skills instead of using `--all`, which removes every skill in your agents' skills folders, not only these.

## Support and privacy

- Help: <https://docs.bluebox.ai/getting-help>
- Privacy policy: <https://bluebox.ai/privacy>
- Terms of service: <https://bluebox.ai/terms>

## License

Apache-2.0. See [LICENSE](LICENSE).

---

<p align="center">
  Part of <a href="https://bluebox.ai/?utm_source=github&utm_medium=repo_readme&utm_content=skills">Bluebox</a>, production context for every coding agent.
</p>

<p align="center">
  <a href="https://github.com/bluebox-hq/.github/blob/main/SUPPORT.md">Support</a> ·
  <a href="https://github.com/bluebox-hq/.github/blob/main/SECURITY.md">Security</a> ·
  <a href="https://discord.gg/yzNyBPvNVB">Discord</a> ·
  <a href="https://x.com/blueboxhq">X</a> ·
  <a href="https://www.linkedin.com/company/blueboxhq/">LinkedIn</a>
</p>

<p align="center"><sub>© 2026 Dynatrace</sub></p>
