# GitHub Copilot for Agent Adapter Integration

> **Date:** February 24, 2026  
> **Purpose:** GitHub Copilot reference for building a vendor-agnostic agent adapter framework — covering all execution contexts (CI/headless, interactive IDE, custom web UI, messaging platforms, programmatic API) with comparison tables and mapping notes against Factory.AI Droids throughout.

---

## 1. Why This Document Exists

This is not a product overview of GitHub Copilot. It exists because you're building an adapter layer — a `CopilotTransport` and `CopilotProvider` that sit behind the same interface as your `FactoryTransport` — and Copilot's surface area is fragmented across many different execution contexts, products, protocols, and trust models.

The key architectural questions this document addresses:

- How does Copilot's CLI SDK (JSON-RPC over stdio) map to Factory's `stream-jsonrpc` transport, and can the same adapter code drive both a CI step and a custom web UI?
- Where does `defineTool()` align with Factory's MCP-based tool injection?
- What is the Copilot Coding Agent's actual execution environment, and how does it compare to `droid exec --auto high` in isolated environments?
- What are the concrete trigger mechanisms for autonomous issue-to-PR workflows?
- How do `.github/copilot-instructions.md` and custom agents (`*.agent.md`) compare to `AGENTS.md`, Factory Skills, and custom Droids?
- What does Agent HQ mean for the adapter — is it a complement or a competitor?
- What are the genuine gaps and things you'd have to discover empirically?

---

## 2. The Copilot Surface Map

Before diving in, you need to hold this map in your head. Copilot is not one product — it is a set of products that share an underlying model infrastructure but have different protocol surfaces:

| Surface | Mode | Where | Primary Interface |
|---|---|---|---|
| **Coding Agent** | Fully autonomous, async | GitHub.com cloud (Actions VMs) | Issue assignment, agents panel, @copilot mention |
| **Agent Mode** (IDE) | Synchronous, interactive, local | VS Code, JetBrains, Eclipse, Xcode | Chat UI in editor |
| **Copilot Chat** (IDE) | Ask/explain mode, local | Same IDEs | Chat UI in editor |
| **Copilot CLI** | Interactive + programmatic (`-p`) | Terminal (npm: `@github/copilot`) | Terminal TUI + one-shot via `-p` |
| **Copilot SDK** | Programmatic, server mode | Your application code | JSON-RPC over stdio/TCP via `CopilotClient` |
| **Code Review** | Triggered on PRs | GitHub.com | Rulesets or manual @copilot mention |
| **Agent HQ** | Multi-agent orchestration layer | GitHub.com, VS Code, Mobile | Agents panel, issue assignment, Mission Control |
| **Agentic Workflows** | CI-native autonomous tasks | GitHub Actions | Markdown files in `.github/workflows/` |
| **GitHub.com Chat** | PR summaries, issue chat | github.com web UI | Built-in chat bubbles |
| **Slack/Teams** | Task assignment from messaging | Slack, Teams | @copilot / @github mentions |

---

## 3. Copilot Coding Agent (Cloud/Autonomous)

This is Copilot's analogue to Factory's `droid exec --auto high` in an isolated container. It is completely separate from agent mode in the IDE — it runs in GitHub's cloud on GitHub-hosted Actions runners and works asynchronously.

### 3.1 What It Does

When assigned a task, the coding agent:

1. Spins up an ephemeral Ubuntu Linux development environment powered by GitHub Actions
2. Clones the repository and runs any `copilot-setup-steps.yml` preinstall steps
3. Analyzes the codebase using RAG-powered code search
4. Makes code changes, runs tests, and iterates
5. Pushes commits to a `copilot/`-prefixed branch
6. Opens a draft pull request tagged `[WIP]`
7. Once done, updates the PR description and requests review from the assigning user
8. Responds to `@copilot` mentions in PR comments to iterate further

Session timeout is 60 minutes. The agent can only work on one PR per issue assignment — one-to-one, not one-to-many.

### 3.2 Trigger Mechanisms

This is critical for adapter design, since Factory offers both issue assignment and direct CLI invocation while Copilot's cloud agent only activates through GitHub-native events.

| Trigger | How | Notes |
|---|---|---|
| Issue assignment | Set assignee to `@copilot` on github.com, Mobile, or Agents Panel | Most common; fires immediately |
| VS Code delegation | `/delegate TASK` in CLI, or "Delegate to coding agent" button in Chat view | Forwards current chat context to the cloud agent |
| Agents panel | `github.com/copilot/agents` — new task form | Available from any page on github.com |
| PR comment | `@copilot` mention on an existing coding agent PR | Causes agent to iterate |
| Agent HQ (Pro+/Enterprise) | `@claude`, `@codex` mentions or agent picker | Routes to Claude/Codex/Copilot per your choice |
| GitHub Mobile | Assign issue via mobile app | Same cloud agent |
| Linear / Azure Boards | Task assignment via integrations | Context travels with the task |

**What's missing vs. Factory:** There is no documented REST or GraphQL API to programmatically assign an issue to the Copilot coding agent and get a structured response back — the equivalent of Factory's `droid exec --output-format json`. Issue assignment is the only reliable programmatic trigger. Copilot surfaces do not expose the Agent HQ agent-assignment `agent_assignment` parameter in a public API at this time (empirically undocumented as of Feb 2026).

**For your adapter:** You cannot fire Copilot's cloud agent from a GitHub Actions step the same way you can run `droid exec`. You can `gh issue create` + `gh issue edit --add-assignee github-copilot[bot]`, but there is no way to block on the result or get structured output back into the same workflow run.

### 3.3 Execution Environment

| Property | Copilot Coding Agent | Factory `droid exec --auto high` |
|---|---|---|
| Runtime | GitHub-hosted Ubuntu Actions runner | Isolated CI/Docker container (your infra) |
| VM isolation | GitHub-hosted runner (or self-hosted) | Whatever you provide |
| Internet access | Firewall ON by default; recommended allowlist + custom allowlist | No built-in firewall; environment-level controls |
| Branch policy | Can only push to `copilot/*` branches | No branch restrictions in default config |
| CI/CD gating | Your workflows don't run until you manually approve | `--auto high` allows full `git push`; no human gate |
| Session timeout | 60 minutes | No enforced timeout |
| Custom environment | `copilot-setup-steps.yml` (pre-run Actions job) | You control the container |

### 3.4 Firewall and Network

The coding agent has a built-in firewall enabled by default. The **recommended allowlist** covers OS package repos (Debian, Ubuntu, Red Hat), container registries (Docker Hub, Azure CR, AWS ECR), language package registries (npm, PyPI, crates.io, etc.), and common certificate authorities. The GitHub MCP server is always allowed.

You can customize via repository settings → Copilot → Coding agent → Custom allowlist:

```
# Allow by domain (includes subdomains)
packages.contoso.corp

# Allow by URL prefix (exact path + descendants)
https://artifacts.contoso.corp/internal-registry/
```

The firewall only applies to processes the agent starts via its Bash tool. **It does not apply to MCP server connections** — those bypass the firewall entirely. This is a documented security limitation.

### 3.5 Custom Instructions for the Coding Agent

At the repo level, `.github/copilot-instructions.md` is the primary instruction file — the direct analogue of `AGENTS.md`. It is read by the coding agent before starting work.

```markdown
# Copilot Instructions

## Stack
- Python 3.11, FastAPI, PostgreSQL (SQLAlchemy 2.0)
- Tests: pytest with fixtures in tests/conftest.py

## Coding Standards
- All functions must have type hints and a docstring
- Use snake_case for variables and functions

## Definition of Done
- Feature implemented, existing tests pass, new tests added
- No lint errors (`ruff check .`)
- PR includes migration notes if schema changed
```

This file is also read by agent mode in IDEs and Copilot Chat — it applies across all surfaces. Additional repository-specific instructions can be provided via Settings → Copilot → Custom instructions (a text field separate from the file).

