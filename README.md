# GeminiClaude

English · [Español](README.es.md)

A Claude Code plugin that lets Claude hand routine work to Google's Gemini models. Claude writes the brief, the [Antigravity CLI](https://antigravity.google/docs/getting-started/?tab=cli) (`agy`) runs it on a Gemini model, and the reply comes back to Claude like a subagent's result.

Use it to keep Claude usage for the work that needs Claude. Searches across many files, first-pass reviews and simple edits go to Gemini, which runs on your Google AI plan instead.

```
✦ Gemini running  3 agents                               Hide
› Pre-publish secrets scan          gemini-3.8-flash-medium
› Review band render hook           gemini-4-argon-medium
› Check PLAN.md against code        gemini-4-hydrogen-low
```

## What you get

- **A `delegate` tool for Claude.** Claude calls `mcp__GeminiClaude__delegate` with a model, a short label and a complete brief. The plugin also adds a short section to the system prompt so Claude knows to weigh Gemini whenever it would start a subagent.
- **Parallel runs.** One call takes up to 5 tasks and runs them at the same time, one `agy` process each. The replies come back together, each under its task's heading.
- **A band above the prompt.** It shows which Gemini agents are running, then the last run's model, time, tokens and whether it succeeded. Press Hide to put it away; the next run brings it back.
- **An optional picker.** Turn on `askOnSpawn` and you are asked "Claude or Gemini?" each time Claude starts a subagent.

## Requirements

- Claude Code with plugin hooks modules (mods).
- `agy`, the Antigravity CLI, installed and signed in with a Google account whose plan includes it. No API key is needed.

Tested on Windows 11 with agy 1.5.9. Other platforms should work wherever `agy` is on the `PATH`, but are untested.

## Install

At the prompt of a Claude Code terminal session:

```
/plugin install GeminiClaude --marketplace emarkoz/GeminiClaude
```

Answer `y` to add the marketplace, then pick a scope. Or from a shell:

```bash
claude plugin install GeminiClaude --marketplace emarkoz/GeminiClaude
```

To install the original plugin instead, use `Tu2525/GeminiClaude`.

In the desktop app, where `/plugin` does not run: click + next to the prompt box, then Plugins, Add marketplace with `emarkoz/GeminiClaude`, then Add plugin.

## Set up agy

