# heinzelwerk

[![tests](https://github.com/mradomsky/heinzelwerk/actions/workflows/test.yml/badge.svg)](https://github.com/mradomsky/heinzelwerk/actions/workflows/test.yml)

_Named after the Heinzelmännchen of Cologne, the house gnomes who finished the town's work overnight while everyone slept._

A Claude Code plugin that turns a GitHub ticket into a reviewed, tested pull request, using a small team of AI agents with fixed roles.

You decide **what** gets built. The team builds it. A script, not an agent, decides whether it may merge.

## The problem it solves

One coding agent in one long session drifts. It forgets the scope, reviews its own work, and merges what it likes.

heinzelwerk splits the work the way a real team does:

- A human and the **product** agent agree on a spec and cut it into small tickets.
- **Tech-lead** plans. **Backend**, **frontend**, and **infra** build, test-first.
- **Validator** runs the checks and reviews the code. It never fixes anything itself.
- **Coordinator** is your single point of contact and writes the final report.

## How a ticket flows

```mermaid
flowchart LR
    A[Idea] -->|"/shape: you + product"| B[Spec and tickets]
    B -->|"/feature or /bugfix"| C[Plan]
    C --> D[Build, test-first]
    D --> E[Validate]
    E -->|fail| D
    E -->|pass| F{merge-gate}
    F -->|policy allows| G[Merged]
    F -->|otherwise| H[Waits for you]
```

## Why you can trust the result

Agents are persuadable, so the rules that matter are not left to them.

- **`merge-gate`** is a shell script. It merges a PR only when the validator approved the exact commit, CI is green, and the repo's own policy allows every changed file.
- **`guard`** is a hook that blocks dangerous commands before they run: pushing to `main`, force pushes, skipping git hooks, committing secret files, raw `terraform apply`.
- **`tf-gate`** checks a Terraform plan against a policy before anything is applied. No destroys, no protected resources.

These scripts are covered by 434 regression cases that run on every push.

One honest limit: all agents share one GitHub login, so the validator's approval is a protocol marker, not a security boundary. Keep the merge gate off when `main` deploys straight to production. The reasoning is in [ADR 0001](docs/adr/0001-deterministic-merge-gate.md).

## Results so far

Three recorded runs on my own projects. Full notes, including everything that broke, are in [docs/runs/](docs/runs/).

| Ticket | Plugin | Outcome | Fix rounds | Questions to the human |
|---|---|---|---|---|
| [Contract docs for an auth service](docs/runs/2026-11-04-spacetraders-140.md) | 0.42.1 | Merged by the gate in 20 minutes, no human edits | 0 | 0 |
| [Extract runtime config](docs/runs/2026-10-12-stagehopper-105.md) | 0.25.0 | Validated on the first try, 1214 tests pass; merged by hand (gate was off) | 0 | 1, not needed |
| [npm audit baseline](docs/runs/2026-10-12-stagehopper-179.md) | before 0.19 | PR opened; numbers not recorded | – | – |

## Quick start

You need Claude Code 2.1.295 or later and the `gh` CLI.

1. Install the plugin:

   ```sh
   /plugin install heinzelwerk --marketplace mradomsky/heinzelwerk
   ```

2. Enable agent teams in `~/.claude/settings.json`:

   ```json
   { "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1", "CLAUDE_CODE_ENABLE_TODO_TOOLS": "1" } }
   ```

3. Start a session in your repo and run three commands:

   ```sh
   claude --model opus --strict-mcp-config
   ```

   ```
   /heinzelwerk:setup            once per repo: writes the agent docs, opens a PR
   /heinzelwerk:shape <idea>     you and product turn the idea into tickets
   /heinzelwerk:feature <ticket> the team builds it
   ```

Windows settings, updates, MCP servers, and multi-repo workspaces are covered in [docs/usage.md](docs/usage.md).

## What is mine and what is borrowed

**Written for this plugin:** the seven roles, the coordinator, the phase and handoff rules, setup, retro, and every gate, hook, and script with its tests.

**Adapted from others, under MIT:** eleven general engineering skills (TDD, code review, diagnosing bugs, and others) from [mattpocock/skills](https://github.com/mattpocock/skills), and one from [dietrichgebert/ponytail](https://github.com/dietrichgebert/ponytail). The exact files and changes are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Documentation

| Read this | To learn |
|---|---|
| [docs/usage.md](docs/usage.md) | Install details, session setup, the full workflow, which model each role runs on |
| [docs/reference.md](docs/reference.md) | Design principles, files written into your repo, every skill, script, and hook |
| [docs/GLOSSARY.md](docs/GLOSSARY.md) | The plugin's vocabulary |
| [docs/adr/](docs/adr/) | Design decisions and the options that were rejected |
| [docs/out-of-scope.md](docs/out-of-scope.md) | Ideas turned down, and what would change that |
| [docs/runs/](docs/runs/) | Notes from real runs |

## License

heinzelwerk is MIT (`LICENSE`). Skills copied from mattpocock/skills (MIT) and dietrichgebert/ponytail (MIT) keep their own licenses; which files, what was adapted, and the full texts are in `THIRD_PARTY_NOTICES.md`. Some ideas come from Hephaestus (AGPL-3.0); no code or text copied.