| Instruction Scope | Factory | Copilot |
|---|---|---|
| Repo-level | `AGENTS.md` at root | `.github/copilot-instructions.md` |
| Subdirectory-level | Nested `AGENTS.md` files | No subdirectory instructions yet |
| Org-level | Org-level memory + org skills in shared `.factory/` | Custom agents in `{org}/.github-private` repo; org-level MCP registry |
| User-level | `~/.factory/` personal settings | `~/.copilot/instructions/*.instructions.md` (CLI only, as of Feb 2026) |

### 3.6 Environment Setup: copilot-setup-steps.yml

Before the agent starts work, GitHub runs a special job called `copilot-setup-steps` from `.github/workflows/copilot-setup-steps.yml`. This is equivalent to the pre-execution setup you might do in a Docker container before running `droid exec`.

```yaml
name: "Copilot Setup Steps"
on:
  workflow_dispatch:
  push:
    paths:
      - .github/workflows/copilot-setup-steps.yml

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: pip install -r requirements-dev.txt
```

The job name **must** be `copilot-setup-steps` exactly. Any other name is silently ignored. Copilot is given its own token separately — the setup job runs with the permissions you specify, not the agent's token. Supported runners: Ubuntu x64 and Windows 64-bit only (macOS not supported). Self-hosted runners work, recommended for internal network access.

### 3.7 MCP in the Coding Agent (Remote HTTP Only)

The coding agent supports MCP servers configured in repository settings (Settings → Copilot → Coding agent → MCP configuration). Config is JSON:

```json
{
  "mcpServers": {
    "azure": {
      "type": "http",
      "url": "https://mcp.azure.com/v1",
      "headers": {
        "Authorization": "Bearer ${COPILOT_MCP_AZURE_TOKEN}"
      }
    },
    "playwright": {
      "type": "local",
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

**Critical constraint: No OAuth support.** Remote MCP servers that use OAuth for auth are not supported by the coding agent. Only API key / bearer token headers (injected via `COPILOT_MCP_*`-prefixed secrets in the Copilot environment).

**Note on local vs. remote:** The configuration uses `"type": "local"` for stdio servers in agent profiles (and the agent docs), but in repository-level config the equivalent is a `command`-based stdio server. The GitHub MCP server and Playwright MCP server are available out-of-box.

MCP secrets must be named with the `COPILOT_MCP_` prefix in the repository's Copilot environment to be available to MCP configuration:

```
COPILOT_MCP_AZURE_TOKEN → exposed as ${COPILOT_MCP_AZURE_TOKEN} in the JSON config
COPILOT_MCP_DATABASE_URL → exposed as ${COPILOT_MCP_DATABASE_URL}
```

**Adapter implication:** Factory's MCP support in CLI mode allows stdio servers configured locally. The coding agent only supports remote HTTP (no OAuth) + stdio via local command (but not from the developer's local machine — it runs on the Actions runner). There is no equivalent to Factory Bridge's local process brokering for the cloud coding agent.

### 3.8 Hooks

The coding agent supports hooks — shell commands triggered at lifecycle events during agent execution. These are defined in `.github/copilot-coding-agent.json` or through the repository settings, and run in the agent's development environment. Use cases: validation, security scanning, logging, custom workflow automation at key points like pre-edit and post-test.

---

## 4. Copilot Chat and Agent Mode (IDE)

### 4.1 The Three IDE Modes

Copilot in the IDE operates in three distinct modes, accessible via a dropdown in the VS Code chat panel:

| Mode | What It Does | Factory Analogue |
|---|---|---|
| **Ask** | Answers questions, explains code, no edits | Knowledge Droid (read-only) |
| **Edit** | Makes targeted edits to specified files | Code Droid with bounded scope |
| **Agent** | Autonomous multi-step task completion, can install deps, run tests, loop | Factory interactive TUI (`droid` without `exec`) |

In agent mode, the underlying model has access to tools: `read_file`, `list_dir`, `run_terminal`, `apply_edit`, and more. It reads files, runs code, identifies failures, and loops back to fix them — all within a single request, without leaving the editor. You stay in the loop in real time; every file change and terminal command is proposed before execution by default (but can be approved session-wide).

### 4.2 IDE Support Matrix

| Feature | VS Code | JetBrains | Eclipse | Xcode | Visual Studio |
|---|---|---|---|---|---|
| Agent mode | ✅ GA | ✅ GA | ✅ GA | ✅ GA | ✅ GA |
| Custom agents | ✅ GA | ✅ Preview | ✅ Preview | ✅ Preview | ✅ GA |
| MCP (stdio) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Delegate to coding agent | ✅ | Partial | Partial | Partial | ✅ |
| Next edit suggestions | ✅ | ✅ GA | ✅ | ✅ | — |

### 4.3 Delegation to the Cloud Agent

From within an interactive CLI or IDE session, you can push the current task to the cloud coding agent:

**CLI:**
```bash
# Commit current changes to a new branch, then hand off to coding agent
copilot /delegate "Refactor the auth module to use JWT refresh tokens"
# Copilot returns a PR link; coding agent takes over asynchronously
```

**VS Code:** "Delegate to coding agent" button appears in the Chat view for repos where the agent is enabled. Current chat context (including file references) is forwarded to the cloud agent.

This is the equivalent of Factory CLI's interactive → headless handoff pattern.

### 4.4 Spaces (Persistent Context)

GitHub Copilot Spaces (replaced Knowledge Bases, November 2025) are collaborative containers for persistent Copilot context. You pull in repositories, issues, and documentation files; Copilot Chat answers with full context of everything in the Space. Spaces can be shared publicly or with specific teammates.

This is the closest Copilot equivalent to Factory's Org Memory + spec-saving to `.factory/docs/`. The key difference: Factory's memory is automatic and AI-generated from task execution; Spaces are manually curated by the user.

---

## 5. Copilot CLI and SDK

This is the most important section for adapter design. The CLI and SDK are the programmatic layer that can drive both CI automation and custom web UIs — the same architectural role as Factory's `droid exec --input-format stream-jsonrpc`.

### 5.1 Copilot CLI

The Copilot CLI (`@github/copilot` on npm) replaced the deprecated `gh-copilot` extension in October 2025. It is in public preview.

**Installation:**
```bash
npm install -g @github/copilot
# Authenticate via GitHub
gh auth login  # or set COPILOT_GITHUB_TOKEN env var
# Verify
copilot --version
```

**Config location:** `~/.copilot/config.json` (overridable via `XDG_CONFIG_HOME`)  
**MCP config:** `~/.copilot/mcp-config.json` (or manage via `/mcp add` slash command)  
**Agents:** `~/.copilot/agents/*.agent.md`  
**Instructions:** `~/.copilot/instructions/*.instructions.md` (as of v0.0.412, Feb 2026)

**Default model:** Claude Sonnet 4.6 (as of late 2025). Override with `COPILOT_MODEL` env var or `--model` flag.

#### Two Modes

**Interactive:**
```bash
# Start a persistent session
copilot
# Inside a session, slash commands available:
# /agent my-custom-agent
# /mcp list
# /delegate "task description"  → hands off to coding agent
# /allow-all  → approve all tools
# /yolo       → shorthand for --allow-all
# /share      → save session as Markdown or GitHub Gist
# /session    → view session info
# /fleet "goal"  → multi-agent parallel orchestration
# Shift+Tab → cycle between ask/plan/autopilot modes
```

**Programmatic (`-p` flag):**
```bash
# One-shot, non-interactive
copilot -p "Analyze the authentication module and list security issues"

# With tool permissions (file reads/writes allowed)
copilot -p "Refactor the login handler to use async/await" --allow-tool=apply_edit

# Full autopilot — all tools pre-approved
copilot -p "Fix failing tests" --allow-all-tools --autopilot --max-autopilot-continues 10

# Model selection
copilot -p "task" --model "gpt-5.2"

# Resume a previous session
copilot --resume -p "continue the refactoring"

# Exit code behavior (critical for CI): non-zero on permission errors or communication errors
```

**Comparing to `droid exec`:**

| Concern | Factory `droid exec` | Copilot CLI `-p` |
|---|---|---|
| One-shot invocation | `droid exec "prompt"` | `copilot -p "prompt"` |
| Output format | `--output-format json` gives structured result | Stdout text only; no structured JSON output mode |
| Permission tiers | `--auto low/medium/high` tiered model | `--allow-tool`, `--deny-tool`, `--allow-all-tools`, `--yolo` |
| Session continuation | `--session-id <id>` | `--resume` (resumes last session; no explicit ID passing) |
| Exit codes | Non-zero on failure | Non-zero on permission/communication errors |
| Model selection | `-m model-id` | `--model model-id` or `COPILOT_MODEL` env var |
| Reasoning effort | `--reasoning-effort off/low/medium/high` | Not exposed in CLI; available in SDK only |
| Working directory | `--cwd <path>` | Must `cd` to directory before invoking |

**Key gap for CI:** Copilot CLI's `-p` mode does not have a structured JSON output format equivalent to Factory's `--output-format json`. You get stdout text. To get structured output from the CLI in CI, you must parse text or use the SDK (which communicates via JSON-RPC).

### 5.2 Copilot SDK

The `@github/copilot-sdk` npm package (TypeScript, Python, Go, .NET; all in technical preview as of February 2026) wraps the Copilot CLI running in server mode. This is the transport layer for custom web UIs and programmatic multi-turn flows.

**Installation:**
```bash
npm install @github/copilot-sdk zod   # TypeScript/Node
pip install github-copilot-sdk        # Python
go get github.com/github/copilot-sdk/go  # Go
```

**The architecture:**
```
Your Application (CopilotClient)
         ↓
    JSON-RPC (stdio or TCP)
         ↓
  Copilot CLI process (server mode)
         ↓
  GitHub Copilot API
```

The SDK spawns and manages the CLI process lifecycle automatically. You can also run the CLI in server mode externally and point multiple SDK clients at it — useful for shared development environments or debugging.

#### Basic Usage

```typescript
import { CopilotClient, defineTool } from "@github/copilot-sdk";
import { z } from "zod";

const client = new CopilotClient({
  // Auth: use logged-in user (default) OR explicit token
  githubToken: process.env.GITHUB_TOKEN, // takes priority over logged-in user
  useStdio: true,          // stdio transport (default); false = TCP
  // logLevel: 'debug',    // optional
});

await client.start();

const session = await client.createSession({
  model: "claude-sonnet-4-6",  // or "gpt-5.2", "gpt-4.1", etc.
  streaming: true,
  reasoningEffort: "medium",   // "low" | "medium" | "high" | "xhigh"
  systemMessage: { content: "You are a security-focused code reviewer..." },
  infiniteSessions: {
    enabled: true,
    backgroundCompactionThreshold: 0.80,  // start compacting at 80% context
    bufferExhaustionThreshold: 0.95,      // block at 95% until compaction done
  },
  tools: [
    defineTool("lookup_issue", {
      description: "Fetch issue details from our tracker",
      parameters: z.object({
        id: z.string().describe("Issue identifier"),
      }),
      handler: async ({ id }) => {
        const issue = await fetchIssue(id);
        return issue;  // any JSON-serializable value
      },
    }),
  ],
});

// Streaming: listen to events
session.on("assistant.message_delta", (event) => {
  process.stdout.write(event.data.deltaContent);
});
session.on("session.idle", () => {
  console.log("\n[done]");
});

// Send a prompt
await session.sendAndWait({ prompt: "Analyze the auth module for security issues" });

// Multi-turn
await session.sendAndWait({ prompt: "Now fix the issues you identified" });

// Cleanup
await session.destroy();
await client.stop();
```

#### SDK Event Model vs. Factory stream-jsonrpc

| Concept | Factory `stream-jsonrpc` | Copilot SDK |
|---|---|---|
| Session init | `system` event (tools, model, cwd) | `client.start()` + `createSession()` |
| Send message | Write `message` JSONL to stdin | `session.sendAndWait()` or `session.send()` |
| Streaming response | `message` events with `role: "assistant"` | `assistant.message_delta` events |
| Tool invocation | `tool_call` event (toolName, parameters) | Automatic via `defineTool()` handler |
| Tool result | `tool_result` event | Return value from handler |
| Completion signal | `completion` event with `finalText` | `session.idle` event |
| Session ID | `session_id` field on `completion` event | `session.workspacePath` (implicit; no explicit ID passing between calls) |
| Reasoning events | Not in Factory's public protocol | Toggleable via `Ctrl+T` in CLI; not exposed as SDK events |

**Critical difference for the adapter:** Factory's session ID is an explicit string you extract and re-pass with `--session-id` to continue a session across separate process invocations. Copilot's SDK manages session state in-process — there is no session ID to pass between independent process calls. For multi-step CI workflows, you either keep the SDK client alive across steps (single process), or you accept that each step starts a fresh session.

#### Hooks

The SDK supports event-level hooks for intercepting and modifying tool calls:

```typescript
// Pre-tool hook — can block operations
client.on('pre_tool_use', (input) => {
  if (input.tool_name === 'shell' && input.parameters.command?.includes('rm -rf')) {
    return { allow: false, reason: "Dangerous deletion blocked" };
  }
  return { allow: true };
});

// Session lifecycle hooks
client.on('session_start', ({ sessionId, timestamp }) => {
  console.log(`Session ${sessionId} started`);
});

client.on('session_end', ({ sessionId, durationMs }) => {
  console.log(`Session ended after ${durationMs}ms`);
});
```

This maps conceptually to Factory's lifecycle hooks (`.factory/hooks/`) but is in-process, not shell-based. The Factory hooks system is closer to GitHub Actions steps; the SDK hooks are closer to middleware.

#### BYOK (Bring Your Own Key)

As of Feb 2026, the SDK supports BYOK — you can configure your own API keys from OpenAI, Azure AI Foundry, or Anthropic without a GitHub Copilot subscription:

```typescript
const client = new CopilotClient({
  // BYOK: use custom provider instead of Copilot subscription
  provider: {
    type: "openai",        // "openai" | "azure" | "anthropic"
    apiKey: process.env.OPENAI_API_KEY,
    model: "gpt-4o"
  }
});
```

#### Infinite Sessions (Context Management)

The SDK automatically handles context window exhaustion via background compaction:

- Compaction starts when context hits `backgroundCompactionThreshold` (default 80%)
- Agent blocks at `bufferExhaustionThreshold` (default 95%) until compaction completes
- Workspace state is preserved at `~/.copilot/session-state/{sessionId}/`

This is comparable to Factory's lazy-loading of context, but implemented as automatic rolling compaction rather than lazy retrieval.

#### Multi-Language Support

The SDK is available in TypeScript/Node, Python, Go, and .NET, all communicating with the same CLI via JSON-RPC. The community has unofficial SDKs for Java, Rust, and C++.

**Python example:**
```python
from github_copilot_sdk import CopilotClient, DefineTool, Param

client = CopilotClient()
await client.start()

session = await client.create_session(model="gpt-4.1")
response = await session.prompt("Analyze this codebase for security vulnerabilities")
await client.stop()
```

**Go example:**
```go
client := copilot.NewClient(nil)
client.Start(ctx)

session, _ := client.CreateSession(ctx, &copilot.SessionConfig{
    Model: "gpt-4.1",
})
response, _ := session.Prompt(ctx, "Analyze this codebase")
```

---

## 6. Custom Agents

Custom agents are Copilot's answer to Factory's Custom Droids — file-based agent definitions that specialize Copilot's behavior for specific tasks. They exist in multiple scopes.

### 6.1 Agent Profile Format

Agent profiles are Markdown files with YAML frontmatter, using the `.agent.md` extension:

```markdown
---
name: security-auditor
description: Focused security code reviewer that checks for OWASP Top 10 issues
model: claude-opus-4-5
tools:
  - read
  - search
  - fetch
  - github-mcp/get_issue
mcp-servers:
  security-scanner:
    type: local
    command: node
    args: [./tools/security-mcp-server.js]
---

# Security Auditor

You are a security-focused code reviewer with deep expertise in OWASP Top 10 vulnerabilities.

## Instructions
- Only flag issues that have a clear security impact
- Classify each finding by severity: Critical, High, Medium, Low
- Provide a concrete remediation for each finding
- Do not suggest style or architecture changes unless they have security implications
```

Maximum prompt length: 30,000 characters.

### 6.2 Scopes and Locations

| Scope | Location | Availability |
|---|---|---|
| Repository | `.github/agents/*.agent.md` | All contributors to that repo |
| Organization | `{org}/.github-private/.github/agents/*.agent.md` | All repos in the org |
| User (CLI only) | `~/.copilot/agents/*.agent.md` | Your terminal sessions |
| VS Code workspace | `.github/agents/` (same path) or user profile | IDE sessions |

The lowest-level configuration takes precedence when there are name conflicts between scopes. This matches Factory's project vs. personal skill scoping.

### 6.3 Comparing to Factory Custom Droids

| Property | Factory Custom Droids | Copilot Custom Agents |
|---|---|---|
| File format | Markdown + YAML frontmatter (`.md` in `.factory/droids/`) | Markdown + YAML frontmatter (`.agent.md` in `.github/agents/`) |
| Model selection | `model: claude-sonnet-4-5-20250929` | `model: claude-opus-4-5` — some IDE-specific properties |
| Tool selection | `tools: [Read, Search]` | `tools: ["read", "search", "fetch"]` — aliases available |
| Autonomy control | `autonomy: low` per-agent | No per-agent autonomy level; controlled via CLI flags or session |
| Invocation | `/droid-name` or automatic by delegator | `/agent agent-name` (CLI) or dropdown (IDE); auto by Copilot when relevant |
| Prompt visible | Yes (you write it) | Yes (you write it) |
| Multi-agent handoffs | Via delegator droid pattern | `handoffs:` YAML property (VS Code) — not yet supported for coding agent on github.com |
| Community marketplace | Limited | `github/awesome-copilot` repo; partner agents (PagerDuty, JFrog, Neon, etc.) |

**Key gap:** Copilot custom agents do not support the `autonomy:` frontmatter property. You set autonomy at the CLI invocation level (`--allow-all-tools`, etc.), not per-agent definition. Factory lets you encode a safe permission envelope directly in the agent file.

### 6.4 CLI Agent Invocation

```bash
# Interactive: switch to a custom agent
copilot /agent security-auditor

# Programmatic: invoke specific agent in one-shot
copilot --agent=security-auditor -p "Scan the payment module"

# Programmatic: invoke partner agent (from awesome-copilot marketplace)
copilot --agent=pagerduty-incident-responder \
  --prompt "Summarize active incidents and propose investigation steps"
```

---

## 7. Copilot Code Review

### 7.1 Zero-Code Automatic Review via Rulesets

Copilot code review can be configured to run automatically on every PR without writing any workflow YAML:

1. Go to repository Settings → Rules → Rulesets
2. Create a new branch ruleset targeting your protected branches
3. Add the rule: **"Request a review from Copilot"**
4. Save

This is the zero-code setup equivalent. The ruleset triggers Copilot as a required reviewer on every PR that matches the target pattern. Copilot posts inline suggestions as PR review comments.

**Important limitation:** Once a PR has been reviewed by Copilot, there is no API to re-trigger a review after new commits are pushed. You must manually click "Re-request review" in the GitHub UI — this breaks any CI automation that expects iterative AI review to be fully automated.

### 7.2 Manual Review Trigger

```bash
# In a PR comment body, @mention Copilot
@copilot please review this PR focusing on security issues
```

Or from VS Code: right-click a PR in the GitHub Pull Requests extension → "Request Copilot Review."

### 7.3 Code Review + Coding Agent Integration

An emerging pattern: Copilot code review can pass its suggestions directly to the coding agent to auto-apply fixes. This creates a two-step loop — review finds issues, agent creates a fix PR — without requiring any additional workflow code. Available for Pro/Pro+ plans.

### 7.4 Copilot Code Review vs. SDK-Powered Custom Review

| Approach | Setup | Flexibility | Output |
|---|---|---|---|
| Ruleset trigger | Zero code | Fixed Copilot behavior | PR inline comments |
| `@copilot` mention | One comment | Fixed Copilot behavior | PR inline comments |
| SDK-powered (your workflow) | Write code | Full customization | Whatever you build |
| `droid exec` (Factory equivalent) | Workflow YAML | Full customization | File edits, comments via `gh` CLI |

Factory's code review cookbook uses `droid exec --auto high --model claude-sonnet -f prompt.txt` + `gh` CLI for inline comments. The Copilot equivalent either uses the managed review (less controllable) or uses the SDK to build a custom review agent.

---

## 8. Agent HQ and Third-Party Agent Integrations

### 8.1 What Agent HQ Is

Agent HQ (announced October 2025, Claude + Codex launched February 4, 2026) is GitHub's multi-agent orchestration layer. It provides a unified interface — the **Agents Panel** and **Mission Control** — for assigning, monitoring, and managing tasks across Copilot, Claude (Anthropic), OpenAI Codex, and custom agents.

**Access:** Copilot Pro+ ($39/month) or Copilot Enterprise. Each agent session consumes one premium request.

**Available agents as of February 2026:**
- **GitHub Copilot** — the native agent
- **Claude by Anthropic** — in public preview for Pro+/Enterprise
- **OpenAI Codex** — in public preview for Pro+/Enterprise

**Trigger mechanics for third-party agents:**
- `@claude` mention in an issue or PR comment
- `@codex` mention in an issue or PR comment  
- Agent picker dropdown when assigning issues
- Agents panel at `github.com/copilot/agents`
- From VS Code Copilot Chat after installing Codex in VS Code Insiders

### 8.2 What Agent HQ Means for the Adapter

Agent HQ is **above** your adapter's abstraction layer. It is GitHub's own vendor-agnostic layer for users on the GitHub.com surface. Your adapter operates at a lower level — at the SDK/transport level where you're calling CLI processes or making API calls directly.

The relationship:
- **Agent HQ** = end-user delegation surface (GitHub.com UI + VS Code UI)
- **Your adapter** = programmatic infrastructure abstraction (CI pipelines, custom web UIs, enterprise tooling)

They are complementary:
- Agent HQ lets users assign `@claude` from a GitHub issue
- Your adapter lets your CI/CD pipeline call Factory or Copilot with the same workflow code

The most relevant Agent HQ capability for the adapter is the possibility of a future `agent_assignment` REST/GraphQL API that would let you programmatically assign issues to Claude or Codex through GitHub's unified layer — bypassing the need for separate API clients for each. As of Feb 2026, this API is not yet documented publicly.

### 8.3 Multi-Agent Parallelism

Agent HQ supports assigning the same issue to multiple agents simultaneously to compare implementations. This is a UI-level feature, not something the adapter needs to handle internally — but it's worth noting as context for how enterprise teams are evaluating agents.

---

## 9. MCP and Extensibility Across Contexts

### 9.1 MCP Support Matrix

| Copilot Surface | Transport | Notes |
|---|---|---|
| Copilot CLI (local) | stdio (local process) | `~/.copilot/mcp-config.json`; `/mcp add` command |
| Copilot SDK (local) | stdio + HTTP | Via `mcpServers` in session config |
| Agent mode in IDE | stdio + HTTP | Configured in VS Code settings or `.vscode/mcp.json` |
| Coding Agent (cloud) | HTTP only (no OAuth) | Repository settings JSON; secrets via `COPILOT_MCP_*` |
| Custom agents | HTTP + local command | `mcp-servers:` YAML in `.agent.md` |

This maps cleanly to Factory's MCP support:

| Factory Surface | Transport |
|---|---|
| CLI (`droid exec`) | stdio (local process) |
| Factory Bridge / web | HTTP (remote endpoint) |
| Cloud execution (web app) | HTTP only |

Both platforms have the same local-vs-cloud constraint: local stdio MCP servers work only in local contexts (CLI, IDE, local SDK), while cloud/autonomous agents require HTTP endpoints.

**Practical implication for the adapter:** If you want the same tool logic available to both Copilot's cloud coding agent and Factory's `droid exec`, you need an HTTP MCP server. For local CLI contexts, stdio is fine on both sides.

### 9.2 Copilot CLI MCP Configuration

```json
// ~/.copilot/mcp-config.json
{
  "mcpServers": {
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..." }
    },
    "quality-gate": {
      "type": "stdio",
      "command": "node",
      "args": ["./tools/quality-gate-mcp-server.js"]
    },
    "remote-service": {
      "type": "http",
      "url": "https://mcp.your-service.com/v1"
    }
  }
}
```

The Copilot CLI ships with the GitHub MCP server pre-configured (giving access to repos, issues, PRs, workflows, commits out of the box). You extend it, you don't replace it.

### 9.3 Org-Level MCP Registry

For enterprise governance, Copilot supports an MCP registry — a curated list of approved servers at the org or enterprise level. Administrators configure this via Settings → AI controls → MCP.

**Two policies:**
- `Allow all` (default): Your registry appears as recommendations; devs can use any MCP server
- `Registry only`: Only servers listed in the registry are permitted; all others blocked at runtime

**Registry format:** The v0.1 MCP registry spec, served via any HTTPS endpoint that responds to:
- `GET /v0.1/servers` → list of all servers
- `GET /v0.1/servers/{name}/versions/latest` → latest version of a server
- `GET /v0.1/servers/{name}/versions/{version}` → specific version

**Azure API Center** is the reference implementation — free tier available, provides a managed MCP-compatible API catalog. Base URL format: `https://{name}.data.{location}.azure-apicenter.ms/workspaces/default` (no path suffix in the registry URL setting).

**Static hosting alternative:** Serve a valid registry JSON from GitHub Pages, S3, or any HTTPS endpoint.

**Known limitation (as of late 2025):** The registry policy enforcement had a gap — local server enforcement only validated server IDs, not command paths or environment variables. Stricter enforcement was added later. Currently remote servers are validated against both server name and install URL.

Factory has no equivalent org-level registry governance. Factory Bridge's `mcp.json` is per-developer, not org-enforced.

---

## 10. Agentic Memory

### 10.1 How It Works

Copilot's agentic memory (public preview, January 15, 2026) lets agents build a persistent understanding of repositories across sessions. Memories are structured facts with code citations:

```json
{
  "subject": "API version synchronization",
  "fact": "API version must match between client SDK, server routes, and documentation.",
  "citations": [
    "src/client/sdk/constants.ts:12",
    "server/routes/api.go:8",
    "docs/api-reference.md:37"
  ],
  "reason": "If the version is not kept synchronized, the integration fails silently."
}
```

Each memory is validated against the current codebase before use: the agent checks citations against the live code. If the code contradicts the memory, a corrected version is stored. This prevents stale memories from causing wrong suggestions.

### 10.2 Characteristics

| Property | Value |
|---|---|
| Scope | Per-repository (strictly — not cross-repo, not cross-org) |
| Who creates | Only contributors with write access, when their Copilot Memory is enabled |
| Who reads | Any Copilot user with appropriate repository access |
| Sharing | Shared across Copilot surfaces for the same repo (coding agent, code review, CLI) |
| Expiry | Automatic after 28 days unless refreshed by re-validation |
| Management | Repository Settings → Copilot → Memory (view + delete) |

### 10.3 Comparison to Factory Memory

| Dimension | Factory | Copilot |
|---|---|---|
| Scope | Org-level (shared) + User-level (personal) | Repository-level only |
| Persistence | Indefinite (manual deletion) | 28-day auto-expiry unless refreshed |
| Cross-repo | Org memory spans repos in the org | Hard no — repo isolation |
| Generation | AI-generated from task execution | AI-generated during task execution |
| Validation | Not documented as citation-based | Citation-based; verified before use |
| User control | User edits + explicit memory management | Repository owner deletes; per-user enablement |
| External integrations | GitHub, Jira, Slack, PagerDuty, Sentry, Notion can feed context | GitHub repo only (currently) |

**CLI memory (as of v0.0.412, Feb 19, 2026):** The CLI shipped experimental cross-session memory in v0.0.412 — the CLI can now answer questions about work from previous CLI sessions (files edited, PRs opened, issues triaged). Implementation details are not fully documented; GitHub indicated it likely uses the same underlying memory system.

---

## 11. File-Based Instructions and the SPARK Connection

### 11.1 The Full Instructions Hierarchy

Copilot reads instructions from multiple locations at different scopes:

```
Priority order (highest to lowest):
1. Session-level tools and system message (SDK / defineTool)
2. Custom agent profile (YAML frontmatter + Markdown body)
3. .github/copilot-instructions.md (repo-level)
4. Repository custom instructions (Settings → Copilot → Custom instructions text field)
5. ~/.copilot/instructions/*.instructions.md (user-level, CLI only, Feb 2026+)
6. Org-level agents (.github-private repo)
```

### 11.2 Mapping to Factory and SPARK

| SPARK Concept | Factory Equivalent | Copilot Equivalent |
|---|---|---|
| Propagating instruction files | `AGENTS.md` | `.github/copilot-instructions.md` |
| Agent-specific instructions | Custom Droids (`.factory/droids/*.md`) | Custom agents (`.github/agents/*.agent.md`) |
| Reusable capabilities | Skills (`.factory/skills/*.md`) | Custom agents with scoped tools (partial) |
| Lifecycle triggers | Hooks (`.factory/hooks/`) | Coding agent hooks + SDK event hooks |
| Quality gates at PR level | GitHub Actions + `droid exec` | Code review rulesets + coding agent |
| Environment setup | Pre-execution container config | `copilot-setup-steps.yml` |

**Key architectural observation:** Both Factory and Copilot have converged on file-based markdown-with-YAML as the agent configuration format. A SPARK distribution system that writes `AGENTS.md` to a repo can trivially write `.github/copilot-instructions.md` with the same content (or a vendor-specific transformation). A system that writes `.factory/droids/security-auditor.md` can write `.github/agents/security-auditor.agent.md` with a similar structure.

The main difference: Factory's Skills (`disable-model-invocation: true`) have no direct Copilot equivalent — there is no way to mark a custom agent as non-auto-triggerable.

### 11.3 The awesome-copilot Repository

GitHub maintains `github/awesome-copilot` as the official community repository of `.github/copilot-instructions.md` examples and custom agent profiles. This is the discovery layer for community-contributed custom agents, analogous to Factory's community Droid templates.

---

## 12. GitHub Actions and CI/CD Integration

### 12.1 Copilot CLI in GitHub Actions

The most straightforward CI pattern — install the CLI, run a one-shot task:

```yaml
name: AI Code Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  copilot-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Copilot CLI
        run: npm install -g @github/copilot

      - name: Run review
        env:
          COPILOT_GITHUB_TOKEN: ${{ secrets.COPILOT_TOKEN }}
        run: |
          copilot -p "Review the staged changes in this PR for security issues.
          Post findings as a summary." \
            --allow-all-tools \
            --autopilot
```

**Authentication note:** `COPILOT_GITHUB_TOKEN` (or `GH_TOKEN`) must be a PAT or GitHub App token with Copilot access — not `GITHUB_TOKEN`, which doesn't have Copilot entitlements.

### 12.2 SDK in GitHub Actions

For structured output in CI — the SDK gives you programmatic control over the response, unlike CLI's text stdout:

```typescript
// ci-review.ts
import { CopilotClient } from "@github/copilot-sdk";
import * as fs from "fs";

const client = new CopilotClient({
  githubToken: process.env.COPILOT_TOKEN,
});

await client.start();

const session = await client.createSession({
  model: "gpt-5.2",
  systemMessage: { content: "You are a code reviewer. Output findings as JSON." },
});

let result = "";
session.on("assistant.message_delta", (e) => { result += e.data.deltaContent; });

await session.sendAndWait({
  prompt: `Review this PR diff and return a JSON array of findings: ${diff}`,
});

const findings = JSON.parse(result);
// Write to GITHUB_STEP_SUMMARY, create PR comments, etc.
fs.appendFileSync(process.env.GITHUB_STEP_SUMMARY!, 
  `## Code Review Findings\n${JSON.stringify(findings, null, 2)}`
);

await client.stop();
```

### 12.3 GitHub Agentic Workflows (Technical Preview, Feb 2026)

GitHub Agentic Workflows are a new abstraction layer on top of GitHub Actions — you write automation in Markdown instead of YAML, and the `gh aw` CLI compiles them to standard Actions workflows:

```markdown
<!-- .github/workflows/daily-triage.md -->
# Daily Issue Triage

**Trigger**: Every day at 9am UTC

**Goal**: For each new issue opened in the last 24 hours:
- Analyze the issue content
- Add appropriate labels (bug, feature, documentation, question)
- Write a brief triage comment explaining your classification
- Assign to the relevant team if it's a critical bug

**Constraints**:
- Read-only access to issues (do not close or delete)
- Only add labels that exist in the repository
- Do not assign issues unless clearly critical (P0/P1)
```

```bash
# Install the CLI extension
gh extension install github/gh-aw

# Compile Markdown to Actions YAML
gh aw compile .github/workflows/daily-triage.md

# Run manually
gh aw run daily-triage
```

Key properties:
- Runs as standard GitHub Actions
- Default: read-only permissions; write operations via "safe outputs" (predefined, reviewed operations)
- Supports Copilot CLI (default), Claude Code, OpenAI Codex as execution engines
- Deep GitHub integration via GitHub MCP Server
- Open source under MIT license

**Comparison to direct `droid exec` in Actions:** Agentic Workflows have tighter constraints by design (read-only default, safe-output gating). `droid exec` in Actions gives you full control but requires you to manage permissions, prompting, and safety manually.

### 12.4 The GITHUB_TOKEN Anti-Recursion Problem

This is the same issue you've already hit with Factory. GitHub Actions bot comments using `GITHUB_TOKEN` do not trigger other workflows (by design, to prevent infinite loops). Copilot faces the same constraint:

- Copilot posts PR comments and creates PRs using its own installation token — not `GITHUB_TOKEN`
- If you're building workflows where Copilot's output needs to trigger another workflow, use `workflow_dispatch` or `repository_dispatch` as the intermediary
- For creating comments that trigger other automations, use a PAT or GitHub App token instead of `GITHUB_TOKEN`

**Concrete pattern:**
```yaml
- name: Trigger downstream workflow after Copilot review
  run: |
    gh api repos/${{ github.repository }}/dispatches \
      --field event_type=copilot-review-complete \
      --field client_payload='{"pr": "${{ github.event.number }}"}'
  env:
    GH_TOKEN: ${{ secrets.APP_INSTALLATION_TOKEN }}  # PAT or App token, not GITHUB_TOKEN
```

---

## 13. Messaging and Web Surfaces

### 13.1 Copilot in Slack and Teams

GitHub Copilot supports task assignment from Slack and Teams — documented on the Agents page as a supported delegation surface. The mechanics are via the GitHub for Slack app and GitHub for Microsoft Teams app. When you assign an issue to Copilot from Slack, it triggers the same cloud coding agent as a GitHub.com issue assignment. No streaming response back to the Slack thread — you get a link to the draft PR.

**Comparison to Factory Slack:** Factory's `@factory` mention in Slack can trigger Droids with full streaming responses back to the thread. Copilot's Slack integration is more limited — it's a delegation surface, not a full interactive Slack bot. This is a meaningful gap if your adapter needs to support rich Slack-based interactions.

### 13.2 Building Custom Web UIs with the SDK

The Copilot SDK is explicitly designed to power custom web chat interfaces — analogous to how Factory's `stream-jsonrpc` powers the `droid-chat` example app.

**Pattern:**
```typescript
// Express server backing a custom web chat UI
app.post('/api/chat', async (req, res) => {
  const { message, sessionId } = req.body;
  
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  
  const session = await client.createSession({
    model: "claude-sonnet-4-6",
    streaming: true,
    systemMessage: { content: "You are a coding assistant for our platform..." },
    tools: [/* your custom tools */],
  });
  
  session.on("assistant.message_delta", (event) => {
    res.write(`data: ${JSON.stringify({ delta: event.data.deltaContent })}\n\n`);
  });
  
  session.on("session.idle", () => {
    res.write("data: [DONE]\n\n");
    res.end();
  });
  
  await session.send({ prompt: message });
});
```

The SDK handles auth, model communication, and token management. Your web UI just processes SSE events — identical pattern to Factory's SSE-based droid-chat tutorial.

### 13.3 GitHub.com Native Surfaces

| Surface | What it does |
|---|---|
| PR summary | Auto-generated PR description summary above the Files Changed tab |
| Issue chat | Chat with Copilot about any issue from the issue page |
| Spaces | Persistent context containers; chat with full Space context |
| Mission Control | `github.com/copilot/agents` — manage all agent tasks |
| Code view | "Add to Space" button from the code viewer |

These are managed surfaces — no programmatic API equivalent to drive them from an external adapter.

---

## 14. Known Gaps and Gotchas for Adapter Design

### 14.1 No Structured CLI Output

**Factory:** `droid exec --output-format json` returns a clean JSON result with `session_id`, `result`, `is_error`, `duration_ms`, `num_turns`.  
**Copilot:** `-p` mode writes to stdout as text. To get structured output, you must use the SDK.

**Adapter implication:** For CI steps that need parseable output, you must choose between (a) using the SDK in a TypeScript/Python wrapper script, or (b) parsing Copilot's text output heuristically. This is a real ergonomic gap.

### 14.2 No Explicit Session ID Passing

**Factory:** `--session-id <id>` allows you to resume a session from a completely independent process invocation. Natural for multi-step CI pipelines.  
**Copilot:** No equivalent. Session state lives in the running process. Multi-step CI workflows must either keep the SDK client alive (single process), or accept that each step gets a fresh session.

**Workaround:** If you need to pass context between CI steps, write an intermediate artifact (JSON file) containing the results of step 1, and pass it as context in step 2's prompt.

### 14.3 No Autonomy Tiers

**Factory:** `--auto low/medium/high` is a clearly defined permission system that gates specific operations. `--auto low` means file edits only; `--auto high` means unrestricted. This maps naturally to the risk level of a CI workflow step.  
**Copilot:** Tool permissions are per-flag (`--allow-tool`, `--deny-tool`, `--allow-all-tools`). There is no tiered system. You either allow specific tools by name (verbose) or allow all. No concept of "medium" (reversible changes automatic, risky ones need approval).

**Adapter implication:** Your adapter's `autonomy` field has a clean mapping on the Factory side. On the Copilot side, you need to maintain a mapping from autonomy levels to specific allowed/denied tool sets — and this tool list may change as new CLI versions ship.

Provisional mapping:

| Adapter `autonomy` | Factory `--auto` | Copilot CLI equivalent |
|---|---|---|
| `spec` (read-only) | Default (no flag) | No flags; agent can read but not edit |
| `low` | `--auto low` | `--allow-tool=apply_edit --deny-tool=shell` |
| `medium` | `--auto medium` | `--allow-tool=apply_edit,shell,git` (limited) |
| `high` | `--auto high` | `--allow-all-tools` or `--yolo` |

The Copilot tool names are not publicly enumerated in one place — you discover them with `copilot --help` or by watching `pre_tool_use` hook events.

### 14.4 Closed-Source Sub-Agent Prompts

**Factory:** The four built-in Droids (Code, Knowledge, Reliability, Product) have tuned system prompts that are not documented. However, all Custom Droids have fully user-visible prompts — you write them.  
**Copilot:** Neither the built-in Copilot coding agent nor the sub-agents (when they exist internally) expose their system prompts. Custom agents expose prompts you write. Partner agents from `awesome-copilot` are open source.

### 14.5 No Reasoning Effort in CLI

**Factory:** `--reasoning-effort off/low/medium/high` is a CLI-level flag.  
**Copilot:** `reasoningEffort: "low" | "medium" | "high" | "xhigh"` is only available in the SDK's `createSession()` options. Not exposed as a CLI flag. If you need reasoning effort control from CI, you must use the SDK.

### 14.6 Coding Agent Cannot Be Triggered by an API Call

**Factory:** `droid exec` is a direct CLI process invocation — CI pipeline calls it and gets a result.  
**Copilot Coding Agent:** There is no equivalent. You cannot make a REST call that says "start coding agent on issue #123 and return the result." The only trigger surfaces are user-facing (issue assignment UI, agents panel, @copilot mention, delegation from VS Code). For programmatic CI use, you use the CLI's `-p` mode or the SDK — which runs locally, not in the cloud coding agent environment.

**Practical implication:** If your CI workflow wants to use Copilot's cloud environment and tooling (rather than running the CLI locally in the runner), there is no path at this time. Factory gives you `droid exec` — direct headless cloud agent invocation from CI.

### 14.7 MCP OAuth Gap in Coding Agent

**Factory Coding Agent (web):** Supports any HTTP MCP server including those using OAuth.  
**Copilot Coding Agent:** Does not support OAuth-authenticated remote MCP servers. API key / bearer token only. This limits which managed services you can connect without building a token proxy.

### 14.8 Technical Preview Instability

The Copilot CLI and SDK are in public preview and change daily. The CLI was at version 0.0.412 as of February 19, 2026. Version numbers in the 0.0.x range and a daily release cadence signal that APIs change without notice. The SDK is also in technical preview and explicitly warns against production use.

**Adapter implication:** Pin to specific CLI and SDK versions in your adapter's `package.json`. Test against version upgrades before deploying. Factory has the same issue with its `custom:` model prefix behavior (GitHub issue #169), but Factory's CLI is more stable overall.

### 14.9 No Equivalent to Factory Skills

**Factory:** Skills are reusable capability snippets that both users and the Droid can invoke, with `disable-model-invocation: true` to prevent auto-triggering of sensitive ones.  
**Copilot:** No direct equivalent. Custom agents fill a similar role, but they are agent personas (full system prompt + tool set), not discrete capability snippets. You cannot compose Copilot capabilities the way Factory Skills chain together.

---

## 15. Practical Adapter Interface: Copilot Side

Based on everything above, here is the full `CopilotAdapterConfig` shape that mirrors your `FactoryAdapterConfig`:

```typescript
/**
 * Copilot-side adapter configuration.
 * Maps against FactoryAdapterConfig for the vendor-agnostic interface.
 */
