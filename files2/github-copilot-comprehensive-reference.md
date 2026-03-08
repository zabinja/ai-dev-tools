# GitHub Copilot Comprehensive Reference

> **Date:** February 24, 2026  
> **Purpose:** Complete capability reference for GitHub Copilot across all surfaces and execution contexts. SDK-primary focus. Factory.AI comparisons included as annotations, not as the organizing frame.  
> **Versions pinned:** Copilot CLI v0.0.412 (Feb 19, 2026), `@github/copilot-sdk` technical preview

---

## 1. What Copilot Actually Is (A Surface Map)

Copilot is not one product. It is a family of products that share an underlying model infrastructure but expose completely different protocol surfaces. If you treat it as a single thing, you'll be confused by apparent contradictions. The surfaces are:

| Surface | Mode | Runtime | Primary Interface |
|---|---|---|---|
| **Coding Agent** | Fully autonomous, async | GitHub cloud (Actions VMs) | Issue assignment, Agents Panel, @copilot mention |
| **Agent Mode** (IDE) | Synchronous, interactive | Local (VS Code, JetBrains, Eclipse, Xcode) | Chat panel in editor |
| **Edit Mode** (IDE) | Targeted edits | Local | Chat panel, file picker |
| **Ask Mode** (IDE) | Q&A, no edits | Local | Chat panel |
| **Copilot CLI** | Interactive + programmatic | Terminal | TUI + `-p` flag |
| **Copilot SDK** | Programmatic | Your app | JSON-RPC over stdio/TCP |
| **Code Review** | Triggered on PRs | GitHub cloud | Rulesets, @copilot, VS Code |
| **Agent HQ** | Multi-agent orchestration | GitHub.com, VS Code, Mobile | Agents Panel, Mission Control |
| **Agentic Workflows** | CI-native natural-language tasks | GitHub Actions | Markdown in `.github/workflows/` |
| **Spaces** | Persistent shared context | GitHub.com | Web UI, CLI |
| **GitHub.com Chat** | Inline chat on issues/PRs | GitHub.com web | Built-in UI |
| **Slack/Teams** | Issue delegation | Messaging platforms | @github / @copilot mentions |
| **Mobile** | Review and delegate | iOS, Android | GitHub Mobile app |
| **Next Edit Suggestions** | Proactive code completion | VS Code | Inline ghost text |

Each surface has distinct auth requirements, tool access, MCP support, and capability limits. Understanding which surface you're targeting determines everything else.

---

## 2. The GitHub Copilot SDK (Primary Focus)

The SDK (`@github/copilot-sdk`) is the programmatic backbone for building applications on top of Copilot. It wraps the Copilot CLI process and communicates via JSON-RPC over stdio or TCP. This is the right layer for CI automation, custom web UIs, internal tools, and any application that needs to drive Copilot programmatically.

**Status as of Feb 2026:** Technical preview. Available in TypeScript/Node, Python, Go, and .NET. Community SDKs exist for Java, Rust, and C++. APIs change between releases — pin versions.

### 2.1 Installation

```bash
# TypeScript / Node.js (primary SDK)
npm install @github/copilot-sdk zod

# Python
pip install github-copilot-sdk

# Go
go get github.com/github/copilot-sdk/go

# .NET
dotnet add package GitHub.CopilotSdk
```

The Copilot CLI must also be installed (the SDK spawns and manages it):
```bash
npm install -g @github/copilot
```

Or the SDK can be pointed at an externally managed CLI process (see §2.8).

### 2.2 Architecture

```
┌─────────────────────────────────────┐
│   Your Application                  │
│   (CopilotClient)                   │
└────────────────┬────────────────────┘
                 │  JSON-RPC over stdio (or TCP)
┌────────────────▼────────────────────┐
│   Copilot CLI (server mode)         │
│   ~/.copilot/                       │
│   Session state, MCP config, agents │
└────────────────┬────────────────────┘
                 │  HTTPS
┌────────────────▼────────────────────┐
│   GitHub Copilot API                │
│   (Model routing, auth, rate limits)│
└─────────────────────────────────────┘
```

The SDK is a typed protocol wrapper — it handles spawning the CLI process, serializing/deserializing JSON-RPC messages, managing session state on disk, and exposing TypeScript events. The actual model calls go through the CLI to the Copilot API.

### 2.3 Client Lifecycle

```typescript
import { CopilotClient, defineTool } from "@github/copilot-sdk";

// Create the client
const client = new CopilotClient({
  // Auth (one of):
  githubToken: process.env.COPILOT_GITHUB_TOKEN,  // PAT or App installation token
  // useLoggedInUser: true,  // use existing `gh auth` session (default when no token)

  // Transport
  useStdio: true,   // true = stdio (default), false = TCP
  // port: 0,        // TCP port (0 = auto-assign); used when useStdio: false

  // CLI
  // cliPath: "/usr/local/bin/copilot",  // override CLI binary location
  logLevel: 'error',  // 'error' | 'warn' | 'info' | 'debug'
  
  // BYOK (optional — use custom model provider instead of Copilot subscription)
  // provider: { type: "openai", apiKey: process.env.OPENAI_API_KEY, model: "gpt-4o" }
  // provider: { type: "azure", apiKey: "...", model: "gpt-4o", endpoint: "https://..." }
  // provider: { type: "anthropic", apiKey: "...", model: "claude-3-7-sonnet-20250219" }
});

// Start the CLI process and establish connection
await client.start();

// ... use client.createSession() for work ...

// Clean up
await client.stop();
```

`client.start()` spawns the CLI process and waits for the JSON-RPC handshake to complete. Always pair with `client.stop()` in a finally block or process exit handler.

### 2.4 Session Creation: Full Options

```typescript
const session = await client.createSession({
  // Model selection
  model: "claude-sonnet-4-6",
  // Available models (as of Feb 2026):
  // "claude-sonnet-4-6"     (default)
  // "claude-opus-4-5"
  // "gpt-5.2"
  // "gpt-4.1"
  // "gpt-4.1-mini"
  // "o3"
  // "o4-mini"
  // Env override: COPILOT_MODEL

  // Streaming
  streaming: true,  // enable streaming events (recommended)

  // Reasoning control (SDK only — not exposed in CLI -p mode)
  reasoningEffort: "medium",  // "low" | "medium" | "high" | "xhigh"
  // Affects thinking depth and latency. "xhigh" is Copilot-specific extension.
  // Not available in CLI's -p mode; only via SDK.

  // System message (overrides/extends repo-level copilot-instructions.md)
  systemMessage: {
    content: "You are a security-focused code reviewer...",
    // role is always "system" — not configurable
  },

  // Custom agent (invokes a .agent.md profile)
  agent: "security-auditor",  // name from .github/agents/ or ~/.copilot/agents/

  // Context management (long-running sessions)
  infiniteSessions: {
    enabled: true,
    backgroundCompactionThreshold: 0.80,  // start compacting context at 80% full
    bufferExhaustionThreshold: 0.95,      // block new messages at 95% until compacted
    // Session state persisted at: ~/.copilot/session-state/{sessionId}/
  },

  // Tool injection (see §2.5)
  tools: [
    defineTool("my_tool", { ... }),
  ],

  // MCP servers (configure additional servers for this session)
  mcpServers: {
    "custom-server": {
      type: "stdio",
      command: "node",
      args: ["./my-mcp-server.js"],
    }
  },
});
```

### 2.5 Tool Injection: defineTool()

`defineTool()` is the SDK's mechanism for exposing custom functions to the agent's tool loop. Tools appear in the model's context as callable functions — the model decides when to invoke them.

```typescript
import { defineTool } from "@github/copilot-sdk";
import { z } from "zod";

// Basic tool with typed parameters
const fetchIssueTool = defineTool("fetch_issue", {
  description: "Retrieve the full content of a GitHub issue by number",
  parameters: z.object({
    repo: z.string().describe("Repository in owner/name format"),
    number: z.number().int().describe("Issue number"),
  }),
  handler: async ({ repo, number }) => {
    const issue = await octokit.issues.get({
      owner: repo.split("/")[0],
      repo: repo.split("/")[1],
      issue_number: number,
    });
    return {
      title: issue.data.title,
      body: issue.data.body,
      state: issue.data.state,
      labels: issue.data.labels.map(l => l.name),
    };  // any JSON-serializable value
  },
});

// Tool with optional parameters and union types
const searchCodeTool = defineTool("search_code", {
  description: "Search the codebase for a pattern",
  parameters: z.object({
    query: z.string(),
    fileType: z.enum(["ts", "py", "go", "any"]).optional().default("any"),
    caseSensitive: z.boolean().optional().default(false),
  }),
  handler: async ({ query, fileType, caseSensitive }) => {
    // ... implementation ...
    return { matches: [], count: 0 };
  },
});

// Tool that returns rich markdown (for display in IDE chat)
const generateReportTool = defineTool("generate_report", {
  description: "Generate a quality gate report",
  parameters: z.object({ commitSha: z.string() }),
  handler: async ({ commitSha }) => {
    const report = await runQualityChecks(commitSha);
    return `## Quality Report for ${commitSha}\n\n${report.markdown}`;
  },
});

// Register tools in the session
const session = await client.createSession({
  model: "claude-sonnet-4-6",
  tools: [fetchIssueTool, searchCodeTool, generateReportTool],
});
```

**Important characteristics of `defineTool()`:**
- The model sees the tool name, description, and parameter schema — write clear descriptions
- The model decides when to call the tool; you cannot force invocation
- Handler errors are caught and returned to the model as error tool results
- Return value must be JSON-serializable (strings, numbers, objects, arrays)
- Rich text/markdown strings are passed through as-is for IDE rendering
- Tools registered at session creation are available for the full session lifetime

**Difference from MCP:** `defineTool()` is in-process — your handler runs inside your application. MCP servers run as separate processes or remote HTTP endpoints. `defineTool()` has lower latency and tighter integration with your app state; MCP is more portable across agents. Both can be used simultaneously.

### 2.6 Events: Complete Reference

The SDK emits typed events. Wire listeners before calling `send()` or `sendAndWait()`.

```typescript
// ─── CONTENT EVENTS ──────────────────────────────────────────────

