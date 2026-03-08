# Factory.AI for Agent Adapter Integration

> **Date:** February 24, 2026
> **Purpose:** Factory.AI reference for building a vendor-agnostic agent framework — mapping Factory's architecture against GitHub Copilot SDK patterns, with focus on CI/CD headless execution, protocol mechanics, tool injection, file-based instructions, and GitHub integration surfaces.

---

## 1. Why This Document Exists

This is not a general overview of Factory.AI. It's a practitioner reference shaped around a specific problem: designing an **adapter layer** that lets the same reusable GitHub Actions workflow and enterprise tooling target both GitHub Copilot coding agent and Factory Droids (and potentially other agents later) without code changes.

The key architectural questions this document addresses:

- How does Factory's programmatic interface (`droid exec` + `stream-jsonrpc`) map to the Copilot SDK's JSON-RPC over stdio?
- Where does Factory's MCP-based tool injection align with Copilot SDK's `defineTool()`?
- What are the concrete differences between Factory's GitHub App and direct `droid exec` CLI usage in Actions?
- How do file-based instruction systems (AGENTS.md) relate to SPARK-style propagating instructions?
- What does session continuity look like for multi-step CI workflows?
- What are the real gotchas and gaps when trying to abstract over Factory?

---

## 2. Protocol Architecture: Factory vs. Copilot SDK

Both Factory and the Copilot SDK use **JSON-RPC over stdio** as their programmatic communication layer. This is the most important structural similarity for adapter design.

### 2.1 Copilot SDK Pattern

The Copilot SDK wraps the Copilot CLI running in **server mode**. Communication flows:

```
Your code (SDK) → JSON-RPC over stdin/stdout → copilot CLI process
```

Key characteristics:
- SDK provides `defineTool()` for injecting custom functions into the agent's tool loop
- Hooks intercept and modify tool calls in-flight
- Session management is handled by the SDK
- Authentication inherits from the CLI (`gh` auth or `GH_TOKEN`)

### 2.2 Factory Pattern

Factory's `droid exec` provides a similar programmatic interface via `stream-jsonrpc`:

```bash
droid exec --input-format stream-jsonrpc --output-format stream-jsonrpc --auto low
```

Communication flows:

```
Your code → JSONL over stdin/stdout → droid exec process
```

Key characteristics:
- Reads JSONL messages from stdin, emits JSON-RPC responses on stdout
- Supports **multi-turn conversations** within a single exec invocation
- Dynamic mode switching during execution
- Full tool access equivalent to the interactive TUI
- Session continuation via `--session-id`

### 2.3 Event Stream Comparison

| Concept | Copilot SDK | Factory stream-jsonrpc |
|---|---|---|
| Session init | Connection handshake | `system` event (tools, model, cwd) |
| User message | SDK method call | `message` event (`role: "user"`) |
| Agent response | SDK callback | `message` event (`role: "assistant"`) |
| Tool invocation | `defineTool()` callback | `tool_call` event (toolName, parameters) |
| Tool result | Return value from callback | `tool_result` event |
| Completion | Promise resolution | `completion` event (`finalText`, `numTurns`, `durationMs`) |
| Session ID | SDK-managed | `session_id` field on events |

### 2.4 Adapter Implications

The structural similarity means a transport abstraction (`AgentTransport`) can wrap both:

- **Copilot**: SDK manages the JSON-RPC connection to the CLI process natively.
- **Factory**: Your adapter spawns `droid exec --input-format stream-jsonrpc --output-format stream-jsonrpc`, then reads/writes JSONL on its stdio pipes.

The `completion` event in Factory's stream is the equivalent of the Copilot SDK's resolved promise — it's always the last event and contains `finalText` with the agent's complete response.

For **one-shot CI usage** (no multi-turn), the simpler `--output-format json` gives you a single result object:

```json
{
  "type": "result",
  "subtype": "success",
  "is_error": false,
  "duration_ms": 5657,
  "num_turns": 1,
  "result": "...",
  "session_id": "8af22e0a-d222-42c6-8c7e-7a059e391b0b"
}
```

This is the format you'd parse in a GitHub Actions step that just needs pass/fail and a summary.

---

## 3. Tool Injection: MCP vs. defineTool()

This is where the adapter gets interesting. Both platforms let you extend the agent's capabilities with custom tools, but through different mechanisms.

### 3.1 Copilot SDK: defineTool()

In-process, programmatic. You define tools in your application code:

```typescript
agent.defineTool("check_quality", {
  description: "Run quality gate checks",
  parameters: { /* schema */ },
  handler: async (params) => { /* your logic */ }
});
```

The tool appears in the agent's available tools immediately. The SDK handles serialization/deserialization and injects the tool call into the agent's reasoning loop.

### 3.2 Factory: MCP Servers

Factory uses **Model Context Protocol** for tool extensibility. Tools are exposed as MCP servers — separate processes that communicate via stdio or HTTP:

**CLI-level config** (`~/.factory/mcp.json`):
```json
{
  "mcpServers": {
    "quality-gate": {
      "type": "stdio",
      "command": "node",
      "args": ["./tools/quality-gate-mcp-server.js"],
      "env": { "GITHUB_TOKEN": "..." }
    }
  }
}
```

**Factory Bridge config** (for web/cloud execution):
```json
{
  "mcpServers": {
    "quality-gate": {
      "type": "http",
      "url": "https://your-mcp-server.example.com/mcp"
    }
  }
}
```

Factory supports both **stdio** (local process, spawned alongside the agent) and **Streamable HTTP** (remote endpoint). Config hot-reloads without restarting Factory Bridge.

### 3.3 Mapping for the Adapter

The conceptual mapping:

| Copilot SDK | Factory |
|---|---|
| `defineTool()` | MCP server (stdio or HTTP) |
| In-process callback | Separate process or remote endpoint |
| SDK manages lifecycle | Factory Bridge or CLI manages lifecycle |
| Tool appears in agent's context | Tool appears via MCP discovery |

For the adapter, the practical implication is:

- **Copilot side**: Your tool injection is code-level (`defineTool()` in your Node/Python process).
- **Factory side**: Your tool injection is config-level (an MCP server declared in `mcp.json`).

If you want **the same tool logic** available to both agents, you'd implement it as an MCP server (since that's the more portable standard) and then either:
1. Have Copilot consume it via MCP too (Copilot supports MCP for remote HTTP servers), or
2. Write a thin `defineTool()` wrapper that calls into the same logic.

Factory also supports **hooks** (`.factory/hooks/`) — shell commands triggered by lifecycle events like pre-commit and post-edit. These are simpler than MCP but cover some of the same ground as Copilot SDK's event interception hooks. For the adapter, hooks bridge shell-based operations to the in-process callback model via IPC.

### 3.4 Tool Controls in Headless Mode

In `droid exec`, you can explicitly enable or disable tools:

```bash
# List available tools for current model
droid exec --list-tools
droid exec --model gpt-5-codex --list-tools --output-format json

# Enable specific tools
droid exec --enabled-tools ApplyPatch "refactor files"

# Disable specific tools
droid exec --auto medium --disabled-tools execute-cli "run edits only"
```

This is relevant for the adapter — you might want to constrain which tools are available depending on the workflow step.

---

## 4. File-Based Instructions: AGENTS.md and SPARK

### 4.1 Factory's AGENTS.md

Factory reads an `AGENTS.md` file at the repo root (analogous to `CLAUDE.md` or `.cursorrules`). It defines:

- Project overview and architecture
- Build/test/deploy commands
- Code style and conventions
- Security requirements
- PR guidelines

Multiple `AGENTS.md` files can exist in subdirectories for granular context. The Droid reads this file **first** when entering a project and uses it to navigate the codebase.

### 4.2 Custom Droids as Instruction Files

Custom sub-agents are defined as **markdown files with YAML frontmatter** in `.factory/droids/`:

```markdown
---
name: security-auditor
model: claude-sonnet-4-5-20250929
tools: [Read, Search]
autonomy: low
---

# Security Auditor

You are a security-focused code reviewer. Only flag issues that are...
```

The primary Droid can delegate to these sub-droids by name during execution.

### 4.3 Skills as Instruction Files

Skills (`.factory/skills/`) are reusable capabilities with YAML frontmatter:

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

Key properties:
- Both user-invocable (`/skill-name`) and auto-triggered by the Droid
- `disable-model-invocation: true` prevents the Droid from auto-triggering sensitive operations
- Project skills (`.factory/skills/`) are org-shared; personal skills (`~/.factory/skills/`) are individual

### 4.4 Relevance to SPARK

The SPARK framework uses file-based, self-propagating instruction patterns that agents read from standardized locations. Factory's architecture aligns well with this:

| SPARK Concept | Factory Equivalent |
|---|---|
| Propagating instruction files | `AGENTS.md` (project conventions) |
| Agent-specific instructions | Custom Droids (`.factory/droids/*.md`) |
| Reusable capability definitions | Skills (`.factory/skills/*.md`) |
| Non-blocking feedback (embers) | Hooks (`.factory/hooks/`) — lifecycle triggers |
| Quality gates at PR level | GitHub Actions + `droid exec` workflows |

The key insight: Factory's entire configuration surface is **file-based markdown with YAML frontmatter**. This is structurally identical to the SPARK approach. A SPARK distribution system could write Factory configuration files just as easily as it writes `CLAUDE.md` or `.github/copilot-instructions.md`.

### 4.5 Copilot Comparison

| Mechanism | Copilot | Factory |
|---|---|---|
| Repo-level instructions | `.github/copilot-instructions.md` | `AGENTS.md` |
| Org-level instructions | Org settings / GitHub MCP Registry | Org Memory + org-level skills |
| Sub-agent definitions | Built-in only (Explore, Task, Plan, Code-review) | Custom Droids (user-defined markdown files) |
| Reusable capabilities | Extensions / Agent Skills (limited) | Skills system (full markdown + YAML) |
| Lifecycle hooks | Limited (via SDK event interception) | Shell-based hooks (`.factory/hooks/`) |

Factory gives you **more control over sub-agent definitions** — you define the model, tools, autonomy, and full system prompt per sub-agent. Copilot's built-in sub-agents are not user-configurable.

---

## 5. GitHub Integration: Two Approaches

You have two distinct paths for running Factory in GitHub, and your colleague Rich's approach differs from yours. Here's the full picture.

### 5.1 Direct CLI in GitHub Actions (Your Current Approach)

You install `droid exec` in a GitHub Actions runner and invoke it directly:

```yaml
steps:
  - uses: actions/checkout@v4
    with:
      fetch-depth: 0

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

**Characteristics:**
- You manage authentication (`FACTORY_API_KEY` secret)
- You manage event parsing (reading `github.event.pull_request` context yourself)
- You manage git identity configuration
- You write the prompt and control model selection
- Full control, but more manual wiring

### 5.2 Factory GitHub App (Rich's Approach)

The **Factory Droid GitHub App** (`Factory-AI/droid-action`) provides deeper integration:

- Install the app at org or repo level via `/install-github-app` CLI command
- App registers webhooks automatically
- `@droid` mentions in issues and PR comments trigger the agent
- Automated code review on new PRs without writing workflow YAML from scratch
- Short-lived installation tokens, automatically revoked after each run
- Permission verification (checks triggering user has write access)

**Key difference from your approach:** The GitHub App handles event routing, authentication token lifecycle, and trigger configuration. You get "inbuilt triggers" — the app receives GitHub events natively without you parsing webhook payloads.

**Security model:**
- Runs entirely on **your own runners** (GitHub-hosted or self-hosted)
- No persistent connection to Factory infrastructure beyond API auth
- Code is checked out transiently and discarded — Factory doesn't store source code
- Installation tokens are scoped to the specific repository

### 5.3 The `GITHUB_TOKEN` Problem

You've already hit this with Copilot: GitHub Actions bot comments using `GITHUB_TOKEN` don't trigger other workflows or automations (anti-recursion). The same applies if you're trying to chain Factory steps or trigger Copilot from a Factory review.

The same solutions apply:
- Use a **PAT** or **GitHub App token** instead of `GITHUB_TOKEN` for posting comments
- Use `workflow_dispatch` / `repository_dispatch` as intermediary triggers
- Use the Factory GitHub App which handles its own token lifecycle

### 5.4 For the Adapter

Your reusable workflow needs to abstract over:

| Concern | Copilot | Factory (CLI) | Factory (GitHub App) |
|---|---|---|---|
| Auth secret | `GH_TOKEN` / PAT | `FACTORY_API_KEY` | App-managed tokens |
| CLI install | Pre-installed or `gh extension install` | `curl -fsSL https://app.factory.ai/cli \| sh` | App pre-installed via action |
| Invocation | `copilot-cli -p "..."` or SDK | `droid exec "..."` | `@droid` mention |
| Model selection | Limited (Copilot-managed) | `-m claude-sonnet-4-5-20250929` | Configurable per workflow |
| Output parsing | SDK response / `-p` mode JSON | `--output-format json` or `stream-json` | App manages posting |
| Session continuity | SDK-managed | `--session-id <id>` | App-managed |

