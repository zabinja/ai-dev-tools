# Full-Stack Copilot: Terminal-Native Parallel Development

## For Developers Who Live in the Terminal

If your natural habitat is a tiled terminal multiplexer — tmux panes, iTerm splits, a handful of terminal windows arranged just so — Copilot's CLI has a development model built around how you already work. The mental model maps directly onto the habit of having multiple shells active and switching between them as context demands.

This isn't the VS Code story with a different coat of paint. The TUI is a first-class environment with its own parallelism model, its own sub-agent architecture, and a direct path to the cloud coding agent when you want work to run without occupying a terminal at all.

---

## The TUI as an Agentic Environment

The Copilot CLI is more than a chat interface. When you start a session, you have access to a built-in set of specialized agents that Copilot delegates to automatically — or that you can invoke explicitly — to handle work in parallel without consuming your main context window.

The built-in agents are:

**Explore** — fast codebase analysis. Ask questions about structure, patterns, dependencies, unfamiliar code. Explore runs as a subsidiary process so the analysis doesn't fill your main session context. When you want to understand something before you build something, Explore is the right tool.

**Task** — runs commands: builds, tests, scripts. If you want to know whether the test suite passes, or what the build output looks like, or whether a migration runs cleanly — Task handles that without making it your problem to watch.

**Plan** — implementation planning before execution. Use this when a task is complex enough that jumping straight to code is a mistake. Plan produces a structured approach that becomes the context for whatever comes next.

**Code Review** — high signal-to-noise change review, focused on surfacing genuine issues rather than noise. Run this before you delegate to the cloud agent, or before you commit, to catch things worth catching while you still own the session.

Copilot delegates to these agents automatically when it judges them appropriate, and multiple can run in parallel. You can also invoke them explicitly when you know what you need.

---

## Multiple Terminals as Multiple Agents

The TUI developer's instinct is to open another terminal when there's another thread of work. That instinct maps well here.

Each terminal running `copilot` is an independent agent session with its own context, its own working directory, its own task. There's no limit to how many you can run. The developer who would normally have four terminals open — one for the server, one for the test runner, one for git, one for everything else — can instead have four Copilot sessions running in parallel on different parts of a problem.

A realistic arrangement on a complex feature:

**Terminal 1 — Primary session.** This is where you're actively thinking. Designing the approach, exploring edge cases, talking through the architecture. Your main context window. The work that requires your attention.

**Terminal 2 — Parallel implementation.** A well-scoped task you defined from the primary session. Running `copilot -p` or an active TUI session working through the implementation while you stay in terminal 1.

**Terminal 3 — Test coverage.** Another well-scoped task. The test scaffolding for the module you finished earlier. Running independently.

**Terminal 4 — Exploration.** A read-only investigation into part of the codebase you're about to touch. No changes, just answers.

None of these block each other. None of them occupy your primary session's context. The developer's attention stays in terminal 1 on the work that isn't ready to delegate yet.

This is the same parallelism model described for VS Code background agents, but realized through a tool that terminal developers already use naturally: more terminals.

---

## The & Prefix and /delegate: Escaping the Terminal Entirely

When a task is substantial enough to warrant a pull request — when it's going to take a while, when teammates need to review it, when you want it off your machine entirely — you don't need to keep a terminal open for it.

Prefix your prompt with `&` or use `/delegate` and the work moves to the Copilot cloud coding agent. Your terminal is free immediately. The cloud agent spins up an ephemeral environment, opens a draft PR on a `copilot/`-prefixed branch, runs self-review and code scanning, and notifies you when it's ready for review.

The critical insight: what you delegate isn't just a prompt. It's your current session context. Everything you built up in the conversation before the `&` — the exploration, the decisions, the constraints, the approach — travels with the handoff. The cloud agent starts with the full picture rather than a one-liner.

This means the value of delegating is directly proportional to how much useful context the session contains before you invoke it. A developer who spends time in the TUI working through an approach before delegating gets a dramatically different result than one who opens a session and immediately types `& fix the auth module`.

---

## The Context-Building Phase

The built-in sub-agents extend this further. Before delegating a complex task to the cloud, a TUI developer can run Explore to map the relevant parts of the codebase, use Plan to structure the implementation approach, and then delegate — with the outputs of both feeding into the session context the cloud agent inherits.

The sequence looks like this in practice:

You start a session, ask Explore to map the auth module and surface the key dependencies. Explore runs as a sub-process; its findings come back into your context. You use that to shape a plan — maybe explicitly with `/plan`, maybe just by talking through the approach until it's clear. When the task is well-understood and well-scoped, you `&` it to the cloud.

That cloud agent session is executing against a rich context package: what the codebase looks like, what the approach is, what the constraints are, what the definition of done looks like. Not a cold start from a vague prompt.

---

## Context Window as a Shared Resource

One thing worth being deliberate about: in a long primary session, the context window fills up. Copilot handles this with background compaction — summarizing earlier turns to make room for new ones — but compaction has limits. Fine detail from early in the conversation may not survive intact.

The TUI developer's tool here is the sub-agent architecture itself. Tasks that would consume context — codebase exploration, test runs, implementation of a known subtask — can be offloaded to sub-agents or to separate terminal sessions rather than being done inline. This keeps the primary session's context window for what it's actually for: the thinking, the design decisions, the back-and-forth that requires continuity.

Think of the primary terminal as the place where judgment lives. Sub-agents, parallel sessions, and `&`-delegated cloud tasks are the machinery that executes against the conclusions of that judgment. The developer who keeps that distinction clear gets more out of both.

---

## Pulling Cloud Sessions Back Locally

The session portability runs in both directions. A cloud agent session that's been running can be pulled into the CLI with `/resume` — loading the session locally with its branch, logs, and context intact. If the cloud agent got partway through something and you want to take it a different direction, you continue it in the terminal rather than commenting on a PR and waiting.

From a local session you can push it back to the cloud again with `&` when you're done steering. The execution surface is a choice you make at each step, not a commitment made at the start.

This is particularly useful when a cloud agent produces something that's mostly right but needs a few corrections. Rather than leaving review comments and waiting for another cloud pass, you pull the session, make the corrections interactively, and either finish it locally or push it back.

---

## The Terminal Developer's Parallel Workflow

Put it all together and the picture is a developer with a handful of terminals, each running a different thread of work, with the primary terminal reserved for the thinking that hasn't been delegated yet.

Sub-agents handle exploration and analysis in the background without consuming primary context. Parallel sessions handle well-scoped implementation tasks without blocking each other. The `&` prefix handles the substantial work that warrants a PR and doesn't need to occupy any terminal at all.

The developer moves between terminals the way they always have — switching focus when something needs attention, letting other sessions run when it doesn't. The difference is that those sessions are now doing productive work rather than waiting for commands.

---

## What This Requires

The bottleneck is the same as in any Copilot surface: the quality of the context you build before delegating. The tooling is capable. The discipline is in knowing when a task is clear enough to hand off, and building the context package — through Explore, through Plan, through the primary session conversation — that makes the handoff effective.

Developers who already think in multiple terminal windows are a step ahead. The instinct to open another shell for another thread of work maps directly onto the parallel session model. The new skill is using the primary session deliberately as the place where context is built, rather than just another place where work gets done.

The terminal isn't just a command interface anymore. It's an orchestration surface.