// Token-by-token streaming response
session.on("assistant.message_delta", (event) => {
  const delta: string = event.data.deltaContent;
  process.stdout.write(delta);
});

// Complete assistant turn finished
session.on("session.idle", () => {
  // Agent has finished its current turn and is waiting for next input
  // OR the tool loop has completed and all tool calls are resolved
});

// ─── TOOL EVENTS ─────────────────────────────────────────────────

// Agent is invoking a tool (built-in or custom)
session.on("tool_call", (event) => {
  console.log(`Tool called: ${event.data.toolName}`);
  console.log(`Parameters:`, event.data.parameters);
});

// Tool returned a result
session.on("tool_result", (event) => {
  console.log(`Tool result from ${event.data.toolName}:`, event.data.result);
});

// ─── LIFECYCLE EVENTS ────────────────────────────────────────────

// Session started (after createSession resolves)
client.on("session_start", ({ sessionId, timestamp }) => {
  console.log(`Session ${sessionId} started at ${timestamp}`);
});

// Session ended (after session.destroy() or client.stop())
client.on("session_end", ({ sessionId, durationMs }) => {
  console.log(`Session lasted ${durationMs}ms`);
});

// Context window approaching limits (triggers compaction if infiniteSessions enabled)
session.on("context_warning", ({ percentFull }) => {
  console.warn(`Context ${percentFull}% full`);
});

// ─── ERROR EVENTS ────────────────────────────────────────────────

client.on("error", (err) => {
  console.error("Client error:", err);
});

session.on("session_error", (err) => {
  console.error("Session error:", err);
});
```

### 2.7 Sending Messages

```typescript
// sendAndWait: send message, block until agent idle, return full response
const response = await session.sendAndWait({
  prompt: "Analyze the authentication module for security issues",
  // context: [...]  // optional additional context objects
});
console.log(response.text);  // complete response text

// send: fire-and-forget, use with event listeners for streaming
await session.send({
  prompt: "Now fix the issues you identified",
});
// Completion detected via session.on("session.idle")

// Multi-turn conversation
await session.sendAndWait({ prompt: "Review the auth module" });
await session.sendAndWait({ prompt: "Now generate unit tests for the issues you found" });
await session.sendAndWait({ prompt: "Create a PR with your changes" });
// All three turns share context within the same session
```

**Context objects (attaching files/data):**
```typescript
await session.sendAndWait({
  prompt: "Review this diff for security issues",
  context: [
    { type: "file", path: "/path/to/changed-file.ts" },
    { type: "text", content: gitDiff, label: "PR diff" },
  ],
});
```

### 2.8 Hooks: Intercepting Tool Calls

Hooks let you intercept, modify, or block agent operations before they execute. This is how you implement safety rails, audit logging, or custom approval workflows.

```typescript
// ─── PRE-TOOL HOOKS (can block or modify) ─────────────────────────

client.on('pre_tool_use', (input) => {
  // Destructured input: { tool_name, parameters, sessionId }
  
  // Block dangerous shell commands
  if (input.tool_name === 'shell') {
    const cmd = input.parameters.command ?? "";
    const blocked = ["rm -rf", "git push --force", "DROP TABLE"].some(p => cmd.includes(p));
    if (blocked) {
      return { allow: false, reason: `Command blocked by policy: ${cmd}` };
    }
  }
  
  // Block writes outside project directory
  if (input.tool_name === 'write_file') {
    const path = input.parameters.path ?? "";
    if (!path.startsWith(process.cwd())) {
      return { allow: false, reason: "Writes outside project dir are blocked" };
    }
  }
  
  // Audit log all tool calls
  auditLog.append({ tool: input.tool_name, params: input.parameters, ts: Date.now() });
  
  // Allow by default
  return { allow: true };
});

// ─── POST-TOOL HOOKS (observe results) ────────────────────────────

client.on('post_tool_use', (input, result) => {
  metrics.recordToolCall(input.tool_name, result.success, result.durationMs);
});

// ─── LIFECYCLE HOOKS ──────────────────────────────────────────────

client.on('session_start', ({ sessionId, timestamp }) => {
  db.createSession({ id: sessionId, startedAt: timestamp });
});

client.on('session_end', ({ sessionId, durationMs, numTurns }) => {
  db.closeSession({ id: sessionId, durationMs, numTurns });
});
```

Returning `{ allow: false, reason: "..." }` from a `pre_tool_use` hook causes the SDK to return the reason to the model as a tool error, allowing the model to try a different approach rather than crashing.

### 2.9 Transport Modes: stdio vs TCP

**stdio (default):** SDK spawns the CLI as a subprocess and communicates over stdin/stdout pipes. Simplest setup, process lifecycle tied to your app.

**TCP:** SDK connects to a separately running CLI server process. Useful when:
- Multiple SDK clients share one CLI instance (dev environment, testing)
- The CLI runs in a different container from your app
- You want to debug the JSON-RPC stream without modifying your app

```typescript
// TCP client (SDK side)
const client = new CopilotClient({
  useStdio: false,
  port: 9000,  // 0 = auto-assign free port
});

// Start CLI in server mode separately:
// copilot --server --port 9000
```

You can run the CLI server externally and attach multiple clients:
```bash
copilot --server --port 9000 &
# Multiple SDK clients can connect to the same process
# Useful for dev/test environments sharing a single auth session
```

### 2.10 BYOK: Bring Your Own Key

Use the SDK without a Copilot subscription by providing your own API keys from OpenAI, Azure AI Foundry, or Anthropic:

```typescript
// OpenAI
const client = new CopilotClient({
  provider: {
    type: "openai",
    apiKey: process.env.OPENAI_API_KEY,
    model: "gpt-4o",
    // organization: process.env.OPENAI_ORG_ID,  // optional
  }
});

// Azure AI Foundry
const client = new CopilotClient({
  provider: {
    type: "azure",
    apiKey: process.env.AZURE_AI_KEY,
    model: "gpt-4o",
    endpoint: "https://your-resource.openai.azure.com",
    apiVersion: "2024-02-15-preview",
  }
});

// Anthropic
const client = new CopilotClient({
  provider: {
    type: "anthropic",
    apiKey: process.env.ANTHROPIC_API_KEY,
    model: "claude-3-7-sonnet-20250219",
  }
});
```

BYOK routes model calls directly to your provider — GitHub's Copilot API is bypassed for the LLM call. The CLI's tooling, session management, and MCP integration still function. Rate limiting and costs come from your provider, not GitHub.

### 2.11 Infinite Sessions: Context Management

Long-running agentic tasks exhaust context windows. The SDK handles this automatically when `infiniteSessions` is enabled:

```typescript
const session = await client.createSession({
  infiniteSessions: {
    enabled: true,
    backgroundCompactionThreshold: 0.80,  // compact when 80% full (background, non-blocking)
    bufferExhaustionThreshold: 0.95,      // block at 95% until compaction completes
  },
});
```

**How compaction works:**
1. Agent builds a summary of conversation history completed so far
2. That summary replaces the full history in the context window
3. New messages continue building on the summary
4. `session-state/` preserves full state on disk; compacted context stays in memory

Session state is persisted at `~/.copilot/session-state/{sessionId}/`. This means sessions survive process restarts — you can reconnect to a previously started session if you have its ID.

Without `infiniteSessions`, the session errors out when the context window fills. For any task that might run more than a few turns, enable it.

### 2.12 Multi-Language SDK Examples

**Python:**
```python
from github_copilot_sdk import CopilotClient, defineTool, Param
from pydantic import BaseModel

class IssueParams(BaseModel):
    repo: str
    number: int

async def main():
    client = CopilotClient(github_token=os.environ["COPILOT_TOKEN"])
    await client.start()

    @defineTool(description="Fetch issue details")
    async def fetch_issue(params: IssueParams) -> dict:
        # ... implementation
        return {"title": "...", "body": "..."}

    session = await client.create_session(
        model="claude-sonnet-4-6",
        reasoning_effort="medium",
        tools=[fetch_issue],
    )

    response = await session.send_and_wait("Analyze recent security issues in this repo")
    print(response.text)
    
    await client.stop()
```

**Go:**
```go
import copilot "github.com/github/copilot-sdk/go"

func main() {
    client := copilot.NewClient(&copilot.ClientConfig{
        GithubToken: os.Getenv("COPILOT_TOKEN"),
    })
    
    if err := client.Start(ctx); err != nil {
        log.Fatal(err)
    }
    defer client.Stop(ctx)
    
    session, err := client.CreateSession(ctx, &copilot.SessionConfig{
        Model:           "claude-sonnet-4-6",
        ReasoningEffort: copilot.ReasoningEffortMedium,
    })
    
    response, err := session.SendAndWait(ctx, "Review auth module")
    fmt.Println(response.Text)
}
```

**.NET / C#:**
```csharp
using GitHub.CopilotSdk;

var client = new CopilotClient(new CopilotClientOptions {
    GithubToken = Environment.GetEnvironmentVariable("COPILOT_TOKEN")
});

await client.StartAsync();

var session = await client.CreateSessionAsync(new SessionOptions {
    Model = "claude-sonnet-4-6",
    ReasoningEffort = ReasoningEffort.Medium,
});

var response = await session.SendAndWaitAsync("Analyze the codebase for issues");
Console.WriteLine(response.Text);

