# GitHub Copilot: Complete Practitioner Reference

> **Date:** February 24, 2026  
> **Scope:** Full GitHub Copilot surface — all execution contexts, protocols, APIs, and integration surfaces. Written for practitioners building on top of or integrating with Copilot, not for end-user orientation.  
> **Companion document:** `github-copilot-adapter-reference.md` (Factory.AI adapter-mapping focused version)

---

## 1. Architecture Overview: What Copilot Actually Is

Copilot is not a single product. It is a **platform** of products sharing a common model infrastructure, a unified authentication layer, and a growing cross-surface memory system — but with meaningfully different protocol surfaces, execution environments, and trust models per context.

```
┌─────────────────────────────────────────────────────────────┐
│                    GitHub Copilot Platform                   │
├─────────────────┬────────────────────┬──────────────────────┤
│   Cloud/Async   │   Local/Sync       │   Programmatic       │
│                 │                    │                       │
│  Coding Agent   │  Agent Mode (IDE)  │  CLI (-p / server)   │
│  (Actions VMs)  │  Chat (Ask/Edit)   │  SDK (JSON-RPC)      │
│  Agent HQ       │  Copilot CLI (TUI) │  Agentic Workflows   │
│  Code Review    │  VS Code, JetBrains│  GitHub Actions      │
│  Agentic WFs    │  Eclipse, Xcode    │                       │
├─────────────────┴────────────────────┴──────────────────────┤
│                   Shared Infrastructure                      │
│  Model API · MCP Protocol · Agentic Memory · Instructions   │
│  Agent HQ · GitHub MCP Server · Org MCP Registry            │
└─────────────────────────────────────────────────────────────┘
```

### 1.1 The Surface Map