interface CopilotAdapterConfig {
  // Auth (one of these required)
  githubToken?: string;         // PAT or App installation token
  useLoggedInUser?: boolean;    // use `gh auth` session (default: true when no token)

  // SDK client options
  useStdio?: boolean;           // stdio transport (default: true); false = TCP
  cliPath?: string;             // explicit path to copilot CLI binary
  logLevel?: 'error' | 'warn' | 'info' | 'debug';

  // Session options
  model?: string;               // "gpt-5.2" | "claude-sonnet-4-6" | "gpt-4.1" | etc.
  systemMessage?: string;       // replaces repo-level instructions for this session
  agent?: string;               // custom agent name (from .github/agents/ or ~/.copilot/agents/)
  reasoningEffort?: 'low' | 'medium' | 'high' | 'xhigh';  // SDK only; not available in CLI -p
  infiniteSessions?: {
    enabled: boolean;
    backgroundCompactionThreshold?: number;  // default 0.80
    bufferExhaustionThreshold?: number;      // default 0.95
  };

  // Tool permissions (maps to --allow-tool / --deny-tool / --allow-all-tools)
  enabledTools?: string[];      // explicit allowlist; undefined = all built-in tools enabled
  disabledTools?: string[];     // deny-list within enabled set
  allowAllTools?: boolean;      // equivalent to --allow-all-tools / --yolo

