# Using heinzelwerk

Install, session setup, and the day-to-day workflow. For a first look, start with the [README](../README.md).

## Install

```sh
claude --plugin-dir /path/to/heinzelwerk         # try locally
/plugin install heinzelwerk --marketplace mradomsky/heinzelwerk   # or from GitHub (Claude Code 2.1.275+)
```

Needs Claude Code 2.1.295 or later (for hook `onFailure`).

**Updates.** Run `/plugin marketplace update heinzelwerk`, then update the plugin from `/plugin` → Installed. Every release bumps `version` in `plugin.json`, so an unchanged version never updates.

**Settings.** Put this in `~/.claude/settings.json`. It enables agent teams and the shared task list, and on Windows keeps runs on the Bash tool: the guard's rules and the setup scripts are bash-shaped. The hook matches the PowerShell tool too, as a backstop.

```json
{ "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1", "CLAUDE_CODE_ENABLE_TODO_TOOLS": "1", "CLAUDE_CODE_USE_POWERSHELL_TOOL": "0" } }
```

**Session shape.** Runs are interactive: a headless `-p` session cannot spawn teammates. Keep the default in-process teammate mode: split panes ignore the agents' `effort` and `disallowedTools`.

**Dependencies.**
- The guard hook needs only bash (Git Bash on Windows).
- `tf-gate` needs `jq` on infra repos.
- The tracker, `merge-gate`, `review-gate`, `stack-check`, and `spawn-context` need `gh` (its built-in `--jq`; no `jq` binary). `check-note` needs only bash.

The plugin's `scripts/` (`merge-gate`, `review-gate`, `stack-check`, `tf-gate`, `ui-shots`, `check-refs`, `check-note`, `spawn-context`) is on the Bash tool's PATH while the plugin is enabled: a SessionStart hook adds it. It is `scripts/`, not `bin/`, because claude.ai and Cowork refuse a plugin with a top-level `bin/`. So target repos carry no copies, and every plugin update reaches every repo at once. The default branch must be `main`: both gates read their policy from it, and every worktree starts from `origin/main`.

Start every shaping or run session with `--model opus`: a command's `model:` covers only its first turn, and shape, feature, bugfix, and retro span many.

Start team runs **without MCP servers**: every teammate otherwise loads every connected server's tool definitions on every turn. `--strict-mcp-config` empties the main session's server set. Teammates load MCP servers from project and user config regardless, so remove or disable servers there for the run (`claude mcp list` / `claude mcp remove`). Check `/mcp` inside a teammate once.

Start runs from the repo (single mode) or from the folder that contains the repos (workspace mode). Task worktrees live inside each repo at `.claude/worktrees/heinzelwerk/<branch>`, next to Claude Code's own worktrees and git-ignored through `.git/info/exclude`. So they are always inside the folder Claude Code was started from, and edits there never ask for permission.

```sh
cd ~/work/stagehopper    # or ~/work for a workspace run
claude --model opus --strict-mcp-config   # coordinator on Opus; no MCP servers in the main session
```

Need one MCP server for a run (e.g. an issue tracker without `gh`)? Pass only that one: `claude --strict-mcp-config --mcp-config ./mcp-run.json`.

## Workflow

1. **Once per repo or workspace**: `/heinzelwerk:setup` interviews you, then opens one PR per repo with `docs/agents/heinzelwerk/*`, optional seeded `GLOSSARY.md`/ADRs, and the `## Agent skills (heinzelwerk)` block. Its first question is the autonomy setting: **full** (agents merge and apply on their own; breakages are learnings) or **guarded** (humans merge risky changes; agents never read secrets). Review, merge. In a multi-repo folder, run it from the parent folder; one repo (usually `meta`) is the source of truth for tickets and workspace docs, and setup creates it when none exists.
2. **Shape (you + product)**: `/heinzelwerk:shape [issue | idea]`. Product grills you, writes the spec, slices it into `ready-for-agent` tickets with blocking edges, and lists the frontier. This is also the way back in after a run stops on `needs-info`. Want only the interview? Stop after the grill. `/heinzelwerk:to-spec` and `/heinzelwerk:to-tickets` stay typeable for odd cases (e.g. slicing a spec written elsewhere).
3. **Build (you + coordinator)**: `/heinzelwerk:feature <slice>` or `/heinzelwerk:bugfix <issue>`. Your session becomes coordinator: your single point of contact. It routes scope questions to product and technical ones to tech-lead, watches the team, and posts the final report. Several tickets at once are a **queue**: `/heinzelwerk:feature 169/171/173`, or `/heinzelwerk:feature <parent>` for all its `ready-for-agent` sub-issues (running the command again while a run is active adds to the queue). Independent tickets run in parallel, three at a time unless `team.md` says otherwise. A ticket blocked by another starts as soon as the blocker's PRs are open and stacks on them. Members are named `<role>-<ticket>`, so the runs never cross.
4. **Review** what the gate skipped, or everything when the gate is off. With the gate on, the docs PR merges too. Want to approve `GLOSSARY.md`, `docs/adr/`, or `learnings.md` by hand? Keep them in `deny_paths`. Otherwise read them at the retro.
5. **Weekly**: `/heinzelwerk:retro` runs over the week's runs, including an architecture survey (deepening candidates filed as `needs-triage`). It produces a retro record and a doc PR for the project, and issues in this repo for the team. Good use of leftover tokens.
6. **New docs appeared?** `/heinzelwerk:adopt-docs` absorbs only new or changed docs (ledger in `docs/agents/heinzelwerk/adopted.md`).

## Roles

| Role | Owns | Where | Model |
|---|---|---|---|
| coordinator | process: your channel, lifecycle, observation, final report | main session of a run (`skills/coordinator`) | Opus |
| product | what: shaping, spec gate, scope answers, acceptance verdict | main session of `/shape`; teammate in runs | Opus in `/shape`, Sonnet in runs |
| tech-lead | how: tasks, seams, technical triage, diagnose, infra apply through the gate, docs PR | teammate | Opus |
| backend / frontend | building, test-first | teammates | Sonnet |
| infra | Terraform: plan, never apply | teammate | Sonnet |
| validator | checks, two-axis review, slice acceptance, merge gate | teammate | Sonnet; Opus review on the project's risk areas |

Main-session roles (coordinator, product in `/shape`) run on the session model: start it with `--model opus`. Escalation and degradation happen through subagents (Opus for depth, Haiku for breadth and mechanical work). Each role's triggers are in its prompt; the reasoning is in `skills/model-selection`.