| Surface | Async/Sync | Where Runs | Primary Protocol | Auth |
|---------|-----------|------------|-----------------|------|
| **Coding Agent** | Async | GitHub Actions VMs (cloud) | GitHub events / issues | GitHub App token |
| **Agent Mode** (IDE) | Sync, local | User's machine | VS Code extension API | `gh auth` / OAuth |
| **Copilot Chat** (IDE) | Sync, local | User's machine | VS Code extension API | `gh auth` / OAuth |
| **Copilot CLI** | Both | Terminal (user's machine or runner) | JSON-RPC over stdio | `gh auth` / `COPILOT_GITHUB_TOKEN` |
| **Copilot SDK** | Both | Your application process | JSON-RPC over stdio/TCP | `githubToken` / `gh auth` |
| **Code Review** | Async | GitHub.com | PR webhooks | GitHub App token |
| **Agent HQ** | Async | GitHub.com (dispatches to cloud agents) | Issue assignment / mentions | Per-agent |
| **Agentic Workflows** | Async | GitHub Actions | Markdown → compiled Actions YAML | `GITHUB_TOKEN` |
| **GitHub.com Chat** | Sync | Browser | HTTPS | GitHub session |
| **Slack/Teams** | Async | GitHub cloud (via integration) | Webhook | OAuth |
| **GitHub Mobile** | Async trigger | GitHub cloud (Coding Agent) | Mobile app | GitHub session |

### 1.2 Authentication Model

| Context | Token Type | How Provided |
|---------|-----------|--------------|
| Local dev (CLI, IDE) | OAuth device code | `gh auth login` → stored in keychain |
| CI/GitHub Actions | PAT or GitHub App installation token | `COPILOT_GITHUB_TOKEN` env var |
| Coding Agent | Auto-issued GitHub App token | Managed by GitHub (short-lived) |
| SDK BYOK | External provider API key | `provider.apiKey` in `CopilotClient` config |

`GITHUB_TOKEN` (the default Actions token) does **not** have Copilot entitlements. CI workflows need a PAT or App installation token scoped to Copilot.

### 1.3 Pricing: Premium Requests

As of June 4, 2025, Copilot billing is **premium request based** across all agentic surfaces:

- Each model call made by the agent = 1 premium request
- Multi-step tasks can consume 10–50+ premium requests depending on complexity
- Code completions and next-edit suggestions consume from a separate (unlimited/higher) pool
- **Plans:** Pro ($10/month, 300 premium req), Pro+ ($39/month, 1500 premium req), Business/Enterprise (pooled)
- **Overages:** Available for purchase at ~$0.04/premium request
- Agent HQ: 3rd-party agents (Claude, Codex) each consume 1 premium request per model call

---

## 2. Copilot Coding Agent (Cloud / Autonomous)

### 2.1 What It Is

The Coding Agent is GitHub's fully autonomous, asynchronous development agent. It:

1. Spins up an **ephemeral Ubuntu Linux development environment** powered by GitHub Actions
2. Clones the repository and runs any `copilot-setup-steps.yml` preinstall steps
3. Analyzes the codebase (RAG-powered code search + agentic memory)
4. Makes code changes, runs tests, iterates in a loop
5. Pushes commits to a `copilot/`-prefixed branch (cannot push to `main`/`master`)
6. Opens a **draft pull request** tagged `[WIP]`
7. Requests review from the assigning user when done
8. Responds to `@copilot` mentions in PR comments to iterate further

Session timeout: **60 minutes**. One PR per issue assignment (one-to-one, not one-to-many).

### 2.2 Trigger Mechanisms

| Trigger | Mechanism | Notes |
|---------|-----------|-------|
| Issue assignment | Set assignee to `@copilot` on github.com | Most common; fires immediately |
| GitHub Mobile | Assign issue via mobile app | Same cloud agent |
| Agents panel | `github.com/copilot/agents` — new task form | Available from any github.com page |
| VS Code delegation | `/delegate TASK` in CLI, or "Delegate to coding agent" in Chat view | Forwards chat context to cloud agent |
| PR comment | `@copilot` mention on existing coding agent PR | Causes agent to iterate |
| Agent HQ (Pro+/Enterprise) | `@claude`, `@codex` mentions or agent picker | Routes to Claude/Codex/Copilot |
| Raycast launcher | Issue assignment via Raycast app | Third-party integration |
| Linear / Azure Boards | Task assignment via integrations | Context travels with task |

**What's missing:** No documented REST or GraphQL API to programmatically assign an issue to the Coding Agent and receive a structured response. The `agent_assignment` parameter mentioned in Agent HQ documentation is not yet part of a stable public API (as of Feb 2026). Programmatic triggering requires `gh issue edit --add-assignee github-copilot[bot]` with no way to block on the result.

### 2.3 Model Selection

As of February 19, 2026, model picker is available for all paid plans:

| Model | Available To |
|-------|-------------|
| Claude Sonnet 4.6 (default) | All paid plans |
| GPT-4.1 | Business, Enterprise |
| GPT-5.1-Codex-Max | Business, Enterprise (public preview) |
| Claude Opus 4.5 | Pro+, Business, Enterprise |
| Gemini 2.0 Flash | Business, Enterprise |
| Auto (Copilot picks) | All paid plans |

Model selection exposed via: issue assignment dropdown, agents panel, GitHub Mobile, Raycast launcher. Administrators must enable specific models in org/enterprise settings before they appear in the picker.

### 2.4 Execution Environment

| Property | Detail |
|----------|--------|
| Runtime | GitHub-hosted Ubuntu x64 Actions runner (or self-hosted) |
| VM isolation | Ephemeral; discarded after session |
| Internet | Built-in firewall enabled by default; recommended allowlist + custom per-repo allowlist |
| Branch policy | Can only push to `copilot/*` branches |
| CI/CD gating | Workflows don't run until human clicks "Approve and run workflows" |
| Timeout | 60 minutes |
| Windows | Not supported (Ubuntu and Windows 64-bit only for custom runners) |
| macOS | Not supported for custom runners |

**Firewall:** Enabled by default. Recommended allowlist covers OS package repos (Debian/Ubuntu/Red Hat), container registries (Docker Hub, Azure CR, AWS ECR), language package registries (npm, PyPI, crates.io, etc.), and certificate authorities. The GitHub MCP server is always allowed.

**Firewall limitation:** Only applies to processes started via the Bash tool. MCP server connections bypass the firewall entirely.

**Custom allowlist** (Settings → Copilot → Coding agent):
```
# By domain (includes subdomains)
packages.contoso.corp

# By URL prefix (exact path + descendants)
https://artifacts.contoso.corp/internal-registry/
```

### 2.5 Environment Setup

`.github/workflows/copilot-setup-steps.yml` runs before the agent starts work:

```yaml
name: "Copilot Setup Steps"
on:
  workflow_dispatch:
  push:
    paths:
      - .github/workflows/copilot-setup-steps.yml

jobs:
  copilot-setup-steps:    # Name MUST be exactly this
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
      - run: go mod download
```

Rules:
- Job name must be exactly `copilot-setup-steps` (any other name is silently ignored)
- Setup job runs with its own permissions; Copilot gets its own separate token
- Self-hosted runners work; recommended for internal network access

### 2.6 Custom Instructions for the Coding Agent

The coding agent reads `.github/copilot-instructions.md` before starting any task:

```markdown
# Copilot Instructions

## Stack
- Python 3.11, FastAPI, PostgreSQL (SQLAlchemy 2.0)
- Tests: pytest with fixtures in tests/conftest.py
- Linting: ruff (configured in pyproject.toml)

## Coding Standards
- All public functions must have type hints and docstrings
- Use snake_case throughout; PascalCase for classes only
- Never use bare `except:` — always catch specific exception types

## Definition of Done
- Feature implemented and documented
- All existing tests pass; new tests added for new behavior
- `ruff check .` returns zero errors
- PR description includes migration notes if schema changed

## Do Not
- Modify pyproject.toml without asking
- Push database migrations; create them but leave unapplied
- Add dependencies without checking existing requirements first
```

This file is also read by agent mode in IDEs and Copilot Chat — applies across all surfaces. Maximum length is not explicitly documented but extremely long files may be truncated in context.

Additional custom instructions: Settings → Copilot → Custom instructions (text field, separate from the file).

### 2.7 Hooks

Hooks in `.github/copilot-coding-agent.json` or repository settings define shell commands that run at lifecycle events during agent execution (pre-edit, post-test, etc.). Used for validation, security scanning, custom workflow automation.

### 2.8 MCP in the Coding Agent

Configuration via repository Settings → Copilot → Coding agent → MCP configuration (JSON):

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

**Constraint:** Remote MCP servers requiring OAuth are not supported. API key / bearer token headers only. Secrets must be named `COPILOT_MCP_*` in the Copilot environment:
```
COPILOT_MCP_AZURE_TOKEN → ${COPILOT_MCP_AZURE_TOKEN} in config
```

The GitHub MCP server and Playwright MCP server are available out-of-box.

### 2.9 Security Model Summary

- Only users with write access can trigger the agent (comments from non-writers never reach the agent)
- Pushes limited to `copilot/*` branches; cannot directly run `git push`
- No direct GitHub workflow triggers until human approves
- Installation tokens auto-revoked after each session
- Copilot cannot see secrets defined in GitHub Actions (only `COPILOT_MCP_*` prefixed ones)

---

## 3. Agent Mode and Copilot Chat (IDE)

### 3.1 The Three IDE Modes

All IDEs surface the same three modes via a dropdown in the chat panel:

| Mode | Behavior | Tool Access |
|------|----------|-------------|
| **Ask** | Question/answer, explains code, no file changes | Read-only |
| **Edit** | Targeted edits to files you specify | `apply_edit` on specified files |
| **Agent** | Autonomous multi-step, iterates until done | Full tool set: read, write, terminal, install packages |

In **Agent Mode**, the model loops autonomously: reads files → runs code → checks output → fixes errors → repeats. All actions are proposed before execution by default (configurable to approve all).

### 3.2 IDE Support Matrix

| Feature | VS Code | JetBrains | Eclipse | Xcode | Visual Studio |
|---------|---------|-----------|---------|-------|---------------|
| Agent mode | ✅ GA | ✅ GA | ✅ GA | ✅ GA | ✅ GA |
| Ask/Chat | ✅ | ✅ | ✅ | ✅ | ✅ |
| Edit mode | ✅ | ✅ | ✅ | ✅ | ✅ |
| Custom agents | ✅ GA | ✅ Preview | ✅ Preview | ✅ Preview | ✅ GA |
| MCP (stdio) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Next edit suggestions | ✅ | ✅ GA | ✅ | ✅ | — |
| Delegate to coding agent | ✅ | Partial | Partial | Partial | ✅ |
| Open source extension | ✅ (MIT) | ✗ | ✗ | ✗ | ✗ |

### 3.3 Next Edit Suggestions

A distinct feature from chat — predicts your next edit location based on what you just changed:

- You make a change → press Tab → Copilot jumps to the next logically related location
- Handles: updating function signatures, fixing corresponding tests, adjusting types post-refactor
- Not chat-based; it's proactive suggestion in the editor flow
- Generally available in VS Code, Xcode, Eclipse; GA on JetBrains late 2025

### 3.4 Delegation to the Cloud Agent

From IDE or CLI, push the current task to the async cloud Coding Agent:

**CLI:**
```bash
copilot /delegate "Refactor the auth module to use JWT refresh tokens"
# Returns a PR link; coding agent takes over asynchronously
```

**VS Code:** "Delegate to coding agent" button in the Chat view. Forwards full chat context including file references.

### 3.5 MCP in Local IDE Context

Local IDE agent mode supports **stdio MCP servers** (unlike the cloud coding agent which requires HTTP):

**VS Code (`~/.vscode/settings.json` or workspace `.vscode/settings.json`):**
```json
{
  "github.copilot.chat.experimental.mcp": {
    "servers": {
      "my-server": {
        "type": "stdio",
        "command": "node",
        "args": ["./mcp-server/index.js"]
      }
    }
  }
}
```

**Or via `.vscode/mcp.json`** in the workspace (shared with team):
```json
{
  "servers": {
    "quality-gate": {
      "type": "stdio",
      "command": "node",
      "args": ["./tools/quality-gate-server.js"]
    },
    "remote-service": {
      "type": "http",
      "url": "https://mcp.your-service.com/v1"
    }
  }
}
```

Tools from MCP servers appear in the agent's available tools. The `/mcp` slash command in the CLI manages MCP servers interactively.

### 3.6 Spaces (Persistent Context — Replaced Knowledge Bases, Nov 2025)

Spaces are collaborative containers for persistent Copilot context across sessions:

- Pull in repositories, issues, documentation files, Google Docs
- Chat answers reflect full context of everything in the Space
- Shareable: public or with specific teammates
- Multiple repos per space supported
- Differs from Agentic Memory: Spaces are **manually curated**; Memory is **auto-generated** from sessions

Closest Factory equivalent: Org Memory + spec-saving to `.factory/docs/`, but manually curated rather than auto-saved.

---

## 4. Copilot CLI

### 4.1 Overview and Installation

The Copilot CLI (`@github/copilot` on npm) replaced `gh-copilot` extension in October 2025. Currently in public preview.

```bash
npm install -g @github/copilot

# Auth: one of
gh auth login                           # interactive device flow
export COPILOT_GITHUB_TOKEN=ghp_...     # env var (CI or non-interactive)
export COPILOT_MODEL=claude-sonnet-4-6  # override default model

copilot --version
```

**Config file locations:**
- Main config: `~/.copilot/config.json`
- MCP servers: `~/.copilot/mcp-config.json`
- Custom agents: `~/.copilot/agents/*.agent.md`
- User instructions: `~/.copilot/instructions/*.instructions.md` (v0.0.412+, Feb 2026)

**Default model:** Claude Sonnet 4.6 (as of late 2025). Overridable via `COPILOT_MODEL` env var or `--model` flag.

### 4.2 Interactive Mode (TUI)

```bash
copilot                          # launch TUI
```

**Inside a session — slash commands:**

| Command | Effect |
|---------|--------|
| `/agent <name>` | Switch to a custom agent |
| `/mcp list` | List available MCP servers and tools |
| `/mcp add <url>` | Add an MCP server interactively |
| `/delegate "task"` | Push current task to cloud Coding Agent |
| `/allow-all` | Approve all tool calls for this session |
| `/yolo` | Shorthand for `--allow-all-tools` |
| `/share` | Save session as Markdown or GitHub Gist |
| `/session` | View session info (ID, model, tokens) |
| `/fleet "goal"` | Multi-agent parallel orchestration (experimental) |
| Shift+Tab | Cycle between ask/plan/autopilot modes |

**Fleet mode** (`/fleet`) spawns multiple parallel agents working toward a shared goal — experimental as of Feb 2026. Not yet documented in a stable way.

### 4.3 Programmatic Mode (`-p` Flag)

One-shot, non-interactive. The primary interface for CI use without the SDK:

```bash
# Basic one-shot
copilot -p "Analyze the auth module and list security issues"

# With specific tool permissions
copilot -p "Add null checks to the validate() function" --allow-tool=apply_edit

# Full autopilot — all tools pre-approved, multiple iteration rounds
copilot -p "Fix failing tests" --allow-all-tools --autopilot --max-autopilot-continues 10

# Model override
copilot -p "task" --model "gpt-5.1-codex-max"

# Resume previous session
copilot --resume -p "continue the refactoring"

# Working directory (must cd; no --cwd flag)
cd /path/to/repo && copilot -p "analyze this codebase"
```

**Permission flags:**

| Flag | Effect |
|------|--------|
| `--allow-tool=<name>` | Allow specific tool(s) |
| `--deny-tool=<name>` | Deny specific tool(s) |
| `--allow-all-tools` | Pre-approve all tools |
| `--autopilot` | Enable autopilot mode (no mid-session approval prompts) |
| `--max-autopilot-continues <n>` | Limit iteration rounds (default: unbounded) |
| `--yolo` | Alias for `--allow-all-tools --autopilot` |

**Output:** Text to stdout. No native `--output-format json` equivalent. For structured output, use the SDK.

**Exit codes:** Non-zero on permission errors or communication errors. Not granular (doesn't distinguish between "agent couldn't complete task" and "tool was denied").

### 4.4 Plan / Autopilot Mode Toggle

Inside the TUI, `Shift+Tab` cycles between:
- **Ask** — conversational, no actions
- **Plan** — agent proposes a plan before executing (requires approval)
- **Autopilot** — executes without pausing for approval

Equivalent in `-p` mode: `--autopilot` flag skips approval prompts; without it, the CLI may pause for terminal input on tool calls.

### 4.5 MCP Configuration

```json
// ~/.copilot/mcp-config.json
{
  "mcpServers": {
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..."
      }
    },
    "quality-gate": {
      "type": "stdio",
      "command": "node",
      "args": ["./tools/quality-gate-server.js"]
    },
    "remote-service": {
      "type": "http",
      "url": "https://mcp.your-service.com/v1",
      "headers": {
        "Authorization": "Bearer ${REMOTE_MCP_TOKEN}"
      }
    }
  }
}
```

The Copilot CLI ships with the GitHub MCP server pre-configured (repos, issues, PRs, workflows, commits accessible out-of-box). You extend it, you don't replace it.

### 4.6 Cross-Session Memory (CLI, Feb 2026)

As of CLI v0.0.412 (Feb 19, 2026), the CLI has experimental cross-session memory. The CLI can answer questions about work from previous CLI sessions — files edited, PRs opened, issues triaged. Implementation details not fully documented; likely uses the same underlying memory system as agentic memory.

### 4.7 Known Gaps vs. What Practitioners Expect

- **No `--cwd` flag**: Must `cd` to the working directory before invoking
- **No `--session-id`**: Cannot explicitly resume a specific session by ID across independent invocations; only `--resume` to continue the most recent one
- **No structured JSON output**: `-p` mode writes text to stdout; parsing requires heuristics or the SDK
- **`--reasoning-effort` not exposed**: Available in SDK only
- **Version instability**: At v0.0.412 as of Feb 2026; daily releases; APIs change without notice. Pin versions.

---

## 5. Copilot SDK

### 5.1 What the SDK Is

The `@github/copilot-sdk` npm package wraps the Copilot CLI running in server mode. Communication is JSON-RPC over stdio or TCP.

```
Your Application (CopilotClient)
         ↓
    JSON-RPC (stdio or TCP)
         ↓
  Copilot CLI process (server mode, auto-managed by SDK)
         ↓
  GitHub Copilot API / BYOK Provider
```

The SDK spawns and manages the CLI process lifecycle. You can also run the CLI in server mode externally and point the SDK at it — useful for shared dev environments or debugging.

**Packages:**
```bash
npm install @github/copilot-sdk zod     # TypeScript/Node
pip install github-copilot-sdk          # Python
go get github.com/github/copilot-sdk/go # Go
dotnet add package GitHub.Copilot.Sdk   # .NET
```

Community SDKs (unofficial): Java, Rust, C++.

All in **technical preview** as of February 2026. Not recommended for production without version pinning and stability testing.

### 5.2 Core Usage Pattern

```typescript
import { CopilotClient, defineTool } from "@github/copilot-sdk";
import { z } from "zod";

const client = new CopilotClient({
  githubToken: process.env.COPILOT_TOKEN,  // PAT or App token
  useStdio: true,           // stdio transport (default); false = TCP
  logLevel: 'info',
});

await client.start();

const session = await client.createSession({
  model: "claude-sonnet-4-6",
  streaming: true,
  reasoningEffort: "medium",     // "low" | "medium" | "high" | "xhigh"
  systemMessage: {
    content: "You are a security-focused code reviewer..."
  },
  infiniteSessions: {
    enabled: true,
    backgroundCompactionThreshold: 0.80,  // start compacting at 80% ctx
    bufferExhaustionThreshold: 0.95,       // block at 95% until done
  },
  tools: [
    defineTool("lookup_jira_issue", {
      description: "Fetch JIRA issue details from our tracker",
      parameters: z.object({
        issueKey: z.string().describe("JIRA issue key, e.g. PROJ-123"),
      }),
      handler: async ({ issueKey }) => {
        const issue = await fetchJiraIssue(issueKey);
        return issue;  // any JSON-serializable value
      },
    }),
  ],
});

// Streaming events
session.on("assistant.message_delta", (event) => {
  process.stdout.write(event.data.deltaContent);
});

session.on("session.idle", () => {
  console.log("\n[session idle — agent finished]");
});

// Send prompts (multi-turn in same session)
await session.sendAndWait({ prompt: "Analyze the auth module for OWASP Top 10 issues" });
await session.sendAndWait({ prompt: "Now prioritize the findings by exploitability" });

await session.destroy();
await client.stop();
```

### 5.3 SDK Event Model

| Event | Triggered When |
|-------|---------------|
| `assistant.message_delta` | Agent is streaming a response chunk |
| `assistant.message_complete` | Agent finished a complete response |
| `tool_call` | Agent is invoking a tool |
| `tool_result` | Tool returned a result to the agent |
| `session.idle` | Agent finished and is waiting for next prompt |
| `session.error` | An error occurred |
| `session_start` | Session initialized |
| `session_end` | Session destroyed |

### 5.4 Hooks (Pre/Post Tool Interception)

```typescript
// Pre-tool hook — can block or modify tool calls
client.on('pre_tool_use', (input) => {
  // Block dangerous shell commands
  if (input.tool_name === 'shell') {
    const cmd = input.parameters.command ?? '';
    if (cmd.includes('rm -rf') || cmd.includes('DROP TABLE')) {
      return { allow: false, reason: "Destructive command blocked by adapter policy" };
    }
  }
  // Log all tool calls
  console.log(`[tool] ${input.tool_name}:`, input.parameters);
  return { allow: true };
});

// Post-tool hook
client.on('post_tool_use', (input, result) => {
  console.log(`[tool result] ${input.tool_name}:`, result.substring(0, 200));
});

// Session lifecycle
client.on('session_start', ({ sessionId, timestamp }) => {
  metrics.increment('copilot.session.start');
});

client.on('session_end', ({ sessionId, durationMs, numTurns }) => {
  metrics.histogram('copilot.session.duration', durationMs);
});
```

### 5.5 BYOK (Bring Your Own Key)

As of Feb 2026, the SDK supports BYOK — no GitHub Copilot subscription required:

```typescript
const client = new CopilotClient({
  provider: {
    type: "openai",        // "openai" | "azure" | "anthropic"
    apiKey: process.env.OPENAI_API_KEY,
    model: "gpt-4o",
    // For Azure:
    // type: "azure",
    // endpoint: "https://your-resource.openai.azure.com",
    // deploymentName: "gpt-4o",
    // apiKey: process.env.AZURE_API_KEY
  }
});
```

BYOK means you pay your model provider directly and use the Copilot CLI/SDK as the orchestration layer only.

### 5.6 Infinite Sessions (Context Management)

The SDK automatically handles context window exhaustion:

- Background compaction starts at `backgroundCompactionThreshold` (default: 80%)
- Agent blocks at `bufferExhaustionThreshold` (default: 95%) until compaction completes
- Workspace state preserved at `~/.copilot/session-state/{sessionId}/`
- Compaction is transparent — agent continues without losing meaningful context

No equivalent configuration in Copilot CLI; infinite sessions are SDK-only.

### 5.7 One-Shot CI Pattern (Structured Output)

For CI steps needing parseable output — since `-p` doesn't have `--output-format json`:

```typescript
// ci-task-runner.ts
import { CopilotClient } from "@github/copilot-sdk";

async function runTask(prompt: string): Promise<{ success: boolean; result: string }> {
  const client = new CopilotClient({
    githubToken: process.env.COPILOT_TOKEN,
  });

  await client.start();

  const session = await client.createSession({
    model: process.env.COPILOT_MODEL ?? "claude-sonnet-4-6",
    streaming: false,
    systemMessage: {
      content: "Output findings as a JSON array. No preamble or markdown."
    },
  });

  const response = await session.sendAndWait({ prompt });

  await session.destroy();
  await client.stop();

  return {
    success: true,
    result: response.text,
  };
}

const task = await runTask(`Review this PR diff for security issues: ${diff}`);
const findings = JSON.parse(task.result);
```

### 5.8 Streaming Web UI Pattern

```typescript
// server.ts — Express backend for a custom chat UI
import express from "express";
import { CopilotClient, defineTool } from "@github/copilot-sdk";

const app = express();
const client = new CopilotClient({ githubToken: process.env.COPILOT_TOKEN });
await client.start();

app.post('/api/chat', async (req, res) => {
  const { messages } = req.body;

  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.setHeader('Connection', 'keep-alive');

  const session = await client.createSession({
    model: "claude-sonnet-4-6",
    streaming: true,
    tools: [/* your custom tools */],
  });

  let fullText = "";

  session.on("assistant.message_delta", (event) => {
    const delta = event.data.deltaContent;
    fullText += delta;
    res.write(`data: ${JSON.stringify({ delta })}\n\n`);
  });

  session.on("session.idle", async () => {
    res.write("data: [DONE]\n\n");
    res.end();
    await session.destroy();
  });

  // Replay conversation history (SDK has no native history management between sessions)
  for (const msg of messages.slice(0, -1)) {
    await session.send({ prompt: msg.content });
  }

  await session.send({ prompt: messages.at(-1)!.content });
});
```

### 5.9 Multi-Language Examples

**Python:**
```python
from github_copilot_sdk import CopilotClient, DefineTool, Param
import asyncio

async def main():
    client = CopilotClient()
    await client.start()

    session = await client.create_session(
        model="gpt-4.1",
        reasoning_effort="medium"
    )

    response = await session.prompt("Analyze for vulnerabilities")
    print(response.text)

    await client.stop()

asyncio.run(main())
```

**Go:**
```go
client := copilot.NewClient(&copilot.ClientConfig{
    GithubToken: os.Getenv("COPILOT_TOKEN"),
})
client.Start(ctx)

session, _ := client.CreateSession(ctx, &copilot.SessionConfig{
    Model:           "gpt-4.1",
    ReasoningEffort: copilot.ReasoningMedium,
})

response, _ := session.Prompt(ctx, "Analyze for vulnerabilities")
fmt.Println(response.Text)
```

### 5.10 SDK vs. CLI Decision Guide

| Scenario | Use CLI (`-p`) | Use SDK |
|----------|---------------|---------|
| Simple CI one-shot, text output sufficient | ✅ | — |
| CI one-shot needing JSON/structured output | — | ✅ |
| Multi-turn CI workflow | — | ✅ (keep client alive) |
| Custom web chat UI | — | ✅ |
| Shell scripting and quick automation | ✅ | — |
| Tool injection (`defineTool`) | — | ✅ |
| Pre/post tool hooks | — | ✅ |
| `reasoningEffort` control | — | ✅ |
| Infinite sessions / context management | — | ✅ |
| BYOK with custom provider | — | ✅ |

---

## 6. Custom Agents

### 6.1 Format

Custom agents are Markdown files with YAML frontmatter using the `.agent.md` extension:

```markdown
---
name: security-auditor
description: Security-focused code reviewer for OWASP Top 10 issues
model: claude-opus-4-5
tools:
  - read
  - search
  - fetch
  - github-mcp/get_issue
  - github-mcp/create_issue_comment
mcp-servers:
  security-scanner:
    type: local
    command: node
    args: [./tools/security-mcp-server.js]
    env:
      SCANNER_API_KEY: "${SCANNER_API_KEY}"
---

# Security Auditor

You are a security-focused code reviewer with deep expertise in the OWASP Top 10.

## Instructions
- Only flag issues with a clear, exploitable security impact
- Classify each finding: Critical, High, Medium, Low
- For each finding: describe the vulnerability, show the vulnerable code, provide a concrete remediation
- Do not suggest style changes or architecture improvements unless they have direct security impact
- Do not flag theoretical vulnerabilities — focus on practical exploitability

## Scope Restrictions
- Do not review configuration files unless specifically asked
- Do not suggest dependency upgrades as findings; mention them separately
```

**Maximum prompt length:** 30,000 characters.

### 6.2 Scopes and Locations

| Scope | Location | Availability |
|-------|----------|-------------|
| Repository | `.github/agents/*.agent.md` | All contributors to that repo |
| Organization | `{org}/.github-private/.github/agents/*.agent.md` | All repos in the org |
| User (CLI) | `~/.copilot/agents/*.agent.md` | Your terminal sessions only |
| VS Code workspace | `.github/agents/` (same path) or user profile | IDE sessions |

Lowest-level configuration takes precedence when name conflicts exist across scopes.

### 6.3 CLI Invocation

```bash
# Interactive: switch to custom agent
copilot /agent security-auditor

# One-shot with custom agent
copilot --agent=security-auditor -p "Scan the payment module for injection vulnerabilities"

# Partner agent from awesome-copilot marketplace
copilot --agent=pagerduty-incident-responder \
  --prompt "Summarize active incidents and propose investigation steps"
```

### 6.4 Frontmatter Reference

```yaml
---
name: agent-name               # Required; used in /agent command and CLI --agent=
description: "..."             # Shown in agent picker; helps Copilot auto-select
model: claude-opus-4-5         # Model override (optional; inherits default otherwise)
tools:                         # List of allowed tools (optional; all available if omitted)
  - read
  - search
  - apply_edit
  - shell
  - fetch
  - github-mcp/get_pull_request
mcp-servers:                   # MCP servers specific to this agent
  server-name:
    type: local                # "local" (stdio) or "http"
    command: node
    args: [./server.js]
handoffs:                      # VS Code only — define handoff targets
  - name: code-implementer
    description: "Hands off implementation tasks"
---
```

**Missing vs. Factory Custom Droids:** No `autonomy:` property — you cannot encode a permission envelope in the agent file itself. Autonomy is controlled at the invocation level (`--allow-all-tools`, etc.).

### 6.5 Community Marketplace: awesome-copilot

`github/awesome-copilot` is the official community repository for:
- `.github/copilot-instructions.md` examples (copy-paste for your repo)
- Custom agent `.agent.md` files (security auditor, documentation writer, test generator, etc.)
- Partner agent integrations (PagerDuty, JFrog, Neon, etc.)

Partner agents are pre-built by third parties and installed via their respective GitHub Apps.

---

## 7. Built-in Sub-Agents

As of January 2026, Copilot has four documented built-in sub-agents that the primary agent can delegate to. Their system prompts are not exposed.

| Sub-agent | Role | Notes |
|-----------|------|-------|
| **Explore** | Codebase search and understanding | Read-only; good for RAG-style questions |
| **Task** | Task breakdown and planning | Creates structured implementation plans |
| **Plan** | Specification writing | Writes technical specs before implementation |
| **Code-review** | Code analysis and review | Post-implementation analysis |

Delegation happens automatically — the primary agent decides when to invoke sub-agents based on the task. No `/delegate-to-explore` style manual invocation.

**Key limitation:** These are not user-configurable. You cannot change their model, tools, autonomy, or system prompt. For customizable sub-agents, use Custom Agents (section 6).

---

## 8. Copilot Code Review

### 8.1 Zero-Code Setup via Rulesets

No workflow YAML required — configure via repository settings:

1. Settings → Rules → Rulesets
2. Create a branch ruleset targeting protected branches
3. Add rule: **"Request a review from Copilot"**
4. Save

Result: Copilot is added as a required reviewer on every matching PR. Posts inline suggestions as PR review comments.

**Limitation:** No API to re-trigger a review after new commits without clicking "Re-request review" in the GitHub UI. This breaks full CI automation of iterative AI review.

### 8.2 Manual Review Trigger

In a PR comment body:
```
@copilot please review this PR focusing on security and performance
```

Or from VS Code: right-click a PR in the GitHub Pull Requests extension → "Request Copilot Review."

### 8.3 GHAS Integration

When GitHub Advanced Security is enabled, Copilot code review automatically integrates with:
- CodeQL alerts (surfaces relevant security findings during review)
- Secret scanning (flags potential credential leaks)
- Dependabot alerts (flags dependency-related PR changes)

### 8.4 Review + Coding Agent Integration

A two-step loop (available for Pro/Pro+ plans):
1. Copilot code review finds issues
2. Copilot coding agent creates a fix PR automatically (no additional config)

This loop runs without writing any workflow YAML.

### 8.5 SDK-Powered Custom Review

For full customization — your prompt, your guidelines, your output format:

```typescript
// In a GitHub Actions step
const session = await client.createSession({
  model: "claude-sonnet-4-6",
  systemMessage: {
    content: `You are a senior code reviewer. For each finding:
    1. Describe the issue concisely
    2. Show the specific problematic code
    3. Provide a concrete fix
    Output as JSON: {findings: [{severity, file, line, description, fix}]}`
  },
});

const response = await session.sendAndWait({
  prompt: `Review this PR diff:\n\n${diff}\n\nFocus on: security, error handling, performance`
});

const findings = JSON.parse(response.text);

// Post findings as PR review comments via GitHub API
for (const finding of findings) {
  await octokit.pulls.createReviewComment({
    ...prContext,
    body: `**${finding.severity}:** ${finding.description}\n\n\`\`\`suggestion\n${finding.fix}\n\`\`\``
    path: finding.file,
    line: finding.line,
  });
}
```

---

## 9. Agent HQ and Third-Party Agents

### 9.1 What Agent HQ Is

Agent HQ (announced October 2025; Claude + Codex launched February 4, 2026) is GitHub's multi-agent orchestration layer. It provides:

- **Agents Panel** (`github.com/copilot/agents`): Unified dashboard for managing all agent tasks
- **Mission Control**: Monitor, pause, and inspect running agent sessions
- **Third-party agent routing:** `@claude`, `@codex` in issues/PRs route to those agents via Agent HQ

**Available agents as of February 2026:**
- GitHub Copilot (native)
- Claude by Anthropic (public preview for Pro+/Enterprise)
- OpenAI Codex (public preview for Pro+/Enterprise)

**Access:** Copilot Pro+ ($39/month) or Business/Enterprise. Each session = 1 premium request per model call.

### 9.2 Trigger Mechanics

| Trigger | Target |
|---------|--------|
| `@copilot` in issue/PR | GitHub Copilot Coding Agent |
| `@claude` in issue/PR | Claude (Anthropic) via Agent HQ |
| `@codex` in issue/PR | OpenAI Codex via Agent HQ |
| Agent picker dropdown (issue assignment) | Any installed agent |
| Agents panel | Any installed agent |
| From VS Code Copilot Chat (Codex) | VS Code Insiders only |

### 9.3 Discovering Available Agents (GraphQL)

To programmatically discover which agents are available for assignment:

```graphql
query GetSuggestedActors($owner: String!, $name: String!, $issueNumber: Int!) {
  repository(owner: $owner, name: $name) {
    issue(number: $issueNumber) {
      suggestedActors(capabilities: [CAN_BE_ASSIGNED]) {
        nodes {
          login
          ... on Bot { login }
        }
      }
    }
  }
}
```

This returns `github-copilot[bot]`, `claude[bot]`, `codex[bot]` if they're installed and available for the repo.

### 9.4 Multi-Agent Parallelism

Agent HQ supports assigning the same issue to multiple agents simultaneously to compare implementations. This is a UI-level feature (not programmable at this time). Useful for evaluating agent quality against each other.

### 9.5 Relationship to Your Adapter

Agent HQ operates above your adapter's abstraction layer:
- **Agent HQ:** End-user delegation surface (GitHub.com UI, VS Code, Mobile)
- **Your adapter:** Programmatic infrastructure abstraction (CI pipelines, custom web UIs)

They are complementary. A future `agent_assignment` REST/GraphQL API (not yet public as of Feb 2026) would allow programmatic triggering through Agent HQ's unified layer, which would reduce the need for provider-specific API clients. Watch for this.

---

## 10. GitHub Agentic Workflows

### 10.1 What They Are

Agentic Workflows (technical preview, February 13, 2026) let you write automation in **Markdown** instead of Actions YAML. The `gh aw` CLI compiles Markdown specs to standard Actions workflows.

```bash
gh extension install github/gh-aw