  // Autonomy mapping (no native tier support; translated to tool controls)
  // 'spec' → read-only (no edit/shell tools)
  // 'low'  → edits allowed, no shell
  // 'medium' → edits + limited shell (git, npm install)
  // 'high' → all tools (--allow-all-tools)
  autonomy?: 'spec' | 'low' | 'medium' | 'high';

  // NOTE: No equivalent to Factory's --cwd flag; must cd before invoking
  // NOTE: No equivalent to Factory's --session-id; no cross-invocation session continuity
  // NOTE: No equivalent to --output-format json; use SDK for structured output
}

/**
 * Shared transport interface — Copilot implementation.
 * Same interface as FactoryTransport.
 */
interface CopilotTransport {
  // Lifecycle
  connect(): Promise<void>;      // start() + createSession()
  disconnect(): Promise<void>;   // session.destroy() + client.stop()

  // Messaging
  send(message: AgentMessage): Promise<void>;  // session.send()
  sendAndWait(message: AgentMessage): Promise<AgentResult>;  // session.sendAndWait()

  // Events (streaming)
  onEvent(handler: (event: AgentEvent) => void): void;
  // Event types: 'message_delta', 'tool_call', 'tool_result', 'idle', 'error'

  // Tool injection (in-process, via defineTool)
  registerTool(tool: ToolDefinition): void;
  
