# Factory.AI Deep Dive: Features, Architecture, and Capabilities

> **Research date:** February 24, 2026  
> **Subject:** Factory.AI (factory.ai) — Agent-native software development platform  
> **Founded:** 2023, San Francisco (originally "The San Francisco Droid Company"; renamed after LucasFilm objected)  
> **Funding:** $50M Series B (Sep 2025), led by NEA with Sequoia, NVIDIA, J.P. Morgan  
> **Notable customers:** Ernst & Young, NVIDIA, MongoDB, Zapier, Bayer, Clari, Bilt Rewards, Chainguard

---

## 1. Platform Overview

Factory is an **agent-native development platform** centered around autonomous AI agents called **Droids**. Unlike IDE-centric copilots (Cursor, Windsurf) that focus on autocomplete, Factory positions itself as a delegation layer across the entire software development lifecycle — from ideation and planning through coding, testing, review, and deployment.

The core differentiator Factory markets is being **agnostic across four axes**:

- **LLM-agnostic** — supports OpenAI, Anthropic, Google, xAI, open-source, and custom models via BYOK
- **IDE-agnostic** — works in VS Code, JetBrains, Vim, terminal, browser, and mobile
- **Interface-agnostic** — CLI, web app, Slack, Linear, Jira, browser
- **Execution-agnostic** — local (pair-programming) or remote/cloud (fire-and-forget)

Factory ranked #1 on Terminal Bench (the coding agent benchmark also used by Claude Code and Cursor) at the time of its Droids launch in late 2025.

---

## 2. Droid Types (Specialized Agents)

Factory ships with four pre-built specialized agents, each with tuned system prompts, toolsets, and model selections:

| Droid | Role | Capabilities |
|---|---|---|
| **Code Droid** | Primary engineering agent | Feature development, refactoring, bug fixes, implementation |
| **Knowledge Droid** | Research & documentation | Codebase search, spec writing, documentation generation, Q&A across code/docs/internet |
| **Reliability Droid** | On-call/SRE specialist | Alert triage, root cause analysis, incident troubleshooting, resolution documentation |
| **Product Droid** | PM/project management | Ticket management, backlog prioritization, assignment, Slack-to-spec conversion |

Additionally, a **Tutorial Droid** serves as an onboarding assistant for Factory itself.

Users can also create **Custom Droids** — full agent configurations that define model, tools, autonomy level, and system prompt. These are stored as markdown files (e.g., `.factory/droids/security-auditor.md`) and can be invoked by name or by the delegator agent.

---

## 3. Autonomous / Headless Use: Droid Exec

**Droid Exec** is Factory's headless execution mode, introduced in Factory 1.8. It runs a single non-interactive command and exits, making it the primary interface for automation.

### Basic Usage

```bash
# Read-only analysis (default — spec mode)
droid exec "Analyze the authentication system and create a migration plan"

# With edits enabled at low autonomy
droid exec --auto low "Run a quick audit for sync child_process usage and propose fixes"

# Full autonomy (dangerous — isolated environments only)
droid exec --auto high "fix bug, test, commit, and push to main"
```

### Autonomy Tiers

Droid Exec uses a **tiered autonomy system** that gates what operations the agent can perform:

| Level | What it allows | Use case |
|---|---|---|
| **Default (spec mode)** | Read-only: `cat`, `less`, `head`, `tail`, `systemctl status` | Analysis, planning, reports |
| **`--auto low`** | File edits, but approval required for other changes | Safe refactors, audit reports |
| **`--auto medium`** | Reversible changes automatic, risky ones require approval | Moderate CI automation |
| **`--auto high`** | All operations without confirmation | Fully sandboxed CI/Docker only |
| **`--skip-permissions-unsafe`** | Skips ALL permission checks | Disposable containers, ephemeral runners |

### Key CLI Options

```
droid exec [options] [prompt]

Options:
  -o, --output-format <format>    text | stream-json | stream-jsonrpc | debug
  --input-format <format>         stream-json for multi-turn sessions
  -f, --file <path>               Read prompt from file
  --auto <level>                  low | medium | high
  -s, --session-id <id>           Continue existing session
  -m, --model <id>                Model ID to use
  -r, --reasoning-effort <level>  off | low | medium | high
  --enabled-tools <ids>           Enable specific tools
  --disabled-tools <ids>          Disable specific tools
  --list-tools                    List available tools and exit
  --cwd <path>                    Working directory
```

### Exit Codes

- **Zero:** success
- **Non-zero:** failure (permission violation, tool error, unmet objective) — treat as failed in CI

### Best Practices (from Factory docs)

- Favor `--auto low`; keep mutations minimal and commit/push in scripted steps
- Avoid `--skip-permissions-unsafe` unless fully sandboxed
- Ask the agent to emit artifacts your pipeline can verify
- Direct the agent to write specific output files for downstream consumption