# Compile Markdown → Actions YAML
gh aw compile .github/workflows/daily-triage.md

# Run manually
gh aw run daily-triage
```

**Open source:** MIT license at `github/gh-aw`.

### 10.2 Workflow Markdown Format

```markdown
<!-- .github/workflows/daily-triage.md -->
# Daily Issue Triage

**Trigger**: Every day at 9am UTC

**Goal**: For each new issue opened in the last 24 hours:
- Analyze the issue content and any attached screenshots
- Add appropriate labels (bug, feature, documentation, question)
- Write a brief triage comment explaining your classification and priority
- Assign to the on-call team member if it's a critical bug (P0/P1)

**Constraints**:
- Read-only access to issues (do not close or delete issues)
- Only add labels that already exist in the repository
- Fetch the on-call schedule from: https://api.internal.company.com/on-call/current
- Do not assign issues unless clearly critical

**MCP Servers**:
- github-mcp (pre-configured)
- on-call-api: https://mcp.internal.company.com/on-call
```

### 10.3 Key Properties

| Property | Value |
|----------|-------|
| Default permissions | Read-only |
| Write operations | Via "safe outputs" — predefined, reviewed operations |
| Execution engine | Copilot CLI (default), Claude Code, OpenAI Codex |
| GitHub integration | Deep, via GitHub MCP Server (always available) |
| MCP | Supported in workflow spec |
| Triggers | Cron, workflow_dispatch, GitHub events |
| Output | Standard GitHub Actions YAML |

### 10.4 Supported Execution Engines

```markdown
**Execution Engine**: claude-code  # or: copilot-cli (default), codex
```

Allows choosing a different backend per workflow, with the same Markdown spec format.

---

## 11. MCP and Extensibility

### 11.1 Full MCP Support Matrix

| Surface | Transport | Config Location | Notes |
|---------|-----------|----------------|-------|
| CLI (local) | stdio + HTTP | `~/.copilot/mcp-config.json` or `/mcp add` |  Ships with GitHub MCP server pre-configured |
| SDK (local) | stdio + HTTP | `mcpServers` in `createSession()` options | Can also be defined in client config |
| IDE agent mode (VS Code) | stdio + HTTP | `.vscode/settings.json` or `.vscode/mcp.json` | Workspace `.vscode/mcp.json` is team-shared |
| IDE agent mode (JetBrains) | stdio + HTTP | IDE plugin settings | |
| Coding Agent (cloud) | HTTP only (no OAuth) | Repository Settings → Copilot → MCP | Secrets via `COPILOT_MCP_*` env vars |
| Custom agents | HTTP + local command | `mcp-servers:` YAML in `.agent.md` | |
| Agentic Workflows | HTTP | `MCP Servers:` section in workflow Markdown | |

**Local vs. Cloud constraint:** The same split as Factory — stdio MCP servers only work in local contexts (CLI, IDE, SDK running locally). Cloud agents (Coding Agent) require HTTP endpoints.

### 11.2 Org-Level MCP Registry

For enterprise governance, administrators configure an MCP registry via Settings → AI controls → MCP:

**Two policies:**
- `Allow all` (default): Registry appears as recommendations; devs can use any MCP server
- `Registry only`: Only servers in the registry are permitted; all others blocked at runtime

**Registry spec (v0.1):** Any HTTPS endpoint responding to:
```
GET /v0.1/servers                              → list all servers
GET /v0.1/servers/{name}/versions/latest       → latest version
GET /v0.1/servers/{name}/versions/{version}    → specific version
```

**Azure API Center** is the reference implementation (free tier):
```
Base URL: https://{name}.data.{location}.azure-apicenter.ms/workspaces/default
```

**Static hosting alternative:** GitHub Pages, S3, any HTTPS endpoint serving valid registry JSON.

**Known limitation (late 2025):** Local server enforcement initially only validated server IDs, not command paths or env variables. Stricter enforcement added; remote servers validated against both server name and install URL.

### 11.3 MCP Secrets

MCP secrets for the Coding Agent must be named with `COPILOT_MCP_` prefix:

```
COPILOT_MCP_AZURE_TOKEN
COPILOT_MCP_DATABASE_URL
COPILOT_MCP_INTERNAL_API_KEY
```

These are then injected into MCP config via `${COPILOT_MCP_*}` syntax. Regular repository secrets are not accessible to the coding agent.

---

## 12. Agentic Memory

### 12.1 How It Works

Agentic Memory (public preview, January 15, 2026) builds a persistent, citation-backed understanding of repositories across sessions.

Memory entries are structured facts:
```json
{
  "subject": "API version synchronization",
  "fact": "API version must match between client SDK, server routes, and documentation.",
  "citations": [
    "src/client/sdk/constants.ts:12",
    "server/routes/api.go:8",
    "docs/api-reference.md:37"
  ],
  "reason": "If not synchronized, the integration fails silently with a 412 error."
}
```

Before using a memory, the agent validates citations against the current codebase. If the code contradicts the memory, a corrected version is stored. Stale memories don't produce wrong suggestions.

### 12.2 Properties

| Property | Value |
|----------|-------|
| Scope | Strictly per-repository (no cross-repo, no cross-org) |
| Who creates | Contributors with write access (when their Memory is enabled) |
| Who reads | Any Copilot user with appropriate repository access |
| Shared across | All Copilot surfaces for the same repo (coding agent, code review, CLI) |
| Expiry | 28 days unless refreshed by re-validation |
| Management | Repository Settings → Copilot → Memory (view and delete) |

### 12.3 CLI Cross-Session Memory

Separate from agentic memory — the CLI (v0.0.412+) has experimental ability to answer questions about previous CLI sessions (files edited, PRs opened, issues triaged). Not yet fully documented; likely uses the same underlying infrastructure.

---

## 13. File-Based Instructions and the Instruction Hierarchy

### 13.1 Full Instruction Hierarchy

Copilot reads instructions from multiple locations, with this priority ordering (highest to lowest):

1. Session-level system message (SDK `createSession()` `systemMessage` field)
2. Custom agent profile (YAML frontmatter + Markdown body)
3. `.github/copilot-instructions.md` (repository-level)
4. Repository custom instructions (Settings → Copilot → Custom instructions text field)
5. `~/.copilot/instructions/*.instructions.md` (user-level, CLI only, v0.0.412+)
6. Org-level agents in `{org}/.github-private/.github/agents/` (org-wide agents only)

### 13.2 Repository-Level Instructions

`.github/copilot-instructions.md` — read by all Copilot surfaces:

```markdown
# Copilot Instructions

## Project Overview
This is a multi-tenant SaaS platform built on FastAPI + PostgreSQL. Each tenant
has an isolated schema. Never write cross-tenant queries.

## Stack
- Backend: Python 3.11, FastAPI, SQLAlchemy 2.0 (async)
- Frontend: React 18 + TypeScript + Tailwind CSS
- Tests: pytest (backend), Vitest + Testing Library (frontend)
- DB Migrations: Alembic (never run migrations automatically)

## Coding Standards
- All Python functions must have type hints
- Prefer async/await; never use synchronous SQLAlchemy in request handlers
- Follow the existing file structure: routers/ → services/ → repositories/
- Error handling: use our custom AppException class, never raise raw HTTPException

## What NOT To Do
- Never expose internal user IDs in API responses (use external_id instead)
- Never commit secrets or config values; use environment variables
- Never modify migration files after they've been merged to main
- Never install new packages without updating requirements.txt and DEPENDENCIES.md
```

### 13.3 Organization-Level Instructions

Two mechanisms:
1. **Custom agents in `.github-private`**: `{org}/.github-private/.github/agents/*.agent.md` — available to all repos in the org
2. **Settings → Copilot → Custom instructions**: Org-level text (applied as additional context to all sessions)

### 13.4 User-Level Instructions (CLI Only)

As of v0.0.412 (Feb 2026):

```bash
# Create a user-level instruction file
cat > ~/.copilot/instructions/my-prefs.instructions.md << 'EOF'
# My Development Preferences

- Always explain your reasoning before making changes
- When writing tests, prefer table-driven test patterns
- I use macOS; use `open` not `xdg-open`, `pbcopy` not `xclip`
- Default to TypeScript strict mode; never use `any` without a comment
EOF
```

These apply to your CLI sessions only; not shared with teammates.

---

## 14. GitHub Actions and CI/CD Integration

### 14.1 CLI in GitHub Actions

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

      - name: Run Review
        env:
          COPILOT_GITHUB_TOKEN: ${{ secrets.COPILOT_TOKEN }}  # NOT GITHUB_TOKEN
          COPILOT_MODEL: claude-sonnet-4-6
        run: |
          PR_DIFF=$(gh pr diff ${{ github.event.pull_request.number }})
          copilot -p "Review this PR for security issues and output findings as a numbered list:

          $PR_DIFF" \
            --allow-tool=read \
            --allow-tool=search \
            --autopilot
```

**Auth note:** `COPILOT_GITHUB_TOKEN` must be a PAT or GitHub App installation token with Copilot entitlements. `GITHUB_TOKEN` (the default Actions token) does not work.

### 14.2 SDK in GitHub Actions (Structured Output)

```typescript
// .github/scripts/ci-review.ts
import { CopilotClient } from "@github/copilot-sdk";
import * as fs from "fs";
import * as core from "@actions/core";

const diff = process.env.PR_DIFF!;

const client = new CopilotClient({
  githubToken: process.env.COPILOT_TOKEN,
});

await client.start();

const session = await client.createSession({
  model: "claude-sonnet-4-6",
  systemMessage: {
    content: `You are a senior code reviewer. Output ONLY valid JSON in this shape:
    {"findings": [{"severity": "critical|high|medium|low", "file": "...", "line": N, "description": "...", "suggestion": "..."}]}`
  },
  streaming: false,
});

const response = await session.sendAndWait({
  prompt: `Review the following PR diff:\n\n${diff}`,
});

let findings: any[];
try {
  findings = JSON.parse(response.text).findings;
} catch {
  core.warning("Could not parse findings as JSON");
  findings = [];
}

// Write to GitHub Step Summary
const summaryLines = findings.map(f =>
  `| ${f.severity.toUpperCase()} | \`${f.file}:${f.line}\` | ${f.description} |`
);

fs.appendFileSync(process.env.GITHUB_STEP_SUMMARY!, [
  "## Code Review Findings",
  "",
  "| Severity | Location | Description |",
  "|----------|----------|-------------|",
  ...summaryLines,
].join("\n"));

core.setOutput("findings_count", String(findings.length));
core.setOutput("critical_count", String(findings.filter(f => f.severity === "critical").length));

await session.destroy();
await client.stop();
```

### 14.3 The GITHUB_TOKEN Anti-Recursion Problem

GitHub Actions bot comments using `GITHUB_TOKEN` do not trigger other workflows (prevents infinite loops). The same applies to Copilot:

- Copilot posts PR comments and creates PRs using its own installation token
- If you want Copilot's output to trigger downstream workflows, use `workflow_dispatch` or `repository_dispatch` with a PAT/App token

```yaml
- name: Trigger downstream on Copilot review completion
  run: |
    gh api repos/${{ github.repository }}/dispatches \
      --field event_type=copilot-review-complete \
      --field client_payload='{"pr": "${{ github.event.number }}", "findings": ${{ steps.review.outputs.findings_count }}}'
  env:
    GH_TOKEN: ${{ secrets.APP_INSTALLATION_TOKEN }}  # NOT GITHUB_TOKEN
```

### 14.4 Triggering the Cloud Coding Agent from CI

The cloud Coding Agent cannot be directly invoked from a GitHub Actions step. The closest approach:

```bash
# In a workflow step: create an issue and assign it to Copilot
gh issue create \
  --title "Auto: Fix linting errors in PR #${{ github.event.number }}" \
  --body "Fix all linting errors introduced in PR #${{ github.event.number }}" \
  --label "copilot-task" \
  --assignee github-copilot[bot]
```

This triggers the Coding Agent asynchronously. You cannot block on the result or get structured output back into the same workflow run. For synchronous CI use, use the CLI or SDK instead (runs locally on the runner).

---

## 15. GitHub.com Native Surfaces

### 15.1 Copilot Chat on GitHub.com

Available directly on github.com for:
- **PR summaries**: Auto-generated PR description summaries above the Files Changed tab
- **Issue chat**: Chat with Copilot about any issue from the issue page
- **Code view**: Copilot explains code, suggests improvements inline
- **Repository chat**: Ask questions about any repository

No API surface to programmatically invoke these; managed surfaces only.

### 15.2 GitHub Models

`models.github.com` — a free playground for testing foundation models (Claude, GPT, Gemini, etc.) directly on GitHub. Not part of Copilot proper but shares the GitHub auth layer. Relevant if you're evaluating models before committing to a Copilot plan tier.

### 15.3 Spaces (see also Section 3.6)

`github.com/copilot/spaces` — persistent context containers:
- "Add to Space" button available from code view, issues, PRs
- Spaces shareable publicly or with specific teammates
- Teams can maintain Spaces as shared knowledge bases for a codebase or domain

### 15.4 Mission Control / Agents Panel

`github.com/copilot/agents`:
- View all active and recent agent sessions
- Pause or cancel a running session
- Compare results from multiple agents assigned to the same issue
- The entry point for Agent HQ orchestration

---

## 16. Messaging and External Surfaces

### 16.1 Copilot in Slack

Via the GitHub for Slack app:
- Assign an issue to Copilot from Slack → triggers the same cloud Coding Agent
- Receive a link to the draft PR in the Slack thread (no streaming response)
- `@github` mentions in Slack (not `@copilot` directly — goes through the GitHub Slack app)

**Limitation vs. Factory:** Factory's `@factory` Slack integration streams agent responses directly into the thread and can trigger full code-level work. Copilot's Slack integration is primarily a delegation surface — you get a PR link, not an interactive session.

### 16.2 Copilot in Teams

Via the GitHub for Microsoft Teams app:
- Similar to Slack: delegation surface, not interactive streaming
- Issue/task assignment triggers Coding Agent
- Result delivered as a link to the draft PR

### 16.3 GitHub Mobile

- Assign issues to Copilot (and other Agent HQ agents) from iOS/Android
- View and comment on Coding Agent draft PRs
- Receive notifications when the agent completes work or needs review

### 16.4 Raycast Integration

Third-party Raycast app supports:
- Assigning issues to Copilot directly from Raycast launcher
- Model selection in the Raycast UI
- Works via the same GitHub API as issue assignment

---

## 17. Governance and Admin Controls

### 17.1 Enabling Copilot Features

For Business and Enterprise plans, administrators must enable features at org/enterprise level:

| Feature | Where to Enable |
|---------|----------------|
| Coding Agent | Settings → Copilot → Policies → Coding agent |
| Code Review | Settings → Copilot → Policies → Code review |
| Agent HQ (Claude, Codex) | Settings → Copilot → Policies → Third-party agents |
| Specific models | Settings → Copilot → Policies → Models |
| Agentic Memory | Settings → Copilot → Memory (per-user opt-in) |
| MCP registry | Settings → AI controls → MCP |

### 17.2 Copilot Trust Levels

Copilot respects repository visibility and branch protection rules. Additional constraints:
- Coding Agent cannot push to `main`/`master` or any protected branch
- Coding Agent cannot trigger CI workflows without human approval
- Only users with write access can trigger the Coding Agent on a repo

### 17.3 Data Retention and Privacy

- Copilot does not train models on private code by default (Enterprise plan controls)
- Data residency options: US and EU (Enterprise)
- Audit log events for all agent assignments and completions (Enterprise)
- The Coding Agent's ephemeral environment is discarded after each session

---

## 18. Known Gaps and Practitioner Pitfalls

### 18.1 No Structured CLI Output

`copilot -p "prompt"` writes text to stdout. There is no `--output-format json` flag. For structured output, use the SDK in a wrapper script.

### 18.2 No Explicit Session ID Passing

The CLI's `--resume` flag resumes the most recent session. There is no `--session-id <uuid>` to resume a specific session by ID from a separate process invocation. Multi-step CI workflows cannot pass session context between independent shell commands the way Factory's `droid exec --session-id` enables.

**Workaround:** Keep the SDK client alive across workflow steps (single Node/Python process), or write intermediate JSON artifacts containing step-1 results and inject them as context in step-2's prompt.

### 18.3 No Autonomy Tiers

Copilot has per-tool flags (`--allow-tool`, `--deny-tool`, `--allow-all-tools`) rather than named tiers. There is no concept of "allow file edits but not shell commands" as a first-class named level. You must maintain a mapping from logical levels to specific tool lists, and those tool lists may change as new CLI versions add tools.

**Provisional tool-to-autonomy mapping:**

| Logical Level | Copilot CLI Flags |
|---------------|------------------|
| Read-only | No flags |
| Edits only | `--allow-tool=apply_edit --deny-tool=shell` |
| Edits + safe shell | `--allow-tool=apply_edit,shell --deny-tool=git-push` |
| Unrestricted | `--allow-all-tools` or `--yolo` |

Tool names are not enumerated in one canonical location — discovered via `--help` or by watching `pre_tool_use` SDK hook events.

### 18.4 Coding Agent Cannot Be Invoked from CI Programmatically

No REST/GraphQL API to trigger the cloud Coding Agent from a GitHub Actions step and receive a structured result. You can create an issue and assign it to `github-copilot[bot]`, but you cannot block on the result within the same workflow run.

For synchronous CI agent use: use the CLI (`-p`) or SDK, which run locally on the runner (not in the cloud coding agent environment).

### 18.5 MCP OAuth Gap in Coding Agent

Remote HTTP MCP servers used with the Coding Agent cannot use OAuth for authentication. API key or bearer token headers only. This limits which managed SaaS integrations you can wire up without building a token proxy layer.

### 18.6 No Reasoning Effort in CLI

`reasoningEffort` ("low" | "medium" | "high" | "xhigh") is SDK-only. Not exposed as a CLI flag. If you need reasoning effort control in CI, you must use the SDK in a wrapper script.

### 18.7 No Equivalent to Skills

Custom agents fill a similar role to Factory Skills, but they're full agent personas (system prompt + tool set + model), not composable discrete capability snippets. You cannot invoke "just the summarize-diff logic" the way Factory Skills can be triggered in isolation. Multi-step skill chaining has no direct equivalent.

### 18.8 Technical Preview Instability

The Copilot CLI was at v0.0.412 as of February 19, 2026 — daily releases, 0.0.x versioning signals API instability. The SDK is also technical preview and explicitly warns against production use without stability testing.

**Mitigation:** Pin CLI and SDK versions in `package.json`. Build integration tests against pinned versions. Test upgrades before deploying.

### 18.9 Closed Sub-Agent System Prompts

The four built-in sub-agents (Explore, Task, Plan, Code-review) have undisclosed system prompts. You cannot customize their behavior. For fully user-defined sub-agents with visible, customizable prompts, use Custom Agents (section 6).

---

## 19. Practical Adapter Interface

### 19.1 CopilotAdapterConfig

```typescript
/**
 * Copilot-side adapter configuration.
 * Covers both CI/headless and interactive/streaming UI contexts.
 */