For the adapter's CI/CD path, the cleanest mapping is:

```
Copilot: copilot-cli --programmatic → JSON response
Factory: droid exec --output-format json → JSON response
```

Both give you a structured result you can parse identically in the workflow.

---

## 6. Session Continuity for Multi-Step Workflows

Factory supports chaining multiple `droid exec` calls that share context through session IDs.

### 6.1 Capturing the Session ID

```bash
# Step 1: Run analysis, capture session ID
RESULT=$(droid exec "analyze the PR changes" --output-format json)
SESSION_ID=$(echo "$RESULT" | jq -r '.session_id')

# Step 2: Continue with the same context
droid exec --session-id "$SESSION_ID" --auto low "now fix the issues you found"
```

Or from stream-json:

```bash
SESSION_ID=$(droid exec "analyze code" --output-format stream-json | \
  jq -r 'select(.type == "completion") | .session_id')
```

### 6.2 Multi-Step Workflow Pattern

```yaml
- name: Analyze
  id: analyze
  run: |
    RESULT=$(droid exec "analyze PR" --output-format json)
    echo "session_id=$(echo $RESULT | jq -r '.session_id')" >> $GITHUB_OUTPUT
    echo "summary=$(echo $RESULT | jq -r '.result')" >> $GITHUB_OUTPUT

- name: Fix issues
  if: steps.analyze.outputs.summary != ''
  run: |
    droid exec \
      --session-id "${{ steps.analyze.outputs.session_id }}" \
      --auto low \
      "fix the issues identified in your analysis"
```

### 6.3 Copilot Comparison

Copilot SDK handles session management internally — you don't pass session IDs between calls because the SDK maintains the conversation state in-process. For the adapter, this means:

- **Copilot**: Session state is implicit (SDK manages it)
- **Factory**: Session state is explicit (you pass `--session-id` between steps)

Your adapter's session management abstraction needs to account for this difference.

---

## 7. Autonomy Model

Factory's tiered autonomy system maps loosely to how you'd configure agent permissions in your reusable workflow.