---

## 4. JSON-RPC vs Daemon Processes

### JSON-RPC Streaming Protocol

For SDK integration and **multi-turn conversations**, Droid Exec supports a JSON-RPC streaming protocol:

```bash
droid exec --input-format stream-jsonrpc --output-format stream-jsonrpc --auto low
```

This mode reads JSONL messages from stdin and outputs JSON-RPC formatted responses. It enables:

- Multi-turn conversations within a single exec invocation
- Dynamic mode switching during execution
- Full tool access equivalent to the interactive TUI

**Key event types in the stream:**

| Event | Description |
|---|---|
| `system` | Session initialization with available tools and model |
| `message` | User or assistant text messages |
| `tool_call` | Agent calling a tool (Read, Execute, etc.) |
| `tool_result` | Result from tool execution |
| `completion` | Final event with `finalText` field containing the agent's complete response |

**Example: extracting structured output from the stream:**

```bash
# Get only the final result
droid exec "analyze code" --output-format stream-json | \
  jq -r 'select(.type == "completion") | .finalText'

# Monitor tool calls in real-time
droid exec "complex task" --output-format stream-json | \
  jq -r 'select(.type == "tool_call") | "\(.toolName): \(.parameters.command // .parameters.file_path // "")"'
```

The `--output-format debug` variant streams structured events via Server-Sent Events (SSE), which Factory's own example apps use to build chat interfaces on top of Droid Exec.

### Daemon Mode (Community / Third-Party)

Factory itself does not ship a first-party "daemon mode" in the traditional sense. However, the concept exists in the ecosystem:

**Droid Mode** (community project by Gitmaxd, [github.com/Gitmaxd/droid-mode](https://github.com/Gitmaxd/droid-mode)) is a third-party Skill that provides **daemon-backed MCP access** with progressive disclosure. Key characteristics:

- Maintains persistent connections via a Unix socket (`/tmp/dm-daemon.sock`)
- Beats native MCP latency by ~13% by eliminating schema overhead from the context window
- Per-project daemon isolation for governance
- MCP servers are configured but set to `disabled: true` — accessed through the daemon instead of being injected into context
- Experimental; Windows support not implemented

The key distinction: **JSON-RPC streaming** is Factory's official protocol for programmatic multi-turn interaction with Droid Exec, while **daemon processes** are a pattern for maintaining persistent MCP server connections outside the agent's context window.

**Factory Bridge** also functions as a lightweight persistent process — it's a system-tray application that runs MCP servers locally and hot-reloads configuration changes. It's not a "daemon" in the Unix sense, but it fills a similar role as a background service broker between your local machine and the Factory platform.

---

## 5. GitHub Integrations

Factory integrates with GitHub (and GitLab) at multiple levels:

### Source Code Connection
- Repositories are connected during onboarding via the Factory web app
- The web app can connect directly to remote GitHub repos
- Local repos connect via the **Factory Bridge** app
- CLI mode works directly in any local git repo

### GitHub Actions (CI/CD)

Factory provides ready-to-use GitHub Actions workflows. The setup pattern is consistent:

```yaml
steps:
  - uses: actions/checkout@v4
    with:
      fetch-depth: 0
  - name: Setup droid CLI
    run: |
      curl -fsSL https://app.factory.ai/cli | sh
      echo "$HOME/.local/bin" >> $GITHUB_PATH
  - name: Run task
    env:
      FACTORY_API_KEY: ${{ secrets.FACTORY_API_KEY }}
    run: |
      droid exec --auto low "your task here"
```

**Documented workflow templates include:**

1. **Automated PR Review and Fix** — Triggers on `pull_request` events, analyzes diffs, fixes obvious bugs/linting errors, adds error handling, and posts inline review comments
2. **Daily Documentation and Test Updates** — Scheduled cron job that reviews modified code, updates JSDoc/docstrings, generates missing tests, and creates PRs
3. **Security and Dependency Scanner** — Weekly scan for vulnerabilities, hardcoded secrets, auth pattern issues, SQL injection, and XSS
4. **Automated Documentation on Merge** — Triggers on push to main, discovers documentation that needs updating based on code changes, and creates update PRs

### Pull Request Workflow (Cookbook)

The code review cookbook demonstrates a full workflow where Droid Exec:

1. Checks out the PR at the head SHA
2. Configures git identity as "Droid Agent"
3. Reads the prompt from a file with guidelines (max 10 comments, prioritize critical issues, check for duplicate comments)
4. Uses `gh` CLI to submit inline PR review comments
5. Uploads debug artifacts on failure

```yaml
droid exec --auto high --model claude-sonnet-4-5-20250929 -f prompt.txt
```

### Native GitHub Context

When integrated, Droids can access GitHub context alongside other tools — reading PRs, issues, commit history, and using that information in their reasoning. The `gh` CLI is the primary mechanism for GitHub API interaction within headless mode.

---

## 6. Workflows, Cookbooks, and Skills

### Cookbooks

Factory publishes official cookbooks at `docs.factory.ai/cli/droid-exec/cookbook/`. Documented recipes include:

- **Automated Code Review** — GitHub Actions PR review with inline comments
- **GitHub Actions** — Three ready-to-use workflow templates (PR assistant, daily maintenance, security scanner)
- **Automated Documentation** — Update docs on merge to main
- **Organize Imports** — Codebase-wide import standardization
- **Improve Error Messages** — Scan and improve error handling
- **Automated Lint Fixes** — Auto-fix linting issues
- **Building Interactive Apps with Droid Exec** — Tutorial for building a chat interface over droid exec using SSE streaming

### Skills System

Skills are Factory's reusable capability system, stored as `SKILL.md` files with YAML frontmatter:

```markdown
---
name: summarize-diff
description: Summarize the staged git diff in 3-5 bullets
user-invocable: true
disable-model-invocation: false
---

# Summarize Diff

## Instructions
1. Run `git diff --staged`
2. Summarize the changes in 3-5 bullets
3. Call out migrations, risky areas, or tests needed
```

**Key properties:**

- **Flexible invocation:** Both the user (`/skill-name`) and the Droid (automatically when relevant) can trigger skills
- **Composable:** Can be chained together in larger workflows
- **Controllable:** Frontmatter fields like `disable-model-invocation: true` prevent the Droid from auto-triggering sensitive operations (e.g., `/deploy`)
- **Project vs. Personal:** Project skills (in `.factory/skills/`) are shared across the org; personal skills (`~/.factory/skills/`) are individual

**Skill families documented in the enterprise cookbook:**

- Frontend implementation skills
- Integration skills for complex codebases
- Internal data querying skills
- Internal tools skills
- Production-adjacent skills (require PR creation, never auto-merge)

Skills supersede the older **Custom Slash Commands** system (`.factory/commands/`), which still works but is now a subset of what skills can do.

### AGENTS.md

The `AGENTS.md` file is the primary context document for any project, analogous to Claude's `CLAUDE.md`. It tells Droids how to work with your specific codebase:

- Project overview and architecture
- How to run tests, build, deploy
- Code style and conventions
- Security requirements
- PR guidelines
- Build/deployment processes

Multiple `AGENTS.md` files can exist in subdirectories for more granular context. Factory's Droids read this file first when entering a project, using it to navigate the codebase intelligently.

### Hooks

Factory supports lifecycle hooks — shell commands triggered by events in the Droid's workflow (e.g., pre-commit, post-edit). These are configured in `.factory/hooks/` and documented in the hooks reference.

### Multi-Agent Orchestration

Advanced users compose orchestration patterns where a **Delegator** (general-purpose agent) coordinates specialized Droids:

- The Delegator reads, plans, and delegates — never writes code directly
- Worker Droids (e.g., test-writer, coding-agent) execute within bounded responsibilities
- Specs and reports serve as inter-agent state
- Deterministic termination criteria prevent runaway execution
- Community-maintained orchestrator templates exist (e.g., `Droid-CLI-Orchestrator` on GitHub)

---

## 7. Context and Memory System

Factory maintains two types of persistent memory:

- **Org-level memory:** Shared across the organization — decisions, runbooks, architecture docs
- **User-level memory:** Per-developer preferences and context

Additionally:

- Droid saves approved specs as markdown in `.factory/docs/` automatically
- Build outputs, test results, and command outputs are captured as context
- Context is lazy-loaded (only pulled in when necessary)
- Integration with external tools (GitHub, Jira, Slack, PagerDuty, Sentry, Notion) provides cross-tool context

---

## 8. Model Configuration (BYOK)

Factory supports Bring Your Own Key (BYOK) for custom models via `~/.factory/config.json` or `~/.factory/settings.json`:

```json
{
  "customModels": [
    {
      "model": "kimi-k2",
      "displayName": "Kimi K2 [Groq]",
      "baseUrl": "https://api.groq.com/openai/v1",
      "apiKey": "your-groq-key",
      "provider": "generic-chat-completion-api",
      "maxOutputTokens": 16384
    }
  ]
}
```

**Built-in models** (as of late 2025): GPT-5-Codex, Claude Sonnet 4.5, GPT-5, Claude Opus 4.1, GLM-4.6 (Droid Core).

**Known limitation:** As of GitHub issue #169 (Oct 2025), `droid exec` headless mode does not fully support custom model IDs from the config file — only built-in models are accepted via `-m`. This was flagged as a feature request.

---

## 9. MCP (Model Context Protocol) Support

Factory supports MCP through **Factory Bridge**, which runs MCP servers locally and makes their tools available:

**Configuration** (`~/Library/Application Support/Factory Bridge/mcp.json` on macOS):

```json
{
  "mcpServers": {
    "google-maps": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-google-maps"],
      "env": { "GOOGLE_MAPS_API_KEY": "your-key" }
    },
    "factory-docs": {
      "type": "http",
      "url": "https://docs.factory.ai/mcp"
    }
  }
}
```

Supports both **stdio** (local process) and **Streamable HTTP** (remote endpoints) transport types. Configuration hot-reloads without restarting Factory Bridge.

---

## 10. Security and Compliance

Factory emphasizes enterprise security:

- SOC II, GDPR, ISO 42001, CCPA compliance
- SSO + SAML support
- Dedicated compute options
- Fine-grained autonomy controls and guardrails
- Data and IP protection from AI misuse (claimed)

---

## 11. Pricing

| Tier | Price | Tokens | Notes |
|---|---|---|---|
| **Pro** | $20/month | 20M tokens | Token consumption can be unpredictable per user reports |
| **Teams** | Undisclosed | Undisclosed | Team management features |
| **Enterprise** | Contact sales | Custom | SSO, dedicated compute, compliance |

BYOK users can bring their own API keys and pay their model provider directly, using Factory's orchestration for free.

---

## 12. Known Limitations and Concerns

Based on user reports and community feedback:

- **Token consumption** can be opaque and high — described by one user as a "blackhole" where trial allowances were exhausted on a single feature
- **Stability** has been flagged as a concern; one early user reported broken authentication in the product
- **Custom model support in headless mode** is incomplete (GitHub issue #169)
- **Windows MCP** requires workarounds (`cmd /c npx`) due to how stdio servers launch
- **Droid Mode daemon** (community project) does not support Windows

---

## References

1. Factory.AI official site — [factory.ai](https://factory.ai)
2. Factory Documentation — [docs.factory.ai](https://docs.factory.ai)
3. Droid Exec (Headless) docs — [docs.factory.ai/cli/droid-exec/overview](https://docs.factory.ai/cli/droid-exec/overview)
4. Automated Code Review cookbook — [docs.factory.ai/cli/droid-exec/cookbook/code-review](https://docs.factory.ai/cli/droid-exec/cookbook/code-review)
5. GitHub Actions cookbook — [docs.factory.ai/cli/droid-exec/cookbook/github-actions](https://docs.factory.ai/cli/droid-exec/cookbook/github-actions)
6. Skills documentation — [docs.factory.ai/cli/configuration/skills](https://docs.factory.ai/cli/configuration/skills)
7. MCP with Factory Bridge — [docs.factory.ai/web/machine-connection/factory-bridge/model-context-protocol](https://docs.factory.ai/web/machine-connection/factory-bridge/model-context-protocol)
8. Building Interactive Apps with Droid Exec — [docs.factory.ai/guides/building/droid-exec-tutorial](https://docs.factory.ai/guides/building/droid-exec-tutorial)
9. Factory Release 1.8 changelog — [docs.factory.ai/changelog/1-8](https://docs.factory.ai/changelog/1-8)
10. Factory GA announcement — [factory.ai/news/factory-is-ga](https://factory.ai/news/factory-is-ga)
11. NEA investment blog post — [nea.com/blog/factory-the-platform-for-agent-native-development](https://www.nea.com/blog/factory-the-platform-for-agent-native-development)
12. SiliconANGLE coverage — [siliconangle.com/2025/09/25/factory-unleashes-droids-software-agents-50m-fresh-funding](https://siliconangle.com/2025/09/25/factory-unleashes-droids-software-agents-50m-fresh-funding/)
13. Sid Bharath deep dive guide — [siddharthbharath.com/factory-ai-guide](https://www.siddharthbharath.com/factory-ai-guide/)
14. Latent Space podcast — [latent.space/p/factory](https://www.latent.space/p/factory)
15. Factory GitHub repo — [github.com/Factory-AI/factory](https://github.com/Factory-AI/factory)
16. Droid Mode (daemon-backed MCP) — [github.com/Gitmaxd/droid-mode](https://github.com/Gitmaxd/droid-mode)
17. GitHub Issue #169 (custom models in headless) — [github.com/Factory-AI/factory/issues/169](https://github.com/Factory-AI/factory/issues/169)
18. Factory BusinessWire press release — [businesswire.com](https://www.businesswire.com/news/home/20250925993478/en/)
19. TDD orchestration guide (Medium) — [medium.com/@silas_27632](https://medium.com/@silas_27632/how-to-make-droids-code-for-hours-using-test-driven-development-and-smart-orchestration-in-factory-a-40838d66e048)
20. Automated Documentation cookbook — [docs.factory.ai/guides/droid-exec/document-automation](https://docs.factory.ai/guides/droid-exec/document-automation)