interface CopilotAdapterConfig {
  // ── Auth ───────────────────────────────────────────────────────────────
  githubToken?: string;          // PAT or GitHub App installation token
  useLoggedInUser?: boolean;     // use `gh auth` session (default: true when no token)

  // ── SDK client options ─────────────────────────────────────────────────
  useStdio?: boolean;            // stdio transport (default: true); false = TCP
  cliPath?: string;              // explicit path to copilot CLI binary (for version pinning)
  logLevel?: 'error' | 'warn' | 'info' | 'debug';

  // ── Session options ────────────────────────────────────────────────────
  model?: string;                // "claude-sonnet-4-6" | "gpt-5.1-codex-max" | "gpt-4.1" etc.
  systemMessage?: string;        // replaces or supplements repo-level instructions
  agent?: string;                // custom agent name (from .github/agents/ or ~/.copilot/agents/)
  reasoningEffort?: 'low' | 'medium' | 'high' | 'xhigh';  // SDK only, not CLI

  infiniteSessions?: {
    enabled: boolean;
    backgroundCompactionThreshold?: number;  // default: 0.80
    bufferExhaustionThreshold?: number;      // default: 0.95
  };

  // ── Tool permissions ───────────────────────────────────────────────────
  enabledTools?: string[];        // allowlist of tool names (undefined = all)
  disabledTools?: string[];       // denylist within enabled set
  allowAllTools?: boolean;        // --allow-all-tools / --yolo