await client.StopAsync();
```

### 2.13 Building a Custom Web UI (SSE Pattern)

The SDK is designed to back custom web chat interfaces. The pattern is: SDK client on your server, SSE stream to browser.

```typescript
// server.ts — Express server powering a custom AI chat UI
import express from "express";
import { CopilotClient, defineTool } from "@github/copilot-sdk";

const app = express();
const client = new CopilotClient({ githubToken: process.env.COPILOT_TOKEN });
await client.start();

// Custom tools available to all sessions
const qualityGateTool = defineTool("check_quality_gate", {
  description: "Run quality checks and return pass/fail status",
  parameters: z.object({ target: z.string() }),
  handler: async ({ target }) => {
    return await runChecks(target);
  },
});

app.post("/api/chat", async (req, res) => {
  const { message, sessionId: existingSessionId } = req.body;

  // SSE headers
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");
  res.setHeader("Connection", "keep-alive");

  const session = await client.createSession({
    model: "claude-sonnet-4-6",
    streaming: true,
    systemMessage: { content: "You are a code assistant for our platform." },
    tools: [qualityGateTool],
    infiniteSessions: { enabled: true },
  });

  // Stream deltas to browser
  session.on("assistant.message_delta", (event) => {
    res.write(`data: ${JSON.stringify({ type: "delta", text: event.data.deltaContent })}\n\n`);
  });

  // Notify browser of tool calls (optional — for showing "checking quality gate..." UI)
  session.on("tool_call", (event) => {
    res.write(`data: ${JSON.stringify({ type: "tool", name: event.data.toolName })}\n\n`);
  });

  session.on("session.idle", () => {
    res.write(`data: ${JSON.stringify({ type: "done", sessionId: session.id })}\n\n`);
    res.end();
  });

  await session.send({ prompt: message });
});

app.listen(3000);
```

### 2.14 CI/CD Pattern: Structured Output

The CLI's `-p` mode produces text. For structured output in CI, use the SDK with a JSON-requesting system prompt:

```typescript
// ci-review.ts — used as a GitHub Actions step
async function runCIReview(prDiff: string): Promise<ReviewResult> {
  const client = new CopilotClient({ githubToken: process.env.COPILOT_TOKEN });
  await client.start();

  const session = await client.createSession({
    model: "gpt-5.2",
    reasoningEffort: "high",
    systemMessage: {
      content: `You are a code reviewer. 
      Always respond with a JSON object matching:
      { "findings": [{ "severity": "critical"|"high"|"medium"|"low", "file": string, "line": number, "message": string, "suggestion": string }], "approved": boolean, "summary": string }
      No markdown wrapping, just raw JSON.`
    },
  });

  let rawResult = "";
  session.on("assistant.message_delta", (e) => { rawResult += e.data.deltaContent; });
  await session.sendAndWait({ prompt: `Review this diff:\n\n${prDiff}` });

  await session.destroy();
  await client.stop();

  return JSON.parse(rawResult) as ReviewResult;
}
```

### 2.15 Session State and Persistence

```typescript
// Get the session ID for later reference
const sessionId = session.id;  // UUID string
const workspacePath = session.workspacePath;  // ~/.copilot/session-state/{sessionId}/

// Check session status
const status = session.status;  // "active" | "idle" | "compacting" | "destroyed"

// Destroy a session (removes from memory; state files remain on disk)
await session.destroy();

// Note: There is no SDK API to reconnect to a session by ID in the current preview.
// If the process dies, start a fresh session. Session state on disk is for compaction
// recovery, not for cross-process continuation (unlike Factory's --session-id flag).
```

---

## 3. Copilot CLI

The Copilot CLI (`@github/copilot` on npm) replaced the deprecated `gh-copilot` extension in October 2025. It is in public preview. The SDK wraps this CLI — understanding the CLI helps when debugging SDK behavior.

### 3.1 Installation and Auth

```bash
npm install -g @github/copilot

# Auth (one of):
gh auth login                          # Use existing gh session
export COPILOT_GITHUB_TOKEN="ghp_..."  # Explicit token (PAT or App token)
export GH_TOKEN="ghp_..."             # Also accepted

