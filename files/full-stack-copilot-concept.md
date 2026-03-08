# Full-Stack Copilot: Developer Productivity Through Surface Fluency

## The Shift in Mental Model

Most developers think of Copilot as a coding assistant — something that lives in the editor and helps you write code faster. That framing undersells what the platform has become.

Copilot is now a development environment with three distinct execution surfaces, each suited to a different kind of work, and — critically — each able to hand off to the others while preserving the context of what came before. A developer who understands this can stop thinking serially and start thinking in parallel streams, delegating work to the right surface at the right moment while keeping their own attention on what actually requires human judgment.

This document explores what that looks like in practice.

---

## The Three Surfaces

### Local Agent — Think and Explore

The local agent in VS Code is where you work interactively. It has full awareness of your editor context: open files, selections, test failures, diagnostics, extension tools, and stdio MCP servers. It's synchronous — your attention is engaged, and results come back in real time.

This is the right surface for work that isn't well-defined yet. Exploring an unfamiliar codebase, working through a design decision, debugging something subtle, asking questions whose answers will shape what needs to be done. The local agent is best when you need to be in the conversation, not watching it.

### Background Agent — Delegate Locally

The background agent is the Copilot CLI running on your local machine, managed by VS Code. It works in an isolated Git worktree — a separate folder with its own branch — so its changes never interfere with your active workspace. You can run multiple background agents simultaneously.

This is the right surface for work that is well-defined but doesn't need your active participation. You have a spec, you've already worked out the approach, and the task is execution rather than exploration. Let it run. Keep working.

The tradeoff versus the local agent is real: background agents can't see your editor context directly (failed tests, current selection, diagnostics) unless you explicitly include that information in the prompt. You get parallelism in exchange for losing live awareness.

### Cloud Agent — Delegate Remotely, Collaborate Through GitHub

The Copilot cloud coding agent runs on GitHub's infrastructure — an ephemeral Ubuntu environment powered by GitHub Actions. It opens a draft pull request, works autonomously, runs self-review and code scanning before the PR is ready, and notifies you when it's done. The output is a reviewable PR with full commit history and session logs.

This is the right surface when you want the output to be a pull request — when the task is substantial enough to warrant its own branch, review, and traceability. The cloud agent integrates into your team's normal review workflow: teammates can see the PR, comment on it, and the agent can iterate based on those comments.

---

## The Context Bridge: Why This Is Different

What distinguishes Copilot's multi-surface architecture from simply having multiple separate tools is that **session context travels with the work when you hand off**.

When you delegate from a local agent session to the background or cloud agent, the full conversation history goes with it. The agent receiving the handoff doesn't start cold from a prompt — it inherits everything you built up in the exploration phase: the decisions made, the constraints surfaced, the files identified, the approach agreed on.

This changes the value of the local agent phase. It isn't just planning before you go do the real work. It's building the context package that makes the next agent effective. A thorough local conversation before delegation is the difference between a cloud agent that produces exactly what you had in mind and one that produces a plausible but wrong interpretation of an underspecified prompt.

One honest caveat: for long sessions, Copilot's background context compaction (which kicks in around 80% of the context window) means that very early conversation turns may be summarized rather than preserved verbatim. Key decisions made late in the conversation — close to the delegation point — are more likely to travel intact. Being deliberate about restating critical constraints before delegating is good practice.

---

## What Parallel Development Actually Looks Like

The productivity gain isn't just "do things faster." It's a change in how work is structured across a development session.

Consider a developer working on a complex feature that touches multiple parts of a system — a new API endpoint, a client-side integration, updated tests, documentation changes.

**Traditional serial workflow:**
Design → implement endpoint → implement client → write tests → write docs. Each phase waits for the previous one. The developer's attention moves through the work linearly.

**Surface-aware parallel workflow:**

The developer opens a local agent session and works through the design — asking about the existing API patterns, surfacing the edge cases in the auth flow, settling on the response shape. That conversation produces a clear, grounded understanding of what needs to be built.

Rather than switching to implementation, the developer now has enough context to define multiple well-scoped tasks. They delegate the endpoint implementation to a background agent working in an isolated worktree. They delegate the test scaffolding to a second background agent. If the documentation update is substantial enough to warrant a PR on its own, they delegate that to the cloud agent.

Now three streams of work are running in parallel while the developer returns to the local agent for the client-side integration — the piece that requires active engagement because it touches shared state that's still in flux.

When the background agents finish, the worktree diffs are there to review and apply. When the cloud agent finishes, the PR is waiting. None of this blocked the developer's primary thread of work.

---

## The Delegation Discipline

The bottleneck in this model isn't Copilot's capacity — it's the quality of the context the developer builds before delegating.

A vague delegation prompt produces a vague result regardless of how capable the agent is. The developer who learns to use the local agent as a context-building phase — not just for exploration but as deliberate preparation for handoff — gets compounding returns from the rest of the system.

This creates a healthy discipline: don't delegate until the task is actually well-defined. The question "is this ready to hand off?" forces clarity about scope and approach that benefits the work independent of the tooling. Tasks that can't be clearly stated probably aren't ready to be implemented yet.

The local → background → cloud funnel is also a natural escalation path based on how much traceability and collaboration a task warrants. A quick isolated refactor might stay as a background agent worktree that gets applied directly. A substantial feature that the team needs to review and discuss goes to the cloud as a PR. The developer makes that call based on the nature of the work, not because the tooling forces them to choose upfront.

---

## Cross-Surface Session Continuity

Beyond the handoff pattern, the ability to move between surfaces mid-stream opens up recovery and iteration patterns that weren't previously possible.

A cloud agent session that goes sideways — or produces something that needs significant rework — can be continued in the CLI. The developer pulls the session locally, adds context about what needs to change, and either iterates locally or pushes it back to the cloud for another pass. The session state travels in both directions.

This also means the entry point doesn't determine the workflow. A task that starts as a GitHub issue assignment (the traditional Copilot coding agent trigger) can be pulled into the CLI to continue interactively. A task that starts in the CLI can be pushed to the cloud when the developer wants a PR rather than a local worktree. The surface is a choice at each step, not a commitment made at the beginning.

---

## Implications for Complex Solutions

For developers working on large systems — microservices, monorepos, multi-layer applications — the compounding effect is significant.

At any given moment, a developer can have the cloud agent working on a well-specced feature in service A, background agents handling test coverage and migration scripts for service B, and their own attention engaged with the local agent on the architectural question in service C that isn't ready to delegate yet. The cognitive overhead of tracking this is low because each stream has its own session, its own branch, and its own PR when it's done.

The meaningful constraint isn't agent capacity or premium request budgets — it's the developer's ability to produce well-scoped, context-rich delegations. That's a skill that improves with practice and pays dividends across every surface.

---

## The Bigger Frame

What's emerging is a development model where the developer's primary role shifts from writing code to directing work — defining problems clearly, building context collaboratively with the local agent, and routing well-defined tasks to the right execution surface. The code writing happens in parallel streams that the developer reviews, steers, and applies.

This isn't about removing the developer from the loop. It's about changing where in the loop they spend their attention. The judgment-intensive work — design, architecture, reviewing what the agent produced, deciding what to do next — remains human. The execution of well-understood tasks becomes something that runs alongside rather than blocking that judgment work.

Developers who adapt to this model will operate at a fundamentally different throughput than those treating Copilot as a faster way to type.