  // ── Autonomy abstraction ───────────────────────────────────────────────
  // Translated to tool controls (no native tier system in Copilot)
  // 'spec'   → read-only: no edit/shell tools
  // 'low'    → edits allowed, no shell
  // 'medium' → edits + limited shell (git add, commit; no push)
  // 'high'   → all tools (--allow-all-tools)
  autonomy?: 'spec' | 'low' | 'medium' | 'high';

  // ── BYOK ──────────────────────────────────────────────────────────────
  byok?: {
    type: 'openai' | 'azure' | 'anthropic';
    apiKey: string;
    model: string;
    endpoint?: string;     // Azure: resource endpoint
    deployment?: string;   // Azure: deployment name
  };

  // ── Notes on gaps ─────────────────────────────────────────────────────
  // No equivalent to Factory's --cwd flag; adapter must cd before invoking
  // No equivalent to Factory's --session-id; no cross-invocation session ID
  // No equivalent to --output-format json from CLI; use SDK for structured output
  // No equivalent to --reasoning-effort from CLI; use SDK for reasoning control
}
```

### 19.2 CopilotTransport Interface

```typescript
interface CopilotTransport {
  // Lifecycle
  connect(): Promise<void>;      // client.start() + createSession()
  disconnect(): Promise<void>;   // session.destroy() + client.stop()

