# Factory.AI Deep Dive: Features, Capabilities, and Architecture

> **Research date:** February 24, 2026
> **Scope:** Core platform, headless/autonomous execution, GitHub integrations, workflows/cookbooks, and communication protocols (JSON-RPC vs streaming modes).

---

## 1. What Factory.AI Is

Factory is an **agent-native software development platform**. Its central concept is the **Droid** — an autonomous AI-powered agent that handles end-to-end development tasks across the full software lifecycle: planning, coding, testing, documentation, incident response, and code review.

Unlike IDE-only copilots, Factory operates across **multiple surfaces**: terminal CLI, web UI, IDE extensions (VS Code, JetBrains, Vim), Slack, Linear/Jira, and mobile. The idea is that you delegate complete tasks — not just ask for autocomplete — and the Droid works through them using your actual codebase, tooling, and organizational context.

Factory supports **multi-model routing** with no vendor lock-in. Out of the box it offers Claude (Opus, Sonnet, Haiku), GPT-5/5.1, Gemini 3 Pro, and its own GLM models. You can also bring your own key (BYOK) and point at any OpenAI-compatible API endpoint.

**Key references:**
- [factory.ai](https://factory.ai) — Product homepage
- [docs.factory.ai](https://docs.factory.ai/welcome) — Official documentation
- [github.com/Factory-AI/factory](https://github.com/Factory-AI/factory) — GitHub repo

---

## 2. Core Features and Capabilities

### 2.1 Droids and Sub-Agents

Factory ships several specialized Droids:

- **Code Droid** — Primary coding assistant for implementation, refactoring, and debugging.
- **Product Droid** — Manages backlogs, prioritizes tickets, transforms Slack threads into product specs.
- **Tutorial Droid** — Onboarding assistant for learning Factory itself.

You can also **create custom sub-droids** by placing markdown files with YAML frontmatter in `.factory/droids/`. These define which model the sub-agent uses, which tools it has access to, and its behavioral instructions. The primary Droid can delegate tasks to these sub-droids during execution.

### 2.2 Context Management

This is a significant differentiator. Factory maintains context across sessions through two mechanisms:

- **User-level Memory** — Persistent facts about individual developer preferences and environment.
- **Org-level Memory** — Shared decisions, conventions, and runbooks across the entire team.

The platform also performs **real-time codebase indexing** across connected repositories, documentation, and issue trackers. When you submit a query, the Droid searches relevant files automatically rather than requiring you to specify them manually.

### 2.3 AGENTS.md

Analogous to a `CLAUDE.md` or `.cursorrules` file, Factory uses an `AGENTS.md` file at the repo root. This defines project conventions — build commands, test commands, code style rules, project layout — so the Droid understands your repo's norms out of the gate.

### 2.4 Custom Slash Commands and Plugins

You can define custom slash commands as markdown templates or executable scripts in `.factory/commands/`. These automate routine actions — for example, a `/run-test` command that triggers your test suite and pipes results back to the chat.

Factory also supports a **plugin system** and full **MCP (Model Context Protocol)** integration for extending Droid capabilities with external tools and data sources.

### 2.5 Adjustable Autonomy

Factory provides a spectrum of autonomy levels — from fully supervised (suggestions only) to fully autonomous execution. You control how independently the agent operates, with different tiers gating what operations are permitted.

### 2.6 Security and Compliance

Enterprise-grade: SOC 2, GDPR, ISO 42001, CCPA compliance. On-premise deployment options and air-gapped environments are supported. API keys stay local with BYOK. Code is not stored by Factory — it's checked out transiently during workflow runs.

**References:**
- [docs.factory.ai/cli/getting-started/overview](https://docs.factory.ai/cli/getting-started/overview)
- [docs.factory.ai/cli/configuration/custom-droids](https://docs.factory.ai/cli/configuration/custom-droids)
- [docs.factory.ai/cli/configuration/mcp](https://docs.factory.ai/cli/configuration/mcp)

---

## 3. Autonomous / Headless Use: Droid Exec

`droid exec` is Factory's **headless, non-interactive execution mode**. It runs a single command, completes the task, and exits — designed for CI/CD pipelines, shell scripts, cron jobs, pre-commit hooks, and batch processing.

### 3.1 Basic Usage

```bash
# Direct prompt
droid exec "analyze code quality"

# From file
droid exec -f prompt.md

# Pipe input
echo "summarize repo structure" | droid exec

# Session continuation
droid exec --session-id <id> "continue with next steps"
```

### 3.2 Autonomy Tiers

Droid exec uses a **tiered permission system** that is secure by default (read-only):

| Level | Flag | Allowed | Blocked |
|---|---|---|---|
| **Read-only** | _(default, no flag)_ | `cat`, `ls`, `git status`, `git diff` | All writes |
| **Low** | `--auto low` | File creation/editing in project dirs | System mods, package installs |
| **Medium** | `--auto medium` | `npm install`, `make`, `git commit` | `git push`, `sudo`, production changes |
| **High** | `--auto high` | `git push`, arbitrary code execution, deployments | `sudo rm -rf /`, system-wide changes |
| **Unsafe** | `--skip-permissions-unsafe` | Everything | Nothing — use only in disposable containers |

If a requested action exceeds the current autonomy level, droid exec **stops immediately** with a non-zero exit code and a clear error message. No partial changes are made.

### 3.3 Parallel and Batch Patterns

```bash
# Process files in parallel (4 workers)
find src -name "*.ts" -print0 | xargs -0 -P 4 -I {} \
  droid exec --auto low "Refactor file: {} to use modern TS patterns"

# Background job parallelization
for path in packages/ui packages/models apps/factory-app; do
  (cd "$path" && droid exec --auto low "Run analysis and write report.md") &
done
wait
```

### 3.4 Spec Mode

For complex features, you can use `--use-spec` to have the agent **plan before executing**. You can even use a different (cheaper/faster) model for the spec phase:

```bash
droid exec --use-spec --spec-model claude-haiku-4-5-20251001 --auto medium "implement feature X"
```

**References:**
- [docs.factory.ai/cli/droid-exec/overview](https://docs.factory.ai/cli/droid-exec/overview)

---

## 4. GitHub Integrations

Factory has several layers of GitHub integration — from basic OAuth access through to a dedicated GitHub App and full GitHub Actions workflow support.

### 4.1 GitHub Cloud OAuth

The foundational integration. You connect Factory to your GitHub (or GitLab) account via OAuth2 from the Factory web app dashboard. This gives Droids read/write access to your repositories so they can operate on your codebase whether you're in the terminal, web UI, or Slack.

### 4.2 Factory GitHub App

The **Factory Droid GitHub App** (`Factory-AI/droid-action`) enables two key behaviors directly in GitHub:

1. **@droid mentions** — Mention `@droid` in issues or PR comments, and the agent responds with context-aware code-level solutions.
2. **Automated code review** — On new PRs, the Droid analyzes changes and posts inline review comments.

Setup is guided via the `/install-github-app` slash command in the CLI, which walks you through app installation and creates the necessary workflow files via a PR.

**Security model:**
- Runs entirely inside GitHub Actions on **your own runners** (hosted or self-hosted).
- No persistent connection to Factory infrastructure beyond API authentication.
- Installation tokens are **short-lived and automatically revoked** after each workflow run.
- Permission verification checks that the triggering user has write access.
- Code is checked out transiently and discarded — Factory does not store source code.

### 4.3 GitHub Actions Workflows

Factory provides ready-to-use GitHub Actions workflow templates that use `droid exec` in headless mode. The basic pattern is:

```yaml
- name: Install Droid CLI
  run: |
    curl -fsSL https://app.factory.ai/cli | sh
    echo "$HOME/.local/bin" >> $GITHUB_PATH

- name: Run task
  env:
    FACTORY_API_KEY: ${{ secrets.FACTORY_API_KEY }}
  run: |
    droid exec --auto low "your task here"
```

Factory documents several complete workflow recipes (see Section 5 below on cookbooks).

**References:**
- [docs.factory.ai/integrations/github-app](https://docs.factory.ai/integrations/github-app)
- [docs.factory.ai/enterprise/github-integration-security](https://docs.factory.ai/enterprise/github-integration-security)
- [docs.factory.ai/onboarding/integrating-with-your-engineering-system/github-cloud](https://docs.factory.ai/onboarding/integrating-with-your-engineering-system/github-cloud)

---

## 5. Workflows and Cookbooks

Factory publishes a set of **cookbook recipes** — complete, documented GitHub Actions workflows for common automation patterns using `droid exec`. These are the published cookbooks as of this writing:

### 5.1 Automated Code Review

Triggers on `pull_request` events. The Droid checks out the PR, analyzes changes, identifies bugs/security issues/race conditions, and submits inline review comments via `gh` CLI. Skips draft PRs. Limits to 10 comments max, prioritizing the most critical issues.

```bash
droid exec --auto high --model claude-sonnet-4-5-20250929 -f prompt.txt
```

### 5.2 Automated Documentation

Triggers on pushes to `main` that touch source files. The Droid analyzes code changes, discovers relevant documentation, updates it, and creates a PR for human review.

### 5.3 PR Assistant (Review + Fix)

Combines analysis and automated fixes: reviews the diff, fixes obvious bugs/typos/linting errors, adds missing error handling, then commits and pushes fixes while writing a review summary.

### 5.4 Daily Maintenance

Runs on a cron schedule (e.g., 3 AM UTC daily). Updates outdated JSDoc/docstrings, refreshes READMEs, generates missing tests, and creates a PR with all changes.

### 5.5 Security and Dependency Scanner

Scheduled weekly. Audits for vulnerabilities, checks dependency versions, scans for secrets/credentials, and generates prioritized security reports.

### 5.6 Other Published Cookbooks

- **Organize Imports** — Sorts and cleans up import statements across the codebase.
- **Improve Error Messages** — Identifies and rewrites unclear error messages.
- **Automated Lint Fixes** — Auto-fixes linting violations.

### 5.7 Building Interactive Apps with Droid Exec

Factory also provides a tutorial for building custom web applications on top of `droid exec` using the streaming JSON protocol. The example (`droid-chat`) is a ~500-line Bun app with SSE streaming that lets users chat with a codebase through a web UI.

**References:**
- [docs.factory.ai/guides/droid-exec/code-review](https://docs.factory.ai/guides/droid-exec/code-review)
- [docs.factory.ai/guides/droid-exec/github-actions](https://docs.factory.ai/guides/droid-exec/github-actions)
- [docs.factory.ai/guides/droid-exec/document-automation](https://docs.factory.ai/guides/droid-exec/document-automation)
- [docs.factory.ai/guides/building/droid-exec-tutorial](https://docs.factory.ai/guides/building/droid-exec-tutorial)

---

## 6. Output Protocols: stream-json vs. stream-jsonrpc

This is the area your question about "JSON RPC vs Daemon" likely refers to. Factory's `droid exec` supports **four output formats**, two of which involve structured streaming protocols. There is no separate "daemon mode" in the traditional long-running process sense — instead, `stream-jsonrpc` enables a persistent multi-turn session within a single exec invocation that behaves similarly to a daemon.

### 6.1 `text` (default)

Human-readable text output to stdout. Best for logs and direct consumption.

### 6.2 `json`

A single JSON result object emitted on completion. Useful for scripting:

```json
{
  "type": "result",
  "subtype": "success",
  "is_error": false,
  "duration_ms": 5657,
  "num_turns": 1,
  "result": "This is a Factory documentation repository...",
  "session_id": "8af22e0a-d222-42c6-8c7e-7a059e391b0b"
}
```

### 6.3 `stream-json` (one-shot streaming)

Streaming **JSONL** (newline-delimited JSON) messages showing the agent's execution in real-time. Each line is a separate parseable event. This is the format to use for building UIs, monitoring execution, or piping into dashboards.

**Event types:**

| Event | Description |
|---|---|
| `system` | Session initialization — model, tools, working directory |
| `message` | User or assistant text messages |
| `tool_call` | Agent invoking a tool (Read, Execute, etc.) |
| `tool_result` | Result from tool execution |
| `completion` | **Final event** — contains `finalText`, `numTurns`, `durationMs` |

```bash
# Extract just the final result
droid exec "analyze code" --output-format stream-json | \
  jq -r 'select(.type == "completion") | .finalText'

# Monitor tool calls in real-time
droid exec "complex task" --output-format stream-json | \
  jq -r 'select(.type == "tool_call") | "\(.toolName): \(.parameters.command // "")"'
```

The `debug` format is a deprecated alias for `stream-json`.

### 6.4 `stream-jsonrpc` (multi-turn / daemon-like)

This is the most powerful mode and the closest thing Factory has to a "daemon." It uses a **JSON-RPC streaming protocol** over stdin/stdout:

```bash
droid exec --input-format stream-jsonrpc --output-format stream-jsonrpc --auto low
```

In this mode:
- You send JSONL messages via **stdin** and receive structured JSON-RPC responses on **stdout**.
- **Multi-turn conversations** happen within a single exec invocation — no spawning separate processes.
- **Dynamic mode switching** during execution is supported.
- You get **full tool access** equivalent to the interactive TUI.

This is designed for **SDK integration** — if you're building a product on top of Factory's agent capabilities (e.g., the `droid-chat` example app), this is the protocol to use. It lets you maintain a stateful, multi-turn session programmatically without the interactive terminal UI.

### 6.5 Comparison Summary

| Format | Use Case | Statefulness | Output |
|---|---|---|---|
| `text` | Human reading, logs | One-shot | Plain text |
| `json` | Script parsing, CI checks | One-shot | Single JSON object |
| `stream-json` | Real-time monitoring, UIs | One-shot (streaming) | JSONL event stream |
| `stream-jsonrpc` | SDK integration, multi-turn apps | **Multi-turn** (daemon-like) | JSON-RPC over stdin/stdout |

The term "daemon" isn't officially used by Factory for any of these modes. However, `stream-jsonrpc` is functionally equivalent to a daemon in the sense that it maintains a **persistent, stateful session** you can interact with programmatically over standard I/O until you close the input stream.

**References:**
- [docs.factory.ai/cli/droid-exec/overview#output-formats-and-artifacts](https://docs.factory.ai/cli/droid-exec/overview#output-formats-and-artifacts)
- [docs.factory.ai/guides/building/droid-exec-tutorial](https://docs.factory.ai/guides/building/droid-exec-tutorial)

---

## 7. Other Integrations

Beyond GitHub, Factory has native integrations with:

| Tool | Type | Capability |
|---|---|---|
| **Linear** | Project management | Read/update issues, pull context from tickets |
| **Jira** | Project management | Same — bidirectional ticket integration |
| **Slack** | Communication | `@factory` mentions trigger Droids; incident response, brainstorming |
| **Notion** | Knowledge | Pull design docs, specs, wikis as context |
| **PagerDuty** | Incident management | Incident triage and response |
| **Google Docs** | Knowledge | Reference via `@` commands in chat |
| **MCP Servers** | Extensible | Any MCP-compatible tool — filesystem, databases, custom APIs |

The web app also supports **Factory Bridge** — a local daemon that creates a secure connection between the cloud platform and your local machine for running CLI commands and accessing local resources.

**References:**
- [docs.factory.ai/onboarding/creating-your-factory/basic-integrations](https://docs.factory.ai/onboarding/creating-your-factory/basic-integrations)
- [docs.factory.ai/integrations/linear](https://docs.factory.ai/integrations/linear)
- [docs.factory.ai/integrations/slack](https://docs.factory.ai/integrations/slack)

---

## 8. Pricing Model

Factory offers tiered pricing:

| Tier | What You Get |
|---|---|
| **Free** | BYOK, core agent capabilities |
| **Pro** | Dedicated compute, token allotment, expanded integrations, team features |
| **Max** | Expanded reserved capacity, higher token allotment, priority access |
| **Enterprise** | Custom scale, advanced security, compliance, SLAs |

With BYOK, you use Factory's orchestration, memory, and interface for free while paying your own API costs to whatever model provider you choose.

**References:**
- [docs.factory.ai/pricing](https://docs.factory.ai/pricing)

---

## 9. Transparency Notes

A few things I could not fully verify or that carry caveats:

- **The term "daemon"** does not appear in Factory's official documentation as a named mode. The `stream-jsonrpc` protocol is the closest equivalent. If you encountered "daemon" in a third-party source, it may have been referring to this mode or to the Factory Bridge local agent.
- **Benchmark claims** (e.g., Terminal Bench scores) are self-published by Factory. They include competitor scores for context, but these haven't been independently audited.
- **The cookbook list** may have expanded since this research was conducted. The docs site has a growing set of guides.
- **Custom model support in `droid exec`** has known limitations — there's an open GitHub issue (#169) about headless mode not fully supporting user-defined models from config files.

---

## 10. Key Documentation Links

| Resource | URL |
|---|---|
| Product homepage | https://factory.ai |
| Documentation root | https://docs.factory.ai/welcome |
| Droid Exec (headless) docs | https://docs.factory.ai/cli/droid-exec/overview |
| GitHub App integration | https://docs.factory.ai/integrations/github-app |
| GitHub Actions cookbook | https://docs.factory.ai/guides/droid-exec/github-actions |
| Code review cookbook | https://docs.factory.ai/guides/droid-exec/code-review |
| Doc automation cookbook | https://docs.factory.ai/guides/droid-exec/document-automation |
| Building apps with droid exec | https://docs.factory.ai/guides/building/droid-exec-tutorial |
| GitHub integration security | https://docs.factory.ai/enterprise/github-integration-security |
| BYOK configuration | https://docs.factory.ai/cli/byok/overview |
| MCP configuration | https://docs.factory.ai/cli/configuration/mcp |
| GitHub repo | https://github.com/Factory-AI/factory |
| Pricing and models | https://docs.factory.ai/pricing |