  // Hooks
  onPreToolUse(handler: (input: ToolInput) => ToolPermission): void;
}

/**
 * Unified result shape — same for Copilot and Factory.
 */
interface AgentResult {
  success: boolean;
  result: string;            // finalText from completion / session.sendAndWait() response
  sessionId?: string;        // Copilot: session workspace path; Factory: explicit UUID
  durationMs?: number;
  numTurns?: number;
}
```

### 15.1 One-Shot CI Path (Structured Output)

```typescript
// ci-runner.ts — used in GitHub Actions steps
import { CopilotClient } from "@github/copilot-sdk";

async function runCopilotTask(prompt: string, config: CopilotAdapterConfig): Promise<AgentResult> {
  const client = new CopilotClient({
    githubToken: config.githubToken ?? process.env.COPILOT_TOKEN,
  });

  await client.start();

  const session = await client.createSession({
    model: config.model ?? "claude-sonnet-4-6",
    reasoningEffort: config.reasoningEffort,
    streaming: false,
  });

  let result = "";
  const response = await session.sendAndWait({ prompt });
  result = response.text;

  await session.destroy();
  await client.stop();

  return {
    success: true,
    result,
    sessionId: session.workspacePath,
  };
}
```

**Corresponding Factory one-shot:**
```bash
RESULT=$(droid exec --output-format json --auto low -m claude-sonnet-4-5 "prompt")
SESSION_ID=$(echo "$RESULT" | jq -r '.session_id')
RESULT_TEXT=$(echo "$RESULT" | jq -r '.result')
```

### 15.2 Multi-Turn Streaming Path (Custom Web UI)

```typescript
// stream-handler.ts — used in a web server backing a chat UI
async function streamCopilotSession(
  messages: Message[],
  config: CopilotAdapterConfig,
  onDelta: (delta: string) => void,
  onComplete: (result: AgentResult) => void
): Promise<void> {
  const session = await activeCopilotClient.createSession({
    model: config.model,
    streaming: true,
    tools: registeredTools.map(t => defineTool(t.name, t.spec)),
  });

  let fullText = "";
  const start = Date.now();

  session.on("assistant.message_delta", (e) => {
    onDelta(e.data.deltaContent);
    fullText += e.data.deltaContent;
  });

  session.on("session.idle", () => {
    onComplete({
      success: true,
      result: fullText,
      durationMs: Date.now() - start,
    });
  });

  // Replay conversation history (no native history management beyond in-session)
  for (const msg of messages.slice(0, -1)) {
    await session.send({ prompt: msg.content });
  }
  // Send the latest message
  await session.send({ prompt: messages.at(-1)!.content });
}
```

**Corresponding Factory multi-turn:**
```bash
droid exec \
  --input-format stream-jsonrpc \
  --output-format stream-jsonrpc \
  --auto low