1. Install it (PowerShell on Windows; see the [Antigravity docs](https://antigravity.google/docs/getting-started/?tab=cli) for other platforms):

   ```powershell
   irm https://antigravity.google/cli/install.ps1 | iex
   ```

2. Run `agy` once and sign in.
3. Check that it lists models:

   ```bash
   agy models
   ```

4. Give it the permissions your tasks need, in `~/.gemini/antigravity-cli/settings.json`. Headless `agy` silently skips any action that needs approval and still exits 0, so allow what you want explicitly:

   ```json
   {
     "permissions": {
       "allow": ["write_file(src/)", "command(regex:npm (test|run lint))"],
       "deny": ["command(git push)", "command(git commit)", "command(rm -rf)", "write_file(.git/)"]
     }
   }
   ```

   With no `allow` rules, Gemini can still read, search and review. See the [permissions docs](https://antigravity.google/docs/permissions?tab=cli). Do not use `--dangerously-skip-permissions`.

Start a new Claude Code session afterwards. If `agy` is missing or signed out, the plugin stays out of the way and the status line says `gemini: agy not found or signed out`.

With `readOnly` on (the default), the plugin adds its own deny rules to every run, so the write and command permissions in step 4 only count once you turn `readOnly` off.

## Use it

Ask Claude in plain words:

- "Have Gemini find every caller of `parseConfig`."
- "Get a first-pass review of this diff from argon."
- "Run three Gemini agents at once: one per package, each listing its unused exports."

Claude also picks Gemini by itself for routine, self-contained work. Name a model family (hydrogen, argon, flash) and it uses that one. The models offered are whatever `agy models` lists for your account.

Each Gemini run starts cold: it sees the working directory but nothing of your conversation, so Claude has to write it a complete brief. With `readOnly` off, its edits land in your working tree, and Claude is told to review the diff before relying on it.

## Options

| Option | Default | What it does |
| --- | --- | --- |
| `readOnly` | on | Gemini agents can read files but cannot edit files, run commands or use MCP tools. Each run gets session-only agy deny rules (`write_file(*)`, `command(*)`, `mcp(*)`, `execute_url(*)`), which win over any allow rule and over trusted workspaces in agy's own settings; your agy settings file is not touched. agy has no file search or directory listing of its own (it searches through shell commands and MCP tools), so a read-only run can only read files it is given by path: Claude finds the files with its own search tools and names each one by absolute path in the brief. Off: agy's settings decide. |
| `projectWrites` | off | With `readOnly` on, Gemini may create and edit files inside the session's folder, never in `.git`, `.claude`, `CLAUDE.md`, `.mcp.json`, `.vscode`, `.github` or other agent, editor and CI config at the project root, and still cannot run commands, use MCP tools or open URLs. Runs get `--mode accept-edits`, which auto-approves edits inside agy's workspace (the session folder) only; headless agy refuses anything else, so a write outside the folder aborts the run. Claude is told to read whatever Gemini wrote and fix its mistakes. Ignored (read-only stays) when the session folder is your home folder, a drive root, or a folder holding your home folder. |
| `askOnSpawn` | off | Before a Claude subagent starts, asks whether to run it on a Gemini model instead. Offers up to three models, Hydrogen and Argon first. |
| `managerSession` | on | Delegate calls lock the chat, so Claude opens a separate Haiku session that runs the Gemini agents and reports back. Off: delegate runs in the main chat. Needs the desktop app's session tools; a plain terminal falls back to a direct call. |
| `autoHaiku` | off | Before a Claude subagent starts, judges its brief and runs a trivial one (a lookup, a search, a small edit) on Haiku, without asking. A model Claude names is kept. |

## Limits

- **Claude waits for the batch.** Runs are not in the background: a call returns when its last task finishes.
- **30 minutes per task.** A run is cut off after that, even one that has stopped writing output.
- **5 tasks per call, 5 agy processes at a time.** No more than 5 `agy` runs go at once in a session, across `delegate` calls and Gemini-picked subagents; a run past that waits for a free slot and the band shows it as queued. 5 is a guess at what the plan's rate limit bears, since Google does not publish it. It is one constant, `MAX_PARALLEL`, in [register.tsx](GeminiClaude/hooks/register.tsx).
- **The limit is per session.** Another Claude Code session, the Haiku manager session included, runs its own copy of the plugin with its own 5 slots.
- **One working tree.** Parallel tasks edit the same folder, so give them files that do not overlap.
- **No follow-ups.** A Gemini run cannot be continued; a second question is a new run.
- **Briefs up to 30,000 characters.** `agy` takes the prompt as a command-line argument. Put long context in a file and name it in the brief.
- **Not only Gemini.** `agy models` can list other vendors' models too, and the plugin offers whatever it lists.

## How it works

The plugin is one hooks module, [GeminiClaude/hooks/register.tsx](GeminiClaude/hooks/register.tsx).

1. At session start it runs `agy models` and registers the `delegate` tool with those slugs.
2. For each task it runs `agy -p "<brief>" --model <slug> --output-format stream-json` and follows its events: the tool it is on, token counts, and the final result event with the reply, any error, and token usage.
3. A failed run comes back to Claude as a plain explanation, not as a silent empty reply.

[PLAN.md](PLAN.md) has the design notes and the reasons behind each choice.

## Develop

```bash
claude plugin validate GeminiClaude
```

```bash
claude plugin test GeminiClaude
```

The tests in [register.test.tsx](GeminiClaude/hooks/register.test.tsx) use real `agy` output as fixtures. To run the plugin from a checkout, start Claude Code with `claude --plugin-dir GeminiClaude`.

## Improvements in this fork

Robustness fixes by **Edgar Marcos** ([@emarkoz](https://github.com/emarkoz)), made with Claude Code:

- **No lost writes from parallel runs.** Updates to the recent-runs list, the usage counter and the debug log now go through queues, so agents finishing at the same time no longer overwrite each other's entries.
- **The band never sticks on "running".** Each cleanup step after a run is guarded on its own, so a failed store write can no longer leave a finished run shown as running.
- **One failing task keeps its siblings' replies.** Parallel tasks are gathered with `Promise.allSettled`; a task that fails reports its error in its own section instead of failing the whole call.
- **Silent hangs are cut.** The 30-minute cap runs on its own timer (`$.clock.after`), so an `agy` run that stops writing output is stopped too.
- **Read-only by default.** A new `readOnly` option (on) passes session-only deny rules to every agy run, so Gemini can read and search but cannot edit files, run commands or use MCP tools, even when agy's own settings allow them or trust the folder. Tested live: with the rules, reads work and writes and commands are refused by agy itself. Since agy can't search or list without commands, Claude is told to find the files first and pass absolute paths.
- **The arne judge reads Haiku's verdict reliably.** It takes the first complete JSON object in the reply, so prose or extra braces around the verdict no longer make it fall back to M · medium.
- **Manager-session wording matches read-only mode.** With `readOnly` on, the Haiku manager session is told to relay what the agents found instead of reviewing diffs they cannot leave.
- **Token counts pinned to agy's real output.** agy reports usage once per model call, and the calls add up to the run's total; a test built from a live run now holds the plugin to that, including when a run ends without its result event.
- **The model field says what it lists.** `agy models` also offers Claude and GPT-OSS models, so the `delegate` tool no longer calls every slug a Gemini model.
- **A session-wide cap on agy processes.** At most `MAX_PARALLEL` (5) `agy` runs go at once across separate `delegate` calls and Gemini-picked subagents, not only inside one call; the rest wait in order, shown as queued, and a failed run gives its slot back.
- **Project-scoped writes.** A new `projectWrites` option lets Gemini write inside the session's folder only, with `.git`, commands, MCP and URLs still denied, and tells Claude to check and fix what it writes. Tested live on agy 1.5.9: path-scoped allow rules such as `write_file(src/)` never match on Windows (even an exact file name is refused), and `write_file(*)` let Gemini write to another drive, so the scoping comes from `--mode accept-edits` instead. Home folders and drive roots fall back to read-only (tests 3c to 3f).
- **Config files are off limits to project writes.** Besides `.git`, Gemini cannot write Claude settings and memory (`.claude/`, `CLAUDE.md`, `.mcp.json`), other agents' config, editor tasks or CI (`.vscode/`, `.idea/`, `.github/`, `.husky/`), so a run cannot plant something that executes or loads on its own. Tested live: the deny rules hold against absolute, case-variant and `sub/../` paths. A file rule only matches at the project root, so a nested `CLAUDE.md` is left to Claude's review.
- **Tests for the paths that had none:** the `askOnSpawn` picker, `/gemini` and `/gemini log`, the agents pane, the band's Details and Hide buttons, and the fallback to agy's install folder when it is not on the `PATH` (tests 31 to 39).
- **Regression tests** for the hang, the parallel usage count and the failed cleanup write (tests 25 to 27), and the README and PLAN now match the code (30-minute cap, `stream-json`).

Original plugin by [Tu2525](https://github.com/Tu2525/GeminiClaude).

## Licence

[MIT](LICENSE)
