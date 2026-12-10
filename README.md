<p align="center">

![zignacode](assets/icon-128.png)

</p>

<h1 align="center">zignacode</h1>

<p align="center">
  <b>Turn one agent into a team.</b><br/>No wall of panes to babysit.
</p>

<p align="center">
  You just ask your commander agent. The work splits across sub-agents, each in its own git worktree, and you follow it all on one live dashboard. The commander manages it for you.
</p>

<p align="center">
  English | <a href="README.ja.md">日本語</a>
</p>

https://github.com/user-attachments/assets/a2fa951c-0baa-458c-9c51-6a08e33a8c72

> **Beta.** zignacode is in early beta and Windows-only for now. Things may change or break between releases.

zignacode turns one commander agent (Claude Code, Codex, OpenCode, …) into a team. You describe the work in a plan; zignacode dispatches sub-agents in parallel, each in an isolated git worktree, verifies their results, and merges them back.

- **Parallel only when it pays off** — zignacode does not fan out for the sake of it. You choose how eagerly it delegates and who writes the code; small changes stay with the commander, and splitting that would not save time is flagged before anything starts. See [Parallel only when it pays off](#parallel-only-when-it-pays-off).
- **Real parallelism, zero collisions** — every sub-agent gets its own worktree and branch. No file-write conflicts, no build locks, no half-finished edits in your working copy.
- **Plan → dispatch → verify → merge** — tasks run as a dependency graph. A step with a `[verify: …]` command is merged only after the command passes; a reviewer step starts only after the steps it depends on are merged.
- **Live dashboard** — a DAG view and per-agent cards show who is working, waiting, blocked, or done, with diffs one click away.
- **Your tools, untouched** — zignacode does not write hooks, MCP servers, or settings into your global tool configuration (`~/.claude.json`, `~/.codex/`, …). Integration is attached only to agents launched from inside zignacode. The one exception is *Settings → Basic → Desktop apps*: only when you press **Connect** does zignacode run the tool's own command (`claude mcp add`, `codex mcp add`, `agy mcp add`) to register its MCP server, and **Disconnect** removes it.
- **Terminals that survive** — close the window and your terminals (and the agents running in them) keep going. Reopen and you are back where you left off. If a restart stops them, you can choose to resume the Claude Code conversation the next time you start (other tools, once the tool supports it).
- **Bring your own agents** — works with the agent CLIs you already use, signed in the way you already sign in to them.
- **Dispatch from your desktop app** — connect the Claude Code, Codex or Antigravity desktop app over MCP, and start and follow sub-agents from a normal conversation there.
- **Worktrees, branches and Git in one window** — add, open and delete your own worktrees from the folder list, and stage, commit, pull and push from the Git panel in the Changes pane.
- **A fast native window** — from 0.5.0 the desktop app is built in Rust and opens much sooner than before.
## Parallel only when it pays off

Running more agents is not the same as getting done sooner. Every sub-agent costs start-up time, tokens, and a merge — so zignacode lets you decide how much to delegate, and pushes back when splitting does not help.

**In every mode, work that depends on other work, or that touches the same files, never runs in parallel.** Only steps that are independent in the plan run side by side.

- **Delegation mode** — how much to delegate and who decides on parallelism:
  - `off` — no sub-agents; the commander works alone.
  - `opportunistic` (let zignacode decide) — if running the plan in parallel would not save enough time to pay for starting the agents, zignacode runs its steps one at a time instead.
  - `orchestration` (follow the plan) — the plan's independent steps run in parallel as written, even when zignacode thinks it is not worth it (you still get the warning).
- **Task size** — work is split so that each sub-agent can finish well within its time budget, not to hit a target number of agents. There is no cap on the number of tasks; how many run at once is set by `maxWorkers`.
- **Who writes the code** — one number decides it. With delegation on, a change of up to *N* lines (30 by default, configurable; 0 means "always delegate") is written by the commander itself, and anything bigger goes to a sub-agent. With delegation `off`, the commander always writes it.
- **Auto-merge** — turn it on or off in the settings. When it is on, a step whose `[verify: …]` command passes is merged back automatically; when it is off, you merge each one yourself.
- **Plan check** — before dispatch, zignacode estimates how much time the parallel split would save. If it is less than the cost of starting the agents, it warns you (and, in `opportunistic`, runs the steps one at a time).
- **Overlap guard** — steps that touch the same files are queued one after another automatically, so parallel agents never fight over a file.
- **Dependencies** — a step marked `[after: N]` waits until the steps it depends on are done.

## Requirements

- **Windows 10 / 11 (x64)**. macOS and Linux are not supported yet.
- **git**
- **At least one agent CLI for the commander**, installed and signed in:
  - [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
  - [Codex CLI](https://github.com/openai/codex)
  - [OpenCode](https://opencode.ai)
  - [pi](https://github.com/earendil-works/pi)
  - [oh-my-pi (omp)](https://github.com/can1357/oh-my-pi)
  - [Antigravity CLI (agy)](https://antigravity.google)
- For sub-agents, you can set up pi with your API key from Settings → **Connect**.

### About each tool's terms

- **agy**: Note: Google's terms do not allow running agy on a consumer plan automatically from other applications. zignacode does not use agy for workers. Use agy as the commander, operated by you directly.
- **OpenCode**: OpenCode's free models can only be used in OpenCode itself, so zignacode does not list them for pi, omp or other tools. Before using OpenCode for workers, please review [OpenCode's terms](https://opencode.ai/legal/terms-of-service) yourself.
- Please review the terms of the tools you use for subagents and of the services they use (API keys, subscriptions) yourself.

## Install

1. Download `Zignacode_x.y.z_x64-setup.exe` from the [latest release](../../releases/latest).
2. Run it. The beta installer is **not code-signed yet**, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**.
3. Start **Zignacode** from the Start menu.

## First five minutes

1. Click **＋** in the left pane and pick a git repository (any drive). System folders such as `C:\Windows`, Program Files, ProgramData, AppData, drive roots and your home folder are refused on purpose.
2. **Set up parallel work first.** Open the settings from the **⚙** at the left end of the status bar:
   - **Delegation** — choose `opportunistic` (let zignacode decide) or `orchestration` (follow the plan). With `off`, no sub-agents run (the default is `opportunistic`).
   - **Tools** — zignacode checks which agent CLIs are installed and signed in (Claude Code, Codex, OpenCode, pi, omp, Antigravity CLI) and lists the models each one offers.
   - **Connect** — if you only have Claude Code or Codex, add pi and an OpenCode Go or OpenRouter key here, and test it.
   - **Roles** — sub-agents work in five roles. Assign a tool and a model to each:
     - `coder` — implementation, UI work, refactoring
     - `researcher` — code exploration, dependency checks, spec lookups
     - `reviewer` — diff audits, bug finding, minimal fix suggestions
     - `tasker` — writing tests in bulk, fixing type errors, routine work
     - `architect` — design direction, trade-offs, deep reasoning
   - You can give sub-agents a fast, low-cost model (for example a DeepSeek model, if your tool offers one) and keep a stronger model for the commander.
3. In the center terminal, start your commander agent — e.g. `claude` or `codex`.
4. Ask it for something that splits into independent pieces, for example:
   *"Plan and dispatch this with zignacode: add input validation to the signup form, and in parallel write tests for the date utils. Review both when they're done."*
5. Watch the right-hand dashboard: sub-agents start side by side, each in its own worktree. Verified steps merge back automatically (auto-merge is on by default); the reviewer runs after them.
6. Open any card to read the diff, or use **merge** on a card to merge it yourself.

## View on your phone

Follow the terminal, the dashboard (DAG and cards) and diffs from your phone, even away from home. It is view-only.
It works through [Tailscale](https://tailscale.com) on an https address that is open only while zignacode is running. Plain http over Wi-Fi is not supported, because it is not encrypted.
See the [mobile view guide](docs/mobile-view.md) for the one-time setup.

## Known limitations (beta)

- Windows only.
- The installer is unsigned (see *Install*).
- Upgrading over an older beta can leave unused files in the install folder; they are harmless.
- A few small settings screens of the new Rust window are still being filled in.

## Feedback

Found a bug or have an idea? Please open an [issue](../../issues).

## License

zignacode is free to use during the beta. It is proprietary software; the source code is not published.
See [LICENSE](LICENSE) for the terms.
