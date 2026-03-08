# Full-Stack Copilot: Working Across Surfaces

## The Surface Follows the Work

Most developers have a default environment — the terminal or the IDE — and context-switch between them out of necessity rather than intention. You're in the terminal and you need to look at a file properly, so you open VS Code. You're in VS Code and you need to run something, so you open a terminal. The switch is friction, and it interrupts the flow of whatever you were doing.

Copilot changes the calculus here. Because sessions are portable between the CLI and VS Code — automatically, bidirectionally, with context intact — the surface becomes a choice you make based on what the work needs right now, not a commitment you're stuck with. You start where you're comfortable and move when moving makes sense.

This document is about those moments: when to shift, why, and how the cloud agent fits in throughout.

---

## The Surfaces Are Already Connected

The integration between the CLI and VS Code is automatic. When you start a Copilot CLI session in a terminal, VS Code detects it and surfaces it in the Chat view's sessions list. You don't configure anything. The session appears, shows status, and is there if you want to interact with it from the IDE.

Going the other direction is just as direct: right-click any background agent session in VS Code's Chat view and select "Resume Agent Session in Terminal." The session opens in a CLI instance with authentication already handled.

And because session state is stored on GitHub's servers, this works across machines too — not just across surfaces on the same machine. Start something in the terminal at your desk, pick it up in VS Code on your laptop. Same session, same context, wherever you authenticate.

The practical effect: you never have to choose a surface at the start of a task and live with that choice. The work is portable.

---

## Scenarios: When the Surface Should Change

### You're in the Terminal and the Codebase Gets Complex

You've been working in the CLI — exploring a problem, running a few tasks, building up context. At some point the work starts to require more than text. You want to navigate files with intent, see diagnostics inline, look at a diff properly, or step through what the agent changed before you decide what to do next.

The terminal is the right surface for a lot of things, but it's a poor surface for visual code comprehension. When the session reaches that point, open VS Code. Your session is already in the Chat view. You can continue the conversation there while navigating the codebase with the full IDE tooling around you — file explorer, source control, the ability to click into a file the agent touched and read it in context.

You haven't lost the session. You've just given it a better environment for the current phase of the work.

At any point in that IDE session, if the next task is well-defined and doesn't need your active attention, you delegate it to a background agent — or push it to the cloud with `/delegate` if it warrants a PR. The session that started in the terminal, migrated to VS Code for visual exploration, now has a cloud agent handling implementation while you stay in the IDE reviewing what's already been done.

---

### You're in VS Code and You Want to Move Fast

The IDE is a rich environment, and sometimes that richness gets in the way. You want to move fast, run things, string together a few quick tasks without the overhead of chat panels and sessions lists. You want to feel like you're driving.

Open a terminal, run `copilot`, and work. The CLI is lean by nature — prompt, response, action, next prompt. The built-in sub-agents (Explore, Task, Code Review) handle focused work without cluttering your main context. Multiple terminals give you parallel streams without the ceremony of managing sessions in a UI.

When you've produced something worth reviewing — a set of changes, a branch ready to look at properly — you go back to VS Code. The CLI session is already surfaced there. You review the diff in the IDE's source control view, apply worktree changes back to your main workspace, and decide what to push to the cloud for a PR.

The terminal was the right surface for the doing. The IDE is the right surface for the reviewing.

---

### You're Debugging Something Subtle

Debugging tends to start in the terminal — you're looking at logs, running the failing test repeatedly, narrowing down what's actually happening. The CLI is good here: you can use the Task sub-agent to run the test suite in the background while you talk through the problem in the main session, and Explore to probe the relevant code paths without consuming your primary context.

At some point in a hard debugging session, you hit the moment where you need to see the code and the conversation simultaneously — where the explanation only makes sense next to the file. That's the moment to shift to VS Code. Continue the session in the Chat view, with the relevant files open alongside it. The agent's suggestions land in your editor directly rather than as text you have to mentally map onto a file.

Once the fix is understood, you have options. Apply it locally in VS Code. Or if the fix touches enough of the system that it warrants review — maybe it has implications you want a second pass on before it merges — `& delegate` it to the cloud agent to implement cleanly on a separate branch, leaving your working tree untouched. You review the PR when it's ready rather than working in-place on something you're still not certain about.

---

### You're Mid-Session and About to Go Heads-Down

You've been in a collaborative back-and-forth — designing, exploring, settling on an approach. The design work is done. What remains is a body of implementation work that you've scoped clearly. You could stay in the terminal and do it yourself, or you could use what you just built.

This is the natural delegation point. The session contains everything — the decisions, the constraints, the approach. Rather than starting the implementation yourself, you delegate: `& implement the approach we just designed`. The cloud agent picks up the full session context and runs with it. You close the terminal or move to something else.

When the PR surfaces, you can pull the session back locally if you want to steer it — continue it in the CLI with `--resume`, make corrections interactively, push it back to the cloud for the final pass. Or you review it as a PR, leave comments, and let the cloud agent iterate. The review workflow is yours to choose.

---

### You're Working Across Multiple Concerns Simultaneously

Complex systems rarely present one problem at a time. While you're working on a feature in one part of the system, there's a failing test somewhere else, a migration script that needs writing, a documentation section that's out of date.

The terminal handles this naturally through multiple sessions: one primary session where your attention lives, others running tasks in parallel. But when those parallel tasks produce results that need review — changed files, test output, something that didn't go as expected — jumping to VS Code to inspect them is faster than navigating the filesystem in the terminal.

VS Code's sessions list shows all running CLI sessions and their status. You glance at what's done, open the worktree diff for anything that finished, apply what looks right, and send anything that needs further work either back to a terminal session or to the cloud. Then you return to the terminal for your primary work.

The IDE becomes a control panel for the parallel work that the terminal is running. The two surfaces are doing different things for the same developer at the same time.

---

## The Cloud Agent Is Always an Escape Valve

Across all of these scenarios, the cloud agent is available as an option whenever a task outgrows the surface you're on or the time you want to spend on it.

If you're in the terminal and a task turns out to be larger than expected — it needs more iteration, it'll block a terminal for longer than you want — `&` it to the cloud and keep going locally. If you're in VS Code and a task is ready to be a PR — well-defined, scoped, ready for team review — delegate it from the Chat view and archive the local session.

The cloud agent is also a quality gate in its own right: it runs self-review and code scanning before the PR opens, so the work that comes back has already been through a first-pass review. Delegating to the cloud isn't just offloading execution — it's getting a PR that arrives pre-reviewed.

---

## What This Looks Like End to End

A developer working on a complex system over the course of a day might move through surfaces several times without thinking about it as context-switching:

Start in the terminal, using the CLI to explore an unfamiliar module and think through an approach. Hit the point where the code needs to be read visually — shift to VS Code, continue the session in the Chat view with files open around it. Design phase complete: delegate the implementation to the cloud with full session context, cloud agent opens a draft PR. Back to the terminal for the next concern, running parallel sessions on two other tasks. Cloud agent finishes — check the PR in VS Code, leave a comment, cloud agent iterates. Apply a background agent's worktree changes to the main workspace. Close out the day with several PRs in review, each one the product of a context-rich handoff rather than a cold prompt.

None of the surface transitions required starting over. The context traveled. The work accumulated.

---

## The Principle Underneath

The terminal and the IDE are good at different things, and most developers already know intuitively when they want which one. What Copilot's cross-surface portability adds is the ability to act on that intuition without penalty — without losing the thread of what you were working on.

The mental model is simple: work on whatever surface fits the current moment, move when the moment changes, delegate to the cloud when the task is ready to run without you. The session holds the continuity. You just hold the judgment.