copilot --version  # verify install
```

**Config locations:**
- Main config: `~/.copilot/config.json` (override: `XDG_CONFIG_HOME`)
- MCP servers: `~/.copilot/mcp-config.json`
- Custom agents: `~/.copilot/agents/*.agent.md`
- User instructions: `~/.copilot/instructions/*.instructions.md` (v0.0.412+)
- Session state: `~/.copilot/session-state/`

### 3.2 Interactive Mode

```bash
copilot
```

Full-screen TUI with the following capabilities:

**Slash commands (inside a session):**
```
/agent <name>       Switch to a custom agent profile
/mcp list           Show connected MCP servers and their tools
/mcp add <url>      Add an MCP server to the session
/delegate <task>    Delegate current context to the cloud coding agent (async)
/allow-all          Pre-approve all tool calls for this session
/yolo               Shorthand for /allow-all
/share              Save session as Markdown or GitHub Gist
/session            View session metadata (ID, model, token usage)
/fleet <goal>       Launch parallel multi-agent task (see §3.4)
Shift+Tab           Cycle between Ask / Plan / Autopilot modes
Ctrl+T              Toggle reasoning trace display
```

**@ context providers:**
```
@file:path/to/file.ts      Reference a specific file
@dir:src/                  Reference a directory tree
@issue:owner/repo#123      Reference a GitHub issue
@pr:owner/repo#456         Reference a pull request
@symbol:functionName       Reference a code symbol
```

**Mode cycling (Shift+Tab):**
- **Ask**: Chat only, no modifications
- **Plan**: Generates a plan before executing; shows steps before acting
- **Autopilot**: Full autonomous execution with pre-approved tools

### 3.3 Programmatic Mode (-p flag)

```bash
# Basic one-shot
copilot -p "Analyze the authentication module and list security issues"

# With model selection
copilot -p "task" --model "gpt-5.2"
# or
COPILOT_MODEL="claude-opus-4-5" copilot -p "task"

# Tool permission controls
copilot -p "Refactor login handler" --allow-tool=apply_edit
copilot -p "Run full analysis and fix tests" --allow-all-tools --autopilot
copilot -p "Sensitive task" --deny-tool=shell  # allow edits but not shell exec

# Autopilot with continuation limit
copilot -p "Fix failing tests" --allow-all-tools --autopilot --max-autopilot-continues 10

# Resume most recent session
copilot --resume -p "continue the refactoring from earlier"

# Use a custom agent
copilot --agent=security-auditor -p "Scan the payment module"

# Working directory
cd /path/to/repo && copilot -p "Review changes"
# (No --cwd flag equivalent; must cd)

# Exit codes: 0=success, non-zero on permission errors or failures
# Use in CI: || exit 1
```

**Key limitation:** No structured JSON output mode. `-p` writes to stdout as text. For parseable CI results, use the SDK (§2.14) or parse text heuristically.

### 3.4 Fleet Mode: Parallel Multi-Agent Tasks

```bash
# Launch multiple agents in parallel on the same goal
copilot /fleet "implement the user profile feature"

# Copilot:
# 1. Decomposes the goal into parallel subtasks
# 2. Spawns N agent instances (one per subtask)
# 3. Each runs independently, writing to separate branches
# 4. Results are aggregated and presented for review
```

Fleet mode is unique to Copilot — there is no Factory equivalent. It's useful for parallelizing work like "implement A and B simultaneously and compare results" or "try three different approaches to this algorithm."

**Constraints:**
- Each parallel agent runs with the same tool permissions as the parent session
- Agents don't coordinate in real time; they run independently
- Results require human review to merge
- Available in interactive mode only (not `-p` flag mode as of Feb 2026)

### 3.5 CLI Tool Reference

The CLI exposes built-in tools to the agent. These are the tools you control with `--allow-tool` and `--deny-tool`:

| Tool | What it does | Risk level |
|---|---|---|
| `read_file` | Read file contents | Low |
| `list_dir` | List directory contents | Low |
| `search` | Semantic search over codebase | Low |
| `fetch` | HTTP GET requests | Medium |
| `apply_edit` | Write file changes | Medium |
| `run_terminal` / `shell` | Execute shell commands | High |
| `git` | Git operations (commit, branch, etc.) | Medium-High |
| `create_pr` | Create GitHub pull request | High |
| `assign_issue` | Assign issue to a user/agent | Medium |

Tool names vary slightly between CLI versions. Use `copilot --help` or watch `pre_tool_use` events to discover exact names at runtime.

---

## 4. Copilot Coding Agent (Cloud/Autonomous)

The coding agent is a fully autonomous agent that runs in GitHub's cloud infrastructure. It is completely separate from the IDE and CLI surfaces — it runs asynchronously in ephemeral VMs and communicates back via PR creation and GitHub comments.

### 4.1 What It Does

1. Spins up an ephemeral Ubuntu Linux environment (GitHub Actions runner)
2. Clones the repository and runs `copilot-setup-steps.yml` if present
3. Analyzes the codebase using RAG-powered semantic code search
4. Makes code changes, runs tests, and iterates until the task is complete or time runs out
5. Pushes commits to a `copilot/`-prefixed branch
6. Opens a draft PR tagged `[WIP]` and requests review from the assigning user
7. Responds to `@copilot` mentions in PR comments to iterate further

**Session timeout:** 60 minutes. Hard limit, no extension.  
**Branch constraint:** Can only push to `copilot/*` branches. Your own branch protection rules don't apply here.  
**PR model:** One PR per task. Not one-to-many.

### 4.2 Trigger Mechanisms

| Trigger | How | Notes |
|---|---|---|
| Issue assignment | Set assignee to `@copilot` on github.com, Mobile, or Agents Panel | Most common; fires immediately |
| VS Code delegation | `/delegate TASK` in CLI, or "Delegate" button in Chat view | Forwards current chat context |
| Agents panel | `github.com/copilot/agents` — new task form | Works from any page |
| PR comment | `@copilot` mention on an existing coding agent PR | Causes agent to iterate |
| Agent HQ (Pro+/Enterprise) | Agent picker or `@claude`, `@codex`, `@copilot` mentions | Routes to chosen agent |
| GitHub Mobile | Assign issue in the mobile app | Same cloud agent |
| Linear / Azure Boards | Task assignment via integrations | Context travels with task |
| Slack / Teams | Issue delegation through GitHub integration | Link to PR returned in thread |

**No CI trigger path.** You cannot fire the cloud coding agent from a GitHub Actions step and get a structured result. There is no REST or GraphQL API for this. If you need headless programmatic agent execution, use the CLI's `-p` mode or the SDK (which runs the agent locally on your runner, not in GitHub's cloud environment).

### 4.3 Execution Environment Details

| Property | Details |
|---|---|
| Base OS | Ubuntu (latest GitHub-hosted runner) |
| Network | Firewall ON by default (see §4.4) |
| Auth | Short-lived GitHub App token scoped to the repo |
| File access | Full repo checkout; no access outside repo |
| Branch writes | `copilot/*` branches only |
| CI trigger | Your workflows don't run until you manually approve the PR |
| Self-hosted runners | Supported; recommended for internal network access |
| Supported runner OS | Ubuntu x64 and Windows x64 (macOS not supported) |

### 4.4 Firewall and Network

The coding agent runs with a built-in network firewall enabled by default.

**Always allowed (can't be blocked):**
- GitHub.com and GitHub APIs
- GitHub MCP server
- OS package repositories (Debian, Ubuntu, Red Hat)

**Default allowlist covers:**
- Container registries: Docker Hub, GitHub Container Registry, Azure CR, AWS ECR, Google Container Registry
- Language package managers: npm, PyPI, crates.io, Maven Central, NuGet, Go module proxy, RubyGems
- Cloud provider CDNs
- Common certificate authorities

**Customizing the allowlist** (Settings → Copilot → Coding agent → Custom allowlist):
```
# Allow by domain (includes all subdomains)
packages.internal.corp

# Allow by URL prefix (exact path and descendants only)
https://artifacts.internal.corp/internal-registry/
```

**Critical security limitation:** The firewall applies only to processes the agent starts via its Bash tool. **MCP server network calls bypass the firewall entirely.** This is documented. If you configure an MCP server, it can make arbitrary network calls.

**Disabling the firewall:** Can be disabled entirely in Settings → Copilot → Coding agent, but strongly not recommended. If you need broader access, extend the allowlist instead.

### 4.5 Environment Setup: copilot-setup-steps.yml

```yaml
# .github/workflows/copilot-setup-steps.yml
# This job name is magic — must be exactly "copilot-setup-steps"
name: "Copilot Setup Steps"

on:
  workflow_dispatch:
  push:
    paths:
      - .github/workflows/copilot-setup-steps.yml

jobs:
  copilot-setup-steps:          # ← EXACT name required; any other name is silently ignored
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
      # Add anything the agent needs: test runners, linters, database setup, etc.
```

**Notes:**
- Setup job runs before the agent starts work, using your permissions (not the agent's token)
- Runs on the same runner as the agent; what you install here is available to it
- macOS runners not supported — Ubuntu x64 and Windows x64 only
- Self-hosted runners work and are recommended when you need internal network access

### 4.6 Custom Instructions for the Coding Agent

```markdown
<!-- .github/copilot-instructions.md -->
# Copilot Instructions

## Project Stack
- Python 3.11, FastAPI, PostgreSQL (SQLAlchemy 2.0 with async)
- Tests: pytest + httpx for async API tests; fixtures in tests/conftest.py
- Dependency management: uv (not pip directly)

## Coding Standards
- All public functions must have type hints and a numpy-style docstring
- Prefer composition over inheritance
- No `Any` type annotations — use `TypeVar` or `Protocol` instead

## How to Run Tests
```bash
uv run pytest tests/ -v --tb=short
```

## Definition of Done
- Feature implemented with tests (coverage ≥ 90% for new code)
- All existing tests pass
- No new linting errors (`ruff check .`)
- PR description includes migration notes if DB schema changed
```

This file is read by the coding agent, by agent mode in IDEs, and by Copilot Chat across all surfaces. It applies globally. Additional instructions can be added in Settings → Copilot → Custom instructions (separate text field, merged with the file).

### 4.7 MCP in the Coding Agent

The coding agent supports MCP servers configured in repository settings (Settings → Copilot → Coding agent → MCP configuration):

```json
{
  "mcpServers": {
    "azure-devops": {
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
    },
    "internal-api": {
      "type": "http",
      "url": "https://mcp.internal.corp/v1"
    }
  }
}
```

**Transport constraints:**
- Remote HTTP: Supported. No OAuth — use API key / bearer token only.
- stdio (local): Supported via `"type": "local"` with `command`/`args`. These run on the Actions runner, not the developer's local machine.
- **MCP secrets:** Must be named with `COPILOT_MCP_` prefix in the repo's Copilot environment to be referenced in the JSON config.

**Built-in MCP servers (always available):**
- GitHub MCP server: repos, issues, PRs, commits, workflow runs
- Playwright MCP: browser automation for testing

### 4.8 Hooks in the Coding Agent

The coding agent supports shell-based hooks triggered at lifecycle events. Configure via `.github/copilot-coding-agent.json`:

```json
{
  "hooks": {
    "post_edit": "ruff check . --fix && ruff format .",
    "pre_commit": "pytest tests/unit -x -q",
    "post_test": "echo 'Tests complete' >> .copilot-log"
  }
}
```

Hooks run in the agent's environment. Use them for: linting after edits, running fast tests before commit, custom validation, audit logging.

---

## 5. Copilot in IDEs: Ask, Edit, and Agent Modes

### 5.1 The Three Modes

Copilot in VS Code (and other IDEs) operates in three distinct modes via a dropdown in the Chat panel:

| Mode | What it does | Edits files? | Runs code? | Tool access |
|---|---|---|---|---|
| **Ask** | Q&A, explanations, analysis | No | No | Read-only |
| **Edit** | Targeted edits to specified files | Yes, to specified files | No | File writes (bounded) |
| **Agent** | Multi-step autonomous task completion | Yes, any file | Yes | Full tool access |

**Agent mode is the most capable:** The agent reads files, runs terminal commands, installs dependencies, runs tests, identifies failures, loops back to fix them — all within the editor session. Every action is proposed before execution by default, or pre-approved for the session.

### 5.2 IDE Support Matrix (Feb 2026)

| Feature | VS Code | JetBrains | Eclipse | Xcode | Visual Studio |
|---|---|---|---|---|---|
| Agent mode | ✅ GA | ✅ GA | ✅ GA | ✅ GA | ✅ GA |
| Edit mode | ✅ GA | ✅ GA | ✅ | ✅ | ✅ GA |
| Ask mode | ✅ GA | ✅ GA | ✅ GA | ✅ GA | ✅ GA |
| Custom agents | ✅ GA | ✅ Preview | ✅ Preview | ✅ Preview | ✅ GA |
| MCP (stdio) | ✅ | ✅ | ✅ | ✅ | ✅ |
| MCP (HTTP) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Delegate to coding agent | ✅ | Partial | Partial | Partial | ✅ |
| Next edit suggestions | ✅ | ✅ GA | ✅ | ✅ | — |
| Model picker | ✅ | ✅ | ✅ | ✅ | ✅ |
| Spaces | ✅ | Preview | Preview | Preview | ✅ |

### 5.3 Context Providers in IDE

In VS Code, use `@` to attach context:
```
@workspace     The entire workspace (indexed, not full file text)
@file          Pick specific files to include
@symbol        Reference a code symbol (function, class, etc.)
@vscode        VS Code configuration and extension context
@github        GitHub issues, PRs, commits, discussions
@terminal      Terminal output
#file          Inline file reference in message text
#selection     Current editor selection
```

The agent mode uses all attached context plus its own file reading/search tools.

### 5.4 Delegation: IDE → Cloud Agent Handoff

From within an IDE or CLI session, you can hand off the current task to the cloud coding agent:

```bash
# CLI: delegate current context to cloud agent
copilot /delegate "Refactor the auth module to use JWT refresh tokens"
# Returns a PR link; cloud agent takes over asynchronously
```

**VS Code:** "Delegate to coding agent" button appears in the Chat view for repos where the coding agent is enabled. Current chat context — including referenced files and prior conversation — is forwarded.

This creates a handoff from local interactive work to async cloud execution. The local session ends; the cloud agent continues on a `copilot/` branch.

### 5.5 Next Edit Suggestions

A distinct feature from chat — not agentic, but worth documenting:

Copilot analyzes your recent edits and predicts where you'll edit next, showing ghost text suggestions in those locations. As you complete one change, it pre-loads the next related change for one-click acceptance.

- Available in VS Code, JetBrains, Xcode, Eclipse
- Works alongside (doesn't replace) inline completions
- Understands refactoring patterns: if you rename a function, it suggests updating all call sites
- No chat interaction required — purely predictive

---

## 6. Custom Agents (.agent.md)

Custom agents are file-based configurations that specialize Copilot's behavior for a specific domain or task type. They define the model, tools, MCP servers, and system prompt for a named agent persona.

### 6.1 File Format

```markdown
---
name: security-auditor
description: Security-focused reviewer for OWASP Top 10 and supply chain issues
model: claude-opus-4-5
tools:
  - read
  - search
  - fetch
  - shell
  - github-mcp/get_issue
  - github-mcp/search_code
mcp-servers:
  security-scanner:
    type: local
    command: node
    args: [./tools/security-mcp-server.js]
    env:
      SCANNER_API_KEY: "${SCANNER_API_KEY}"
  snyk:
    type: http
    url: https://mcp.snyk.io/v1
    headers:
      Authorization: "Bearer ${SNYK_TOKEN}"
---

# Security Auditor

You are a security-focused code reviewer with deep expertise in OWASP Top 10 and supply chain security.

## Your Role
- Identify vulnerabilities with clear security impact
- Classify findings by severity: Critical, High, Medium, Low
- Provide a concrete remediation for each finding
- Do not flag style issues or architecture concerns unless they have security implications

## When Reviewing
1. Start with dependency audit (`npm audit` / `pip audit` / `cargo audit`)
2. Check for hardcoded secrets or credentials
3. Review authentication and authorization logic
4. Look for injection vulnerabilities (SQL, command, path traversal)
5. Check for insecure deserialization
6. Validate input sanitization on all user-controlled data

## Output Format
For each finding:
- **File:** path/to/file.ts:line
- **Severity:** Critical/High/Medium/Low
- **Issue:** One-line description
- **Detail:** Explanation of the risk
- **Fix:** Concrete code change or remediation steps
```

**YAML frontmatter fields:**

| Field | Description | Notes |
|---|---|---|
| `name` | Agent identifier | Used in `/agent`, `--agent=`, dropdowns |
| `description` | One-line purpose | Shown in agent picker; helps Copilot route automatically |
| `model` | Model ID to use | Overrides session/org default |
| `tools` | Allowed tools list | Restricts which built-in tools are available |
| `mcp-servers` | MCP server config | Extends or overrides session-level MCP |
| `handoffs` | Other agents to delegate to | VS Code only; not yet supported for cloud coding agent |

**Prompt length limit:** 30,000 characters.

### 6.2 Scopes and Priority

Agents are loaded from multiple locations, lowest-scope wins on name conflicts:

| Scope | Location | Available to |
|---|---|---|
| Repository | `.github/agents/*.agent.md` | All contributors to that repo |
| Organization | `{org}/.github-private/.github/agents/*.agent.md` | All repos in the org |
| User (CLI only) | `~/.copilot/agents/*.agent.md` | Your personal CLI sessions |
| VS Code workspace | `.github/agents/` (same as repo) or workspace profile | IDE sessions |

Organization-level agents are useful for standard personas (legal reviewer, accessibility auditor, performance analyst) that every team should have available.

### 6.3 Invocation

```bash
# CLI interactive
copilot /agent security-auditor

# CLI programmatic
copilot --agent=security-auditor -p "Scan the payment module for vulnerabilities"

# SDK
const session = await client.createSession({ agent: "security-auditor" });

# IDE: dropdown in Chat panel, or type /agent security-auditor in chat
```

Copilot also auto-routes to agents when the task description clearly matches an agent's `description` field.

### 6.4 Community Marketplace: awesome-copilot

GitHub maintains `github/awesome-copilot` as the official community repository of custom agent profiles and `.github/copilot-instructions.md` examples. Notable community agents include:

- PagerDuty incident responder
- JFrog security scanner
- Neon database operations
- DataDog observability analyst
- Dataiku ML pipeline assistant

```bash
# Invoke a community partner agent
copilot --agent=pagerduty-incident-responder \
  -p "Summarize active P1 incidents and propose investigation steps"
```

### 6.5 Handoffs Between Agents (VS Code)

```markdown
---
name: code-implementer
handoffs:
  - name: test-writer
    condition: "after implementation is complete"
  - name: security-auditor  
    condition: "when security-sensitive code is modified"
---
```

Agent-to-agent handoffs let you chain specialists automatically. Currently supported in VS Code only; not yet available in the cloud coding agent.

---

## 7. Code Review

### 7.1 Zero-Configuration via Rulesets

The simplest way to enable AI code review — no YAML required:

1. Repository Settings → Rules → Rulesets
2. Create a branch ruleset targeting protected branches (e.g., `main`)
3. Add rule: **"Request a review from Copilot"**
4. Save

Copilot now acts as a required reviewer on every matching PR. It posts inline suggestions as review comments.

**Re-review limitation:** After Copilot posts its initial review, there is no API to trigger a re-review after new commits are pushed. You must click "Re-request review" manually. This breaks fully automated iterative review loops.

### 7.2 Manual Triggers

```bash
# In any PR comment
@copilot please review this PR focusing on security and performance

# From VS Code (GitHub Pull Requests extension)
# Right-click PR → "Request Copilot Review"
```

### 7.3 Review → Fix Loop (Pro/Pro+ Plans)

Copilot code review can automatically pass its suggestions to the coding agent to auto-apply fixes:

1. Copilot reviews PR and posts suggestions
2. User clicks "Fix with Copilot" on a suggestion
3. Coding agent creates a new commit on the branch addressing the suggestion

This creates a two-step loop — no additional configuration needed. Available for Pro and Pro+ plans.

### 7.4 SDK-Based Custom Review Workflows

For more control than the managed review, use the SDK to build a fully custom review step:

```typescript
// custom-review.ts — runs in GitHub Actions
async function reviewPR(prDiff: string, prContext: string): Promise<void> {
  const client = new CopilotClient({ githubToken: process.env.COPILOT_TOKEN });
  await client.start();

  const prCommentTool = defineTool("post_review_comment", {
    description: "Post an inline review comment on the PR",
    parameters: z.object({
      path: z.string().describe("File path"),
      line: z.number().int().describe("Line number"),
      side: z.enum(["LEFT", "RIGHT"]).default("RIGHT"),
      body: z.string().describe("Comment body (markdown)"),
    }),
    handler: async ({ path, line, side, body }) => {
      await octokit.pulls.createReviewComment({
        owner, repo, pull_number,
        path, line, side, body,
        commit_id: headSha,
      });
      return "Comment posted";
    },
  });

  const session = await client.createSession({
    model: "claude-sonnet-4-6",
    reasoningEffort: "high",
    systemMessage: {
      content: `You are a senior code reviewer. Post inline comments using the post_review_comment tool.
      Focus on: correctness, security, performance, and maintainability.
      Maximum 10 comments. Only flag issues that matter.`
    },
    tools: [prCommentTool],
  });

  await session.sendAndWait({
    prompt: `Review this PR:\n\nContext:\n${prContext}\n\nDiff:\n${prDiff}`
  });

  await client.stop();
}
```

---

## 8. Agentic Memory

Copilot builds persistent cross-session knowledge about repositories. This is separate from Space context (which is manual) — memory is AI-generated from actual work the agent does.

### 8.1 How It Works

When the coding agent or agent mode completes a task, it extracts structured facts about the codebase and stores them as memories. On future tasks, it retrieves and validates relevant memories before using them.

```json
{
  "subject": "API version synchronization",
  "fact": "API version must match exactly between client SDK (src/client/sdk/constants.ts), server route handlers (server/routes/api.go), and the API reference docs (docs/api-reference.md).",
  "citations": [
    "src/client/sdk/constants.ts:12",
    "server/routes/api.go:8",
    "docs/api-reference.md:37"
  ],
  "reason": "When these get out of sync, integration tests fail with a version mismatch error that is non-obvious to debug."
}
```

**Validation before use:** Before applying a memory, the agent verifies the cited code locations still exist and match the stored fact. If the code has changed and contradicts the memory, a corrected memory is stored. This prevents stale memories from causing wrong suggestions — a key design differentiator.

### 8.2 Memory Properties

| Property | Details |
|---|---|
| Scope | Per-repository only. No cross-repo, no cross-org. |
| Who creates | Any contributor with write access, when Copilot Memory is enabled for their account |
| Who reads | Any Copilot user with read access to the repo |
| Cross-surface | Memories shared between coding agent, code review, CLI, IDE for the same repo |
| Expiry | Auto-deleted after 28 days unless refreshed by re-validation during another task |
| Management | Repository Settings → Copilot → Memory (view, delete individual memories) |

### 8.3 CLI Cross-Session Memory (Experimental, v0.0.412)

As of v0.0.412 (Feb 19, 2026), the Copilot CLI has experimental memory of its own previous sessions. You can ask:

```bash
copilot -p "What files did we edit in the last session?"
copilot -p "Remind me what issues we found when reviewing the auth module last week"
```

This is distinct from repository-level agentic memory — it's a personal CLI work log. Implementation details are not publicly documented.

---

## 9. Spaces (Persistent Context Containers)

Spaces replaced Knowledge Bases in November 2025. They are collaborative containers of persistent context that Copilot can reference across all interactions.

### 9.1 What Goes in a Space

- GitHub repositories (the Space indexes the full codebase)
- Individual GitHub issues and discussions
- Documentation files (markdown, PDF)
- External URLs (Copilot fetches and indexes the content)
- Other Spaces (composable)

### 9.2 Using Spaces

```bash
# CLI: activate a Space for the current session
copilot /space my-platform-docs

# Now all questions are answered with Space context:
copilot -p "What is our API rate limiting policy?"
# → Uses Space context to answer from internal docs
```

**In GitHub.com:** Chat → "Add to Space" button from any page. The Space becomes a persistent AI workspace you can share with teammates.

**VS Code:** Space selector in the Chat panel. Available as `@space` context provider.

### 9.3 Sharing

- **Private:** Only visible to you
- **Team:** Shared with specific GitHub users or teams
- **Public:** Anyone can use (for open source documentation, public APIs, etc.)

Shared Spaces let team members get consistent, context-aware answers without each setting up their own context.

### 9.4 Comparison to Factory Memory

Factory's memory is AI-generated automatically from task execution and is indefinite. Copilot Spaces are manually curated but richer in what they can contain (full repos, docs, external URLs). Agentic memory (§8) is the auto-generated equivalent on the Copilot side — but Spaces give you deliberate, curated context that you control.

---

## 10. MCP and Extensibility

### 10.1 MCP Support by Surface

| Surface | Transport | Config location | Notes |
|---|---|---|---|
| CLI (local) | stdio + HTTP | `~/.copilot/mcp-config.json` | `/mcp add <url>` to add interactively |
| SDK (local) | stdio + HTTP | `mcpServers` in `createSession()` | Or inherits from CLI config |
| VS Code / IDEs | stdio + HTTP | `.vscode/mcp.json` or IDE settings | Also reads CLI config |
| Custom agents | stdio + HTTP | `mcp-servers:` in `.agent.md` | Per-agent server list |
| Coding Agent (cloud) | HTTP only (no OAuth) | Repository Settings JSON | stdio via `local` type runs on Actions runner |

**Universal constraint:** Local stdio MCP servers only work in local execution contexts (CLI, IDE, SDK on your machine). Cloud execution (coding agent, Agentic Workflows) requires HTTP-accessible endpoints.

### 10.2 CLI MCP Configuration

```json
// ~/.copilot/mcp-config.json
{
  "mcpServers": {
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "internal-search": {
      "type": "stdio",
      "command": "node",
      "args": ["./tools/search-mcp-server.js"]
    },
    "remote-service": {
      "type": "http",
      "url": "https://mcp.your-service.com/v1",
      "headers": {
        "Authorization": "Bearer ${SERVICE_TOKEN}"
      }
    }
  }
}
```

The Copilot CLI ships with the GitHub MCP server pre-configured — you have repos, issues, PRs, commits, workflow runs, and code search available out of the box. You extend, not replace.

**Interactive management:**
```bash
copilot /mcp list           # list loaded servers and their tools
copilot /mcp add <url>      # add an HTTP MCP server to the session
```

### 10.3 SDK MCP Configuration

```typescript
const session = await client.createSession({
  mcpServers: {
    "quality-gate": {
      type: "stdio",
      command: "node",
      args: ["./tools/quality-mcp-server.js"],
      env: { GITHUB_TOKEN: process.env.GITHUB_TOKEN },
    },
    "remote-db": {
      type: "http",
      url: "https://mcp.internal.corp/database",
      headers: { Authorization: `Bearer ${process.env.DB_MCP_TOKEN}` },
    },
  },
});
```

MCP tools appear alongside `defineTool()` tools in the agent's tool set. The model treats them identically — they're just tools it can call.

### 10.4 Org-Level MCP Registry (Enterprise Governance)

Enterprise admins can configure an org-wide MCP registry — a curated list of approved servers that controls what developers can use.

**Configuration:** Settings → AI controls → MCP → Registry URL

**Two enforcement modes:**
- `Allow all`: Registry appears as recommendations; developers can use any MCP server
- `Registry only`: Only servers listed in the registry are permitted; all others blocked at runtime

**Registry format** (v0.1 spec, serve via any HTTPS endpoint):
```
GET /v0.1/servers               → list all servers
GET /v0.1/servers/{name}/versions/latest   → latest version metadata
GET /v0.1/servers/{name}/versions/{ver}    → specific version
```

**Azure API Center** is the reference implementation (free tier available). Base URL format:
```
https://{name}.data.{location}.azure-apicenter.ms/workspaces/default
```

**Static hosting:** Serve valid JSON from GitHub Pages, S3, or any HTTPS endpoint.

**Known enforcement gap (historical):** As of late 2025, local server enforcement validated server IDs but not command paths or environment variables. This was tightened; currently remote servers are validated against both server name and install URL.

---

## 11. Copilot Extensions

Copilot Extensions are deeper integrations than custom agents — they are GitHub Apps that inject custom functionality across all Copilot surfaces, not just the CLI or a single session.

### 11.1 What Extensions Do

- Respond to `@extension-name` mentions in Copilot Chat (VS Code, GitHub.com, Mobile)
- Access Copilot conversation context
- Call out to third-party APIs
- Return structured responses that render in the chat UI

### 11.2 Available Extensions (Feb 2026)

Partner extensions available from the GitHub Marketplace:
- **Datadog**: Query metrics, logs, and traces
- **Sentry**: Investigate and triage errors  
- **LaunchDarkly**: Manage feature flags
- **Octopus Deploy**: Trigger and monitor deployments
- **Docker**: Container and image management
- **MongoDB**: Database operations
- **Stripe**: Payment API integration
- **PagerDuty**: Incident management
- **JFrog**: Artifact management and security scanning

### 11.3 Building a Copilot Extension

Extensions are GitHub Apps that implement the Copilot Extension API:

```typescript
// extension-server.ts — Koa/Express app that responds to Copilot
import { CopilotExtension } from "@octokit/copilot-extensions";

const extension = new CopilotExtension({
  handler: async (context) => {
    const { messages, copilotReferences } = context;
    const lastMessage = messages.at(-1);

    // Use Copilot's attached context (files, symbols, etc.)
    const fileContext = copilotReferences.filter(r => r.type === "file");

    // Call your service
    const serviceData = await myService.query(lastMessage.content);

    // Return response with optional references
    return {
      content: `Based on your code, here's what I found: ${serviceData.summary}`,
      references: [
        { type: "external", url: serviceData.link, title: "Full report" }
      ],
    };
  }
});

app.post("/copilot", extension.middleware());
```

Extensions are distinct from custom agents — agents are static markdown files, while extensions are live services that respond to any query mentioning them.

---

## 12. Agent HQ and Third-Party Agents

### 12.1 What Agent HQ Is

Agent HQ (announced Oct 2025, Claude + Codex launched Feb 4, 2026) is GitHub's multi-agent orchestration layer. It provides unified management for assigning, monitoring, and switching between AI agents across Copilot, Claude, and OpenAI Codex.

**Access:** Copilot Pro+ ($39/month) or Copilot Enterprise. Each agent session consumes one premium request.

**Agents available (Feb 2026):**
- GitHub Copilot (native)
- Claude by Anthropic (public preview for Pro+/Enterprise)
- OpenAI Codex (public preview for Pro+/Enterprise)

### 12.2 Surfaces

- **github.com/copilot/agents** — Mission Control: view all active agent tasks, their status, and results across all agents
- **Issue assignment UI** — Agent picker dropdown when setting assignee
- **PR comment** — `@claude`, `@codex`, `@copilot` mentions route to the appropriate agent
- **VS Code** — Agent panel in sidebar, "Delegate to..." button in Chat view
- **GitHub Mobile** — Agent picker in issue assignment

### 12.3 Multi-Agent Comparison Runs

Agent HQ supports assigning the same issue to multiple agents simultaneously. Each produces an independent implementation on a separate `copilot/`, `claude/`, or `codex/` branch. Teams use this to compare approaches before choosing one to merge.

This is an end-user workflow feature. For programmatic use, you'd trigger it via the issue API with multiple assignee operations — there's no dedicated multi-agent comparison API.

### 12.4 What Agent HQ Is Not

Agent HQ is not a replacement for the SDK or CLI. It operates at the GitHub.com user interface layer — it's for developers delegating tasks from issues and PRs. Your SDK-based tooling operates below this layer, driving the agent programmatically without going through GitHub's UI.

---

## 13. GitHub Agentic Workflows (Technical Preview, Feb 2026)

A new abstraction layer on top of GitHub Actions that lets you write automation in natural language Markdown instead of YAML. The `gh aw` CLI compiles Markdown to standard GitHub Actions workflows.

### 13.1 Workflow Format

```markdown
<!-- .github/workflows/daily-triage.md -->
# Daily Issue Triage

**Trigger**: Every day at 9am UTC

**Goal**: For each new issue opened in the last 24 hours:
- Analyze the content and classify it (bug, feature request, question, documentation)
- Add the appropriate label if it exists in the repository
- Write a triage comment explaining the classification and suggesting next steps
- If it's a critical bug report with reproduction steps, assign it to the oncall team

**Constraints**:
- Read-only access to issues (do not close, delete, or reassign)
- Only add labels that already exist in the repository — do not create new labels
- Do not assign issues unless they are clearly critical (affecting production) and have reproduction steps
- Keep comments factual and professional; do not speculate on timelines
```

```bash
gh extension install github/gh-aw

# Compile to Actions YAML (preview what it generates)
gh aw compile .github/workflows/daily-triage.md

# Run manually to test
gh aw run daily-triage

# List all agentic workflows
gh aw list
```

### 13.2 Characteristics

- Compiled to standard GitHub Actions; no new runtime, no new agent infrastructure
- Default: read-only permissions. Write operations require explicit "safe outputs" (predefined, human-reviewed operations like labeling and commenting)
- Execution engine choices: Copilot CLI (default), Claude Code, OpenAI Codex
- GitHub MCP server always available (gives deep GitHub context)
- Open source (MIT license): `github/gh-aw`
- Works with the model picker — you can specify which model the workflow uses

### 13.3 When to Use Agentic Workflows vs. SDK

| Scenario | Use |
|---|---|
| Repeating repository maintenance (triage, labeling, weekly reports) | Agentic Workflows |
| Custom application with agent embedded | SDK |
| CI/CD with structured output requirements | SDK or CLI + scripting |
| Event-driven automation on GitHub events | Agentic Workflows |
| Multi-turn interactive tool | SDK |
| Simple PR review bot | Agentic Workflows |

---

## 14. GitHub Actions and CI/CD Integration

### 14.1 CLI in Actions (Simple Cases)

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
          COPILOT_GITHUB_TOKEN: ${{ secrets.COPILOT_TOKEN }}  # PAT or App token — NOT GITHUB_TOKEN
        run: |
          copilot -p "Review the changes in this PR for security vulnerabilities.
          For each finding, include: file path, line number, severity, and remediation." \
            --allow-all-tools \
            --autopilot

      - name: Post to step summary
        if: always()
        run: |
          echo "## Copilot Review Complete" >> $GITHUB_STEP_SUMMARY
```

**Auth requirement:** `COPILOT_GITHUB_TOKEN` must be a PAT or GitHub App installation token with Copilot access. `GITHUB_TOKEN` (the Actions bot token) does not have Copilot entitlements.

### 14.2 SDK in Actions (Structured Output)

```typescript
// ci-analysis.ts — compile with tsc, run in Actions
import { CopilotClient, defineTool } from "@github/copilot-sdk";
import { z } from "zod";
import fs from "fs";

interface Finding {
  severity: "critical" | "high" | "medium" | "low";
  file: string;
  line: number;
  message: string;
  suggestion: string;
}

async function main() {
  const diff = fs.readFileSync("pr.diff", "utf-8");

  const client = new CopilotClient({
    githubToken: process.env.COPILOT_TOKEN!,
  });
  await client.start();

  const session = await client.createSession({
    model: "gpt-5.2",
    reasoningEffort: "high",
    systemMessage: {
      content: `You are a code reviewer. Respond ONLY with a JSON object:
{
  "findings": [{ "severity": "critical"|"high"|"medium"|"low", "file": "path/to/file.ts", "line": 42, "message": "Issue description", "suggestion": "How to fix it" }],
  "approved": true|false,
  "summary": "One-paragraph summary"
}
No markdown, no prose, just the JSON object.`
    },
  });

  let rawResult = "";
  session.on("assistant.message_delta", (e) => { rawResult += e.data.deltaContent; });
  await session.sendAndWait({ prompt: `Review this diff:\n\n${diff}` });

  await session.destroy();
  await client.stop();

  const result = JSON.parse(rawResult) as { findings: Finding[]; approved: boolean; summary: string };

  // Write to step summary
  const summary = [
    `## Code Review Results`,
    `**Decision:** ${result.approved ? "✅ Approved" : "❌ Changes requested"}`,
    `\n${result.summary}`,
    `\n### Findings (${result.findings.length})`,
    ...result.findings.map(f =>
      `- **[${f.severity.toUpperCase()}]** \`${f.file}:${f.line}\` — ${f.message}\n  → ${f.suggestion}`
    ),
  ].join("\n");

  fs.appendFileSync(process.env.GITHUB_STEP_SUMMARY!, summary);

  // Set output for downstream steps
  fs.appendFileSync(process.env.GITHUB_OUTPUT!, `approved=${result.approved}\n`);
  fs.appendFileSync(process.env.GITHUB_OUTPUT!, `finding_count=${result.findings.length}\n`);

  // Exit non-zero if critical findings
  const hasCritical = result.findings.some(f => f.severity === "critical");
  process.exit(hasCritical ? 1 : 0);
}

main().catch(err => { console.error(err); process.exit(1); });
```

### 14.3 The GITHUB_TOKEN Anti-Recursion Problem

GitHub Actions bot comments using `GITHUB_TOKEN` do not trigger other workflows. This is by design (anti-recursion). Copilot faces the same constraint when posting PR comments.

**Workarounds:**

```yaml
# Option A: Use PAT or App installation token
- name: Post comment that triggers automation
  env:
    GH_TOKEN: ${{ secrets.APP_INSTALLATION_TOKEN }}  # NOT GITHUB_TOKEN
  run: |
    gh pr comment ${{ github.event.number }} --body "Analysis complete: see summary"

# Option B: Trigger downstream workflow via repository_dispatch
- name: Trigger downstream workflow
  run: |
    gh api repos/${{ github.repository }}/dispatches \
      --field event_type=copilot-review-complete \
      --field client_payload='{"pr": "${{ github.event.number }}", "approved": "${{ steps.review.outputs.approved }}"}'
  env:
    GH_TOKEN: ${{ secrets.APP_INSTALLATION_TOKEN }}
```

### 14.4 Multi-Step CI Workflow with Context Carrying

The SDK keeps session state in-process. For multi-step CI workflows that need context from prior steps, keep the client alive or pass context as text:

```typescript
// Multi-step: analyze → fix → verify (single process)
const client = new CopilotClient({ githubToken: process.env.COPILOT_TOKEN });
await client.start();

const session = await client.createSession({
  model: "claude-sonnet-4-6",
  infiniteSessions: { enabled: true },
});

// Step 1: Analyze
await session.sendAndWait({ prompt: "Analyze this codebase for security issues" });

// Step 2: Fix (session retains context from step 1)
await session.sendAndWait({
  prompt: "Now fix the high-severity issues you identified. Commit each fix separately."
});

// Step 3: Verify (session retains all prior context)
const verification = await session.sendAndWait({
  prompt: "Run the tests to verify your fixes didn't break anything. Report results."
});

await client.stop();
```

**Between separate process invocations:** There is no session ID to pass (unlike Factory's `--session-id`). Write intermediate results to JSON files and inject them as context in the next invocation:

```typescript
// Step 1 output → JSON file
fs.writeFileSync("analysis-result.json", JSON.stringify({ findings, summary }));

// Step 2 reads it and incorporates as context
const analysis = JSON.parse(fs.readFileSync("analysis-result.json", "utf-8"));
await session.sendAndWait({
  prompt: `Here are the security findings from the previous analysis step:\n${JSON.stringify(analysis)}\n\nNow fix the high-severity issues.`
});
```

---

## 15. GitHub.com Native Surfaces

These are managed surfaces — you interact with them through GitHub's web UI, not programmatically.

| Surface | What it does | Where |
|---|---|---|
| PR Summary | Auto-generated PR description above the Files Changed tab | Any PR with Copilot enabled |
| Issue Chat | Chat with Copilot about any issue in-context | Issue page sidebar |
| PR Chat | Ask Copilot about a PR's changes | PR page sidebar |
| Spaces | Persistent context containers; share with teams | github.com/copilot/spaces |
| Mission Control | `github.com/copilot/agents` — all agent tasks, status, results | github.com |
| Code view | "Add to Space" button; highlight code to explain or refactor | Repository code browser |

There are no programmatic APIs to drive these surfaces. If you need programmatic equivalents, use the CLI or SDK.

---

## 16. Messaging Platforms

### 16.1 Slack and Teams

GitHub Copilot integrates with Slack and Microsoft Teams via their respective GitHub apps.

**What it supports:**
- Assign issues to Copilot from a Slack message: tag `@github copilot assign`
- The coding agent takes over; a PR link is returned to the thread
- No streaming back to Slack — the thread gets a link, not a live response

**What it doesn't support:**
- Interactive back-and-forth conversations (no streaming responses to threads)
- Direct agent task completion with results in the thread
- Custom tool access from Slack context

Copilot's Slack integration is a delegation surface — you trigger the cloud coding agent from Slack, and it does its work asynchronously on GitHub. Results come back as a PR link.

### 16.2 GitHub Mobile

The GitHub Mobile app (iOS and Android) supports:
- Assigning issues to Copilot (coding agent trigger)
- Viewing agent task status in Mission Control
- Reviewing and commenting on coding agent PRs
- `@copilot` mentions in PR comments on mobile

---

## 17. File-Based Instructions: Complete Hierarchy

Copilot reads instructions from multiple locations and merges them. Priority order (highest to lowest):

```
1. Session-level (SDK: systemMessage, defineTool registrations)
2. Custom agent profile (YAML frontmatter + Markdown body in .agent.md)
3. .github/copilot-instructions.md (repo-level, applies to ALL surfaces)
4. Settings → Copilot → Custom instructions (text field in repo settings)
5. ~/.copilot/instructions/*.instructions.md (user-level, CLI only, v0.0.412+)
6. Org-level agents in {org}/.github-private repo
```

### 17.1 copilot-instructions.md

The primary repo-level instruction file. Applied to coding agent, IDE agent mode, code review, and Copilot Chat. Use it for:
- Stack and dependency descriptions
- Build, test, and deploy commands
- Coding conventions
- PR and commit message guidelines
- Definition of done

### 17.2 User-Level Instructions (CLI, v0.0.412+)

```bash
# ~/.copilot/instructions/style-preferences.instructions.md
---
apply: always
---

# My Style Preferences
- Prefer explicit return types in TypeScript
- No magic numbers — extract to named constants
- Functional style when possible; avoid mutation
```

These apply to all CLI sessions regardless of repo. Use for personal preferences that span projects.

### 17.3 Instruction Conflicts

When instructions conflict (org-level says one thing, repo-level says another), lower scope wins. The SDK's `systemMessage` always takes highest priority — use it when you need to override everything for a specific session.

---

## 18. Authentication, Plans, and Authorization

### 18.1 Auth by Context

| Context | Token to use | Notes |
|---|---|---|
| Developer CLI (local) | `gh auth login` session | OAuth flow via browser or device code |
| SDK in CI/CD | `COPILOT_GITHUB_TOKEN` = PAT or App installation token | `GITHUB_TOKEN` doesn't have Copilot entitlements |
| SDK in server app | App installation token | Rotate via GitHub App webhook |
| BYOK (custom provider) | Provider API key (OpenAI / Azure / Anthropic) | No GitHub token needed for model calls |

### 18.2 Plans and Feature Availability

| Feature | Free | Pro ($10) | Pro+ ($39) | Business | Enterprise |
|---|---|---|---|---|---|
| Copilot Chat (IDE, web) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Code completions | ✅ | ✅ | ✅ | ✅ | ✅ |
| Agent mode (IDE) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Copilot CLI | ✅ | ✅ | ✅ | ✅ | ✅ |
| Copilot SDK | ✅ | ✅ | ✅ | ✅ | ✅ |
| Coding agent | Limited | ✅ | ✅ | ✅ | ✅ |
| Code review | — | ✅ | ✅ | ✅ | ✅ |
| Agentic memory | — | ✅ | ✅ | ✅ | ✅ |
| Agent HQ (Claude, Codex) | — | — | ✅ | — | ✅ |
| Fleet mode | — | ✅ | ✅ | ✅ | ✅ |
| Model picker | ✅ | ✅ | ✅ | ✅ | ✅ |
| Org MCP registry | — | — | — | ✅ | ✅ |
| SSO/SAML | — | — | — | ✅ | ✅ |
| Policy controls | — | — | — | ✅ | ✅ |
| Audit logs | — | — | — | — | ✅ |

### 18.3 Token Scopes

**PAT (classic):** `repo`, `read:org`, `read:user` — plus `copilot` scope if using Copilot Business/Enterprise.

**PAT (fine-grained):** Repository access + "Copilot" permission set.

**GitHub App installation token:** Scoped to the repos the App is installed on; inherits whatever permissions the App requests.

---

## 19. Known Limitations and Empirical Gotchas

### 19.1 No Structured CLI Output

`copilot -p "..."` writes text to stdout. There is no `--output-format json` equivalent. For parseable CI results, use the SDK (§2.14) or parse text output heuristically.

### 19.2 No Cross-Invocation Session Continuity

The SDK's session state lives in the running process. There is no equivalent to Factory's `--session-id <uuid>` for resuming a session in a new process invocation. Multi-step CI workflows must either keep the SDK client alive (single long-running step) or pass context as text artifacts between steps.

### 19.3 Coding Agent Not Triggerable from CI

The cloud coding agent (the managed, async VM-based agent) cannot be triggered via API from a GitHub Actions step. There is no REST/GraphQL API that fires the agent and returns a result. For headless CI use, run the CLI or SDK locally on the runner — that runs the agent locally, not in GitHub's cloud environment.

### 19.4 No Per-Agent Autonomy

Custom agents (`.agent.md`) cannot specify an autonomy level in their YAML frontmatter. You control tool permissions at the session/invocation level (`--allow-tool`, `--deny-tool`, `--allow-all-tools` in the CLI; `tools` restriction in the agent file). There is no "safe by default" encoding in the agent file itself.

### 19.5 No Reasoning Effort in CLI

`reasoningEffort` is a session option in the SDK only. It is not available as a CLI `-p` flag. If you need to control reasoning depth from a shell script, you must wrap the SDK in a TypeScript/Python script.

### 19.6 MCP No OAuth in Coding Agent

The cloud coding agent's MCP support does not handle OAuth for remote servers. You must use API key / bearer token auth for all remote MCP servers connected to the coding agent. If your service uses OAuth, you need a token proxy.

### 19.7 Technical Preview Instability

The CLI (`@github/copilot`) was at v0.0.412 as of Feb 19, 2026, with daily releases. The SDK is also in technical preview. Both APIs change without notice. Pin exact versions in CI, and test version upgrades before deploying.

### 19.8 Re-Review Limitation

Once Copilot posts an initial PR review, there is no API to re-trigger the review after new commits are pushed. "Re-request review" requires a manual click in the GitHub UI. This breaks fully automated iterative review pipelines.

### 19.9 Firewall Doesn't Cover MCP

The coding agent's built-in firewall only applies to processes spawned via the Bash tool. MCP server network traffic bypasses it entirely. If you configure MCP servers in the coding agent, they can make arbitrary network calls regardless of your firewall rules.

---

## 20. Factory.AI Comparison Reference

*This section consolidates all Factory comparisons in one place for reference. The rest of the document describes Copilot on its own terms.*

| Capability | GitHub Copilot | Factory.AI | Notes |
|---|---|---|---|
| **Protocol (programmatic)** | SDK: JSON-RPC over stdio/TCP | `droid exec --input-format stream-jsonrpc` | Same underlying transport model |
| **One-shot CI output** | SDK → structured text; no JSON CLI flag | `droid exec --output-format json` → clean JSON | Factory has better native CI primitives |
| **Session continuity** | In-process SDK only; no ID passing | `--session-id <uuid>` across processes | Factory wins for multi-step pipelines |
| **Tool injection** | `defineTool()` in-process (SDK) + MCP | MCP servers (out-of-process) | Copilot in-process is tighter; MCP is more portable |
| **Autonomy model** | Per-tool flags; no tiers | `--auto low/medium/high` tiered | Factory more expressive |
| **Per-agent autonomy** | Not supported in `.agent.md` | `autonomy: low` in YAML frontmatter | Factory advantage |
| **Org MCP governance** | Registry + allowlist + enforcement | Per-developer Bridge config only | Copilot advantage for enterprise |
| **Repo instructions** | `.github/copilot-instructions.md` | `AGENTS.md` | Near parity; Copilot has no subdirectory scoping |
| **Custom agents** | `.github/agents/*.agent.md` | `.factory/droids/*.md` | Near parity; Factory has autonomy per agent |
| **Reusable capabilities** | Custom agents (full persona only) | Skills (discrete snippets, composable) | Factory has more granularity |
| **Agentic memory** | Repository-scoped, 28-day expiry, citation-validated | Org + user scoped, indefinite | Different scoping; neither strictly better |
| **Parallel agent tasks** | Fleet mode (`/fleet`) | Multi-agent orchestration (Delegator pattern) | Both support; different UX |
| **Slack integration** | Delegation only (link returned) | Interactive + streaming in thread | Factory richer |
| **CI/headless trigger** | CLI `-p` or SDK on runner; coding agent not API-triggerable | `droid exec` (direct, any context) | Factory has cleaner CI story |
| **BYOK** | SDK provider config (OpenAI/Azure/Anthropic) | `customModels` in settings (CLI gap partially fixed) | Copilot BYOK more polished |
| **Custom web UI** | SDK + SSE on your server | `droid exec --output-format stream-jsonrpc` | Both work; Copilot higher-level |
| **Extensions ecosystem** | Copilot Extensions (GitHub Apps) | Factory Bridge + MCP | Copilot richer extension marketplace |
| **Agent marketplace** | `github/awesome-copilot` + partner extensions | Community Droid templates | Copilot more mature |
| **Open source** | Copilot Chat VS Code extension (MIT) | No | Copilot advantage |
| **Enterprise compliance** | SOC2, ISO 27001, audit logs, SSO/SAML | SOC2, ISO 42001, SSO/SAML | Both enterprise-ready |

---

## 21. References

| Resource | URL |
|---|---|
| **SDK** | |
| `@github/copilot-sdk` npm | https://www.npmjs.com/package/@github/copilot-sdk |
| Copilot SDK GitHub repo | https://github.com/github/copilot-sdk |
| SDK getting started | https://github.com/github/copilot-sdk/blob/main/docs/getting-started.md |
| SDK InfoQ coverage | https://www.infoq.com/news/2026/02/github-copilot-sdk/ |
| **CLI** | |
| `@github/copilot` npm | https://www.npmjs.com/package/@github/copilot |
| About Copilot CLI | https://docs.github.com/copilot/concepts/agents/about-copilot-cli |
| Using Copilot CLI | https://docs.github.com/copilot/how-tos/use-copilot-agents/use-copilot-cli |
| CLI feature page | https://github.com/features/copilot/cli |
| CLI public repo (changelog) | https://github.com/github/copilot-cli |
| CLI flag reference (DeepWiki) | https://deepwiki.com/github/copilot-cli/5.6-command-line-flags-reference |
| Copilot Language Server npm | https://www.npmjs.com/package/@github/copilot-language-server |
| **Coding Agent** | |
| Coding agent concepts | https://docs.github.com/copilot/concepts/agents/coding-agent |
| Environment customization | https://docs.github.com/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-environment |
| Coding agent MCP | https://docs.github.com/copilot/how-tos/agents/copilot-coding-agent/extending-copilot-coding-agent-with-mcp |
| Firewall reference | https://docs.github.com/copilot/reference/copilot-allowlist-reference |
| Firewall customization | https://docs.github.com/copilot/customizing-copilot/customizing-or-disabling-the-firewall-for-copilot-coding-agent |
| **Custom Agents** | |
| About custom agents | https://docs.github.com/copilot/concepts/agents/coding-agent/about-custom-agents |
| Create custom agents | https://docs.github.com/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents |
| Custom agents configuration reference | https://docs.github.com/copilot/reference/custom-agents-configuration |
| Custom agents in VS Code | https://code.visualstudio.com/docs/copilot/customization/custom-agents |
| awesome-copilot community repo | https://github.com/github/awesome-copilot |
| **Memory** | |
| Agentic memory concepts | https://docs.github.com/copilot/concepts/agents/copilot-memory |
| Memory blog post | https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/ |
| Memory changelog | https://github.blog/changelog/2026-01-15-agentic-memory-for-github-copilot-is-in-public-preview/ |
| **MCP and Extensions** | |
| MCP registry configuration | https://docs.github.com/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-registry |
| MCP server access / allowlist | https://docs.github.com/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-server-access |
| MCP registry changelog | https://github.blog/changelog/2025-11-18-internal-mcp-registry-and-allowlist-controls-for-vs-code-stable-in-public-preview/ |
| **Code Review** | |
| About Copilot code review | https://docs.github.com/copilot/concepts/agents/code-review |
| **Agent HQ** | |
| Agent HQ announcement | https://github.blog/news-insights/company-news/welcome-home-agents/ |
| Claude + Codex on Agent HQ | https://github.blog/news-insights/company-news/pick-your-agent-use-claude-and-codex-on-agent-hq/ |
| Model picker for coding agent | https://github.blog/changelog/2026-02-19-model-picker-for-copilot-coding-agent-for-copilot-business-and-enterprise-users/ |
| **Agentic Workflows** | |
| Agentic Workflows changelog | https://github.blog/changelog/2026-02-13-github-agentic-workflows-are-now-in-technical-preview/ |
| Agentic Workflows blog | https://github.blog/ai-and-ml/automate-repository-tasks-with-github-agentic-workflows/ |