  // Messaging
  send(message: AgentMessage): Promise<void>;              // session.send()
  sendAndWait(message: AgentMessage): Promise<AgentResult>; // session.sendAndWait()

  // Streaming events
  onEvent(handler: (event: AgentEvent) => void): void;

  // Tool injection (in-process via defineTool)
  registerTool(tool: ToolDefinition): void;

  // Hooks
  onPreToolUse(handler: (input: ToolInput) => ToolPermission): void;
  onPostToolUse(handler: (input: ToolInput, result: string) => void): void;
}

// Normalized event types (same interface as Factory transport)
type AgentEvent =
  | { type: 'message_delta'; text: string }
  | { type: 'tool_call'; toolName: string; parameters: Record<string, unknown> }
  | { type: 'tool_result'; toolName: string; value: string; isError: boolean }
  | { type: 'idle' }
  | { type: 'error'; error: Error };

interface AgentResult {
  success: boolean;
  result: string;
  sessionId?: string;   // Copilot: session workspace path; not portable across calls
  durationMs?: number;
  numTurns?: number;
}
```

### 19.3 One-Shot CI Path

```typescript
// copilot-transport.ts — one-shot headless
export async function runOneShot(
  prompt: string,
  config: CopilotAdapterConfig
): Promise<AgentResult> {
  const client = new CopilotClient({
    githubToken: config.githubToken ?? process.env.COPILOT_GITHUB_TOKEN,
    ...(config.byok ? { provider: config.byok } : {}),
  });

  await client.start();

  const session = await client.createSession({
    model: config.model,
    streaming: false,
    reasoningEffort: config.reasoningEffort,
    systemMessage: config.systemMessage ? { content: config.systemMessage } : undefined,
    tools: registeredTools.map(t => defineTool(t.name, t.spec)),
  });

  const start = Date.now();
  const response = await session.sendAndWait({ prompt });

  await session.destroy();
  await client.stop();

  return {
    success: true,
    result: response.text,
    sessionId: session.workspacePath,
    durationMs: Date.now() - start,
  };
}
```

### 19.4 Streaming UI Path

```typescript
// copilot-transport.ts — persistent streaming for web UI
export async function streamSession(
  messages: { role: string; content: string }[],
  config: CopilotAdapterConfig,
  onDelta: (delta: string) => void,
  onIdle: (result: AgentResult) => void
): Promise<void> {
  const session = await activeCopilotClient.createSession({
    model: config.model,
    streaming: true,
    reasoningEffort: config.reasoningEffort,
    infiniteSessions: config.infiniteSessions,
    tools: registeredTools.map(t => defineTool(t.name, t.spec)),
  });

  let fullText = "";
  const start = Date.now();
  let turnCount = 0;

  session.on("assistant.message_delta", (event) => {
    onDelta(event.data.deltaContent);
    fullText += event.data.deltaContent;
  });

  session.on("session.idle", () => {
    onIdle({
      success: true,
      result: fullText,
      durationMs: Date.now() - start,
      numTurns: turnCount,
    });
  });

  // Replay history (no native history management between sessions)
  for (const msg of messages.slice(0, -1)) {
    await session.send({ prompt: msg.content });
    turnCount++;
  }
  await session.send({ prompt: messages.at(-1)!.content });
  turnCount++;
}
```

---

## 20. Feature Reference: Full Copilot Surface

| Capability | Detail | Notes |
|------------|--------|-------|
| Code completions | Inline ghost text as you type | Unlimited; separate from premium request pool |
| Next edit suggestions | Proactive cursor-jump to next edit location | VS Code, Xcode, Eclipse, JetBrains |
| Ask mode | Conversational Q&A, no file changes | All IDEs |
| Edit mode | Targeted file edits | All IDEs |
| Agent mode | Autonomous multi-step, local machine | All IDEs, GA |
| Copilot CLI (TUI) | Interactive terminal agent | npm `@github/copilot`, public preview |
| Copilot CLI (`-p`) | One-shot headless | Same package; text output only |
| Copilot SDK | Programmatic JSON-RPC, tool injection | All languages; technical preview |
| Coding Agent | Async cloud agent, issue→PR | GA for all paid plans |
| Code Review | PR review via rulesets or mention | GA |
| Custom Agents | `.agent.md` files, user-defined | GA in VS Code; preview others |
| Built-in Sub-Agents | Explore, Task, Plan, Code-review | Closed-source prompts; not configurable |
| Agent HQ | Multi-agent orchestration (Claude, Codex) | Pro+/Enterprise; public preview |
| Agentic Workflows | Markdown→Actions CI automation | Technical preview, Feb 2026 |
| Agentic Memory | Cross-session repo knowledge | Public preview, Jan 2026 |
| Spaces | Manually curated persistent context | GA (replaced Knowledge Bases, Nov 2025) |
| GitHub.com Chat | In-browser chat on issues, PRs, code | GA |
| Slack integration | Issue delegation, PR link back | Via GitHub for Slack app |
| Teams integration | Issue delegation, PR link back | Via GitHub for Teams app |
| GitHub Mobile | Issue assignment, PR review | GA |
| Raycast | Issue assignment | Third-party integration |
| BYOK | Anthropic, OpenAI, Azure (SDK) | Technical preview |
| MCP (local) | stdio MCP servers | CLI, IDE, SDK |
| MCP (cloud) | HTTP MCP servers (no OAuth) | Coding Agent |
| Org MCP Registry | Allowlist governance | Azure API Center or static hosting |
| Next edit suggestions | Tab-to-jump proactive edits | VS Code, Xcode, Eclipse, JetBrains |
| Fleet mode | Multi-agent parallel from CLI | Experimental |
| Delegation | IDE → cloud Coding Agent handoff | VS Code GA; partial others |

---

## 21. References

| Resource | URL |
|----------|-----|
| Copilot Coding Agent docs | https://docs.github.com/copilot/concepts/agents/coding-agent |
| About Coding Agent | https://docs.github.com/copilot/concepts/agents/coding-agent/about-coding-agent |
| Coding Agent environment customization | https://docs.github.com/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-environment |
| Coding Agent MCP docs | https://docs.github.com/copilot/how-tos/agents/copilot-coding-agent/extending-copilot-coding-agent-with-mcp |
| Coding Agent custom agents | https://docs.github.com/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents |
| Custom agents configuration reference | https://docs.github.com/copilot/reference/custom-agents-configuration |
| About custom agents | https://docs.github.com/copilot/concepts/agents/coding-agent/about-custom-agents |
| Firewall reference | https://docs.github.com/copilot/reference/copilot-allowlist-reference |
| Firewall customization | https://docs.github.com/copilot/customizing-copilot/customizing-or-disabling-the-firewall-for-copilot-coding-agent |
| Model picker for coding agent (Feb 2026) | https://github.blog/changelog/2026-02-19-model-picker-for-copilot-coding-agent-for-copilot-business-and-enterprise-users/ |
| About Copilot CLI | https://docs.github.com/copilot/concepts/agents/about-copilot-cli |
| Using Copilot CLI | https://docs.github.com/copilot/how-tos/use-copilot-agents/use-copilot-cli |
| Copilot CLI feature page | https://github.com/features/copilot/cli |
| Copilot CLI changelog (public) | https://github.com/github/copilot-cli |
| CLI flag reference (DeepWiki) | https://deepwiki.com/github/copilot-cli/5.6-command-line-flags-reference |
| @github/copilot-sdk (npm) | https://www.npmjs.com/package/@github/copilot-sdk |
| Copilot SDK GitHub repo | https://github.com/github/copilot-sdk |
| Copilot SDK getting started | https://github.com/github/copilot-sdk/blob/main/docs/getting-started.md |
| Copilot SDK (InfoQ coverage) | https://www.infoq.com/news/2026/02/github-copilot-sdk/ |
| Agent HQ announcement | https://github.blog/news-insights/company-news/welcome-home-agents/ |
| Claude + Codex on Agent HQ | https://github.blog/news-insights/company-news/pick-your-agent-use-claude-and-codex-on-agent-hq/ |
| Agentic Memory blog | https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/ |
| Agentic Memory changelog | https://github.blog/changelog/2026-01-15-agentic-memory-for-github-copilot-is-in-public-preview/ |
| About Agentic Memory | https://docs.github.com/copilot/concepts/agents/copilot-memory |
| Agentic Workflows blog | https://github.blog/ai-and-ml/automate-repository-tasks-with-github-agentic-workflows/ |
| Agentic Workflows changelog | https://github.blog/changelog/2026-02-13-github-agentic-workflows-are-now-in-technical-preview/ |
| About Copilot code review | https://docs.github.com/copilot/concepts/agents/code-review |
| Custom agents in VS Code | https://code.visualstudio.com/docs/copilot/customization/custom-agents |
| MCP registry configuration | https://docs.github.com/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-registry |
| MCP server access/allowlist | https://docs.github.com/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-server-access |
| MCP registry changelog | https://github.blog/changelog/2025-11-18-internal-mcp-registry-and-allowlist-controls-for-vs-code-stable-in-public-preview/ |
| awesome-copilot (community) | https://github.com/github/awesome-copilot |
| Copilot Chat open sourced | https://github.blog/news-insights/product-news/github-copilot-meet-the-new-coding-agent/ |
| Coding Agent GA announcement | https://github.com/orgs/community/discussions/159068 |
| Copilot Workspace sunset + Coding Agent | https://www.javacodegeeks.com/2026/02/github-copilot-workspace-the-agentic-era.html |
| GitHub Models | https://models.github.com |