| Factory Level | Allowed | CI/CD Use Case | Copilot Equivalent |
|---|---|---|---|
| Default (no flag) | Read-only | Analysis, planning, reports | Read-only review |
| `--auto low` | File edits only | Safe refactors, doc updates | Copilot makes suggestions |
| `--auto medium` | `npm install`, `git commit` (no push) | Dev builds, test runs | Copilot in sandbox |
| `--auto high` | `git push`, arbitrary execution | Full automation in isolated env | Copilot coding agent (full) |
| `--skip-permissions-unsafe` | Everything | Disposable containers only | N/A (Copilot doesn't expose this) |

Fail-fast behavior: if an action exceeds the autonomy level, `droid exec` **stops immediately** with a non-zero exit code and no partial changes. This is clean for CI — you can treat any non-zero exit as a failed step.

---

## 8. Sub-Agent Architecture Comparison

| Aspect | Copilot | Factory |
|---|---|---|
| Built-in sub-agents | Explore, Task, Plan, Code-review (4 total, Jan 2026) | Code, Knowledge, Reliability, Product, Tutorial (5 total) |
| User-defined sub-agents | Not supported | Custom Droids (markdown files in `.factory/droids/`) |
| Sub-agent prompts visible | No (closed source) | Yes (you write them) |
| Delegation model | Automatic (Copilot decides) | Automatic + manual (`/droid-name` or delegator pattern) |
| Model per sub-agent | No (Copilot-managed) | Yes (YAML frontmatter: `model: claude-sonnet-4-5-20250929`) |
| Tool constraints per sub-agent | No | Yes (YAML frontmatter: `tools: [Read, Search]`) |
| Autonomy per sub-agent | No | Yes (YAML frontmatter: `autonomy: low`) |

Factory's sub-agent model is **significantly more configurable**. For the adapter, this means Factory can express constraints that Copilot simply can't — which is fine as long as the adapter's interface allows optional provider-specific configuration that degrades gracefully.

---

## 9. Known Gaps and Gotchas

### 9.1 Custom Model Support in Headless Mode

You've already hit this. Factory maintains a **hardcoded allowlist** of built-in models for `droid exec -m`. Custom models defined in `~/.factory/settings.json` now work via the `custom:` prefix:

```bash
droid exec --model "custom:Kimi-K2-[Groq]-0" "analyze this codebase"
```

The index is 0-based from the `customModels` array. But newer models (like Claude 4.6 variants) may not appear in the built-in list until Factory updates their allowlist. You discovered this firsthand.

### 9.2 MCP Transport Constraints

- **CLI mode**: Supports stdio MCP servers (local processes).
- **Web/Cloud mode**: Requires HTTP MCP servers (can't spawn local processes).
- **GitHub Actions**: CLI mode, so stdio works — but your MCP server needs to be installable in the runner environment.

This mirrors the Copilot constraint: Copilot coding agent (cloud) only supports remote HTTP MCP servers, while Copilot Chat (local) supports stdio.

### 9.3 No Programmatic Issue Assignment

Unlike Copilot (which supports programmatic issue assignment via `agent_assignment` API parameter and `@copilot` mentions), Factory's GitHub App works through `@droid` mentions in issues/PRs. There's no documented REST/GraphQL API for programmatically assigning issues to the Factory agent the way Agent HQ supports for Copilot/Claude/Codex.

For the adapter, this means:
- **Copilot**: Can assign via API → agent starts work autonomously
- **Factory**: Either `@droid` mention (requires a comment) or `droid exec` in a workflow triggered by issue events

### 9.4 Reasoning Effort

Factory supports `--reasoning-effort` (`off | low | medium | high`) but not yet for custom models. Copilot doesn't expose this at all. For the adapter, this is a Factory-specific capability that should be an optional parameter.

### 9.5 Token Consumption Opacity

User reports indicate Factory's token consumption can be unpredictable and opaque. In a CI/CD context where you're running `droid exec` across many PRs, costs can accumulate quickly. BYOK mitigates this — you pay your model provider directly and can monitor usage through their dashboard.

---

## 10. Practical Adapter Interface

Based on everything above, here's what the Factory side of your adapter needs to handle:

```typescript
interface FactoryAdapterConfig {
  // Auth
  apiKey: string;                          // FACTORY_API_KEY

  // Execution
  model?: string;                          // -m flag (built-in or custom: prefix)
  autonomy?: 'low' | 'medium' | 'high';   // --auto level
  reasoningEffort?: 'off' | 'low' | 'medium' | 'high';
  workingDirectory?: string;               // --cwd

  // Tools
  enabledTools?: string[];                 // --enabled-tools
  disabledTools?: string[];                // --disabled-tools

  // Session
  sessionId?: string;                      // --session-id for continuation

  // Output
  outputFormat: 'json' | 'stream-json' | 'stream-jsonrpc';
}

interface AgentResult {
  success: boolean;
  result: string;
  sessionId: string;
  durationMs: number;
  numTurns: number;
}
```

The one-shot CI path:
```bash
droid exec --output-format json --auto low -m claude-sonnet-4-5-20250929 "prompt"
```

The multi-turn SDK path:
```bash
droid exec --input-format stream-jsonrpc --output-format stream-jsonrpc --auto low
# then read/write JSONL on stdio
```

Both map cleanly to the same `AgentResult` shape your adapter already uses for Copilot.

---

## 11. References

| Resource | URL |
|---|---|
| Droid Exec (headless) docs | https://docs.factory.ai/cli/droid-exec/overview |
| GitHub App integration | https://docs.factory.ai/integrations/github-app |
| GitHub Integration Security | https://docs.factory.ai/enterprise/github-integration-security |
| GitHub Actions cookbook | https://docs.factory.ai/guides/droid-exec/github-actions |
| Code review cookbook | https://docs.factory.ai/guides/droid-exec/code-review |
| Doc automation cookbook | https://docs.factory.ai/guides/droid-exec/document-automation |
| Building apps with droid exec | https://docs.factory.ai/guides/building/droid-exec-tutorial |
| Skills documentation | https://docs.factory.ai/cli/configuration/skills |
| Custom Droids | https://docs.factory.ai/cli/configuration/custom-droids |
| MCP configuration | https://docs.factory.ai/cli/configuration/mcp |
| Hooks reference | https://docs.factory.ai/reference/hooks-reference |
| BYOK configuration | https://docs.factory.ai/cli/byok/overview |
| Custom model headless issue (#169) | https://github.com/Factory-AI/factory/issues/169 |
| Factory GitHub repo | https://github.com/Factory-AI/factory |
| Sid Bharath guide | https://www.siddharthbharath.com/factory-ai-guide/ |