# Then read/write JSONL on stdio
```

The adapter's multi-turn path is more symmetric than the one-shot path: both Factory and Copilot use a persistent connection model. The difference is that Factory exposes it as a raw JSONL protocol over stdio (spawnable as a child process), while Copilot wraps it in the SDK's `CopilotClient` abstraction.

### 15.3 Authentication Comparison

| Scenario | Factory | Copilot |
|---|---|---|
| CI/CD (no user session) | `FACTORY_API_KEY` env var | `COPILOT_GITHUB_TOKEN` = PAT or App installation token |
| Local developer | `droid auth` or `FACTORY_API_KEY` | `gh auth login` (logged-in user session) |
| GitHub App | App installation token in `FACTORY_API_KEY` | `GITHUB_TOKEN` works for API calls but not Copilot entitlements; use App installation token |
| BYOK (custom model provider) | `customModels` in `~/.factory/settings.json` | SDK `provider` config with API key |

---

## 16. Feature Comparison: Factory vs. Copilot

| Capability | Factory | Copilot | Notes |
|---|---|---|---|
| Headless one-shot execution | `droid exec -p "..."` → JSON | `copilot -p "..."` → text stdout (SDK for JSON) | Factory wins on structured CI output |
| Multi-turn streaming | `--input-format stream-jsonrpc` | SDK `createSession()` + events | Both work; Factory is lower-level |
| Session continuity across calls | `--session-id <explicit-id>` | In-process only (SDK keeps session alive) | Factory wins for multi-step CI pipelines |
| Autonomy tiers | `--auto low/medium/high` (tiered) | `--allow-tool` (per-tool) + `--allow-all-tools` | Factory wins on expressiveness |
| Reasoning effort control | CLI flag + SDK | SDK only (not CLI) | Neither wins outright |
| Tool injection | MCP servers (out-of-process) | `defineTool()` (in-process, SDK) + MCP | Copilot wins for in-process; Factory wins for portability |
| Custom sub-agents | Custom Droids (full control, any model) | Custom agents (good control, model choosable in VS Code) | Near parity; Factory has explicit autonomy per agent |
| Org-level MCP governance | No (per-developer Bridge config) | Registry + allowlist (Azure API Center or static) | Copilot wins on enterprise governance |
| File-based instructions | `AGENTS.md` | `.github/copilot-instructions.md` | Near parity |
| Agentic memory | Org-level + User-level (indefinite) | Repository-level (28-day expiry) | Different scoping models; neither is strictly better |
| CI/CD GitHub Actions integration | Direct `droid exec` in any step | CLI `-p` or SDK in step; coding agent not triggerable from CI | Factory wins on programmable CI integration |
| Autonomous PR creation | `droid exec --auto high` + scripted `git push` | Coding agent (cloud, issue-assignment only) | Different models; Factory = explicit, Copilot = managed |
| Slack integration | Full `@factory` interactive + streaming | Delegation surface only (no streaming back to thread) | Factory wins |
| Custom web UI support | `stream-jsonrpc` (raw protocol) | SDK streaming (abstracted protocol) | Both work; Copilot is higher-level |
| Self-hosted execution | Yes (your container) | Yes (self-hosted Actions runners for coding agent) | Both support |
| BYOK models | `customModels` config; CLI gap (#169 partially fixed) | SDK BYOK + model picker (UI + API) | Copilot wins on BYOK completeness |
| Open source | No | Copilot Chat extension open-sourced (MIT) | Copilot wins |

---

## 17. References

| Resource | URL |
|---|---|
| Copilot coding agent docs | https://docs.github.com/copilot/concepts/agents/coding-agent |
| Coding agent environment customization | https://docs.github.com/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-environment |
| Coding agent MCP docs | https://docs.github.com/copilot/how-tos/agents/copilot-coding-agent/extending-copilot-coding-agent-with-mcp |
| Coding agent custom agents | https://docs.github.com/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents |
| Custom agents configuration reference | https://docs.github.com/copilot/reference/custom-agents-configuration |
| About custom agents | https://docs.github.com/copilot/concepts/agents/coding-agent/about-custom-agents |
| About Copilot CLI | https://docs.github.com/copilot/concepts/agents/about-copilot-cli |
| Using Copilot CLI | https://docs.github.com/copilot/how-tos/use-copilot-agents/use-copilot-cli |
| Copilot CLI feature page | https://github.com/features/copilot/cli |
| Copilot CLI repo | https://github.com/github/copilot-cli (public changelog) |
| Copilot CLI DeepWiki (flag reference) | https://deepwiki.com/github/copilot-cli/5.6-command-line-flags-reference |
| @github/copilot-sdk npm package | https://www.npmjs.com/package/@github/copilot-sdk |
| Copilot SDK GitHub repo | https://github.com/github/copilot-sdk |
| Copilot SDK getting started | https://github.com/github/copilot-sdk/blob/main/docs/getting-started.md |
| Agentic memory blog post | https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/ |
| Agentic memory changelog | https://github.blog/changelog/2026-01-15-agentic-memory-for-github-copilot-is-in-public-preview/ |
| About agentic memory | https://docs.github.com/copilot/concepts/agents/copilot-memory |
| Agent HQ announcement | https://github.blog/news-insights/company-news/welcome-home-agents/ |
| Claude + Codex on Agent HQ | https://github.blog/news-insights/company-news/pick-your-agent-use-claude-and-codex-on-agent-hq/ |
| MCP registry configuration | https://docs.github.com/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-registry |
| MCP server access / allowlist | https://docs.github.com/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-server-access |
| MCP registry changelog (VS Code Stable) | https://github.blog/changelog/2025-11-18-internal-mcp-registry-and-allowlist-controls-for-vs-code-stable-in-public-preview/ |
| Copilot firewall reference | https://docs.github.com/copilot/reference/copilot-allowlist-reference |
| Copilot firewall customization | https://docs.github.com/copilot/customizing-copilot/customizing-or-disabling-the-firewall-for-copilot-coding-agent |
| GitHub Agentic Workflows changelog | https://github.blog/changelog/2026-02-13-github-agentic-workflows-are-now-in-technical-preview/ |
| GitHub Agentic Workflows blog | https://github.blog/ai-and-ml/automate-repository-tasks-with-github-agentic-workflows/ |
| About Copilot code review | https://docs.github.com/copilot/concepts/agents/code-review |
| Custom agents in VS Code | https://code.visualstudio.com/docs/copilot/customization/custom-agents |
| awesome-copilot (community instructions + agents) | https://github.com/github/awesome-copilot |
| Model picker for coding agent | https://github.blog/changelog/2026-02-19-model-picker-for-copilot-coding-agent-for-copilot-business-and-enterprise-users/ |
| Copilot SDK InfoQ coverage | https://www.infoq.com/news/2026/02/github-copilot-sdk/ |
| @github/copilot-language-server npm | https://www.npmjs.com/package/@github/copilot-language-server |
