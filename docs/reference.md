# Reference

Design principles, what the plugin writes into a target repo, and where everything lives. Decisions and their rejected options are in [adr/](adr/); the plugin's vocabulary is in [GLOSSARY.md](GLOSSARY.md).

## Principles

- **Align before building.** A human grills the idea into a spec and slices it into tracer-bullet tickets. The team only runs `ready-for-agent` slices.
- **Shared language.** `GLOSSARY.md` and ADRs keep agents concise and naming consistent. Agents propose terms; humans confirm them.
- **Feedback loops.** Red → green at agreed seams; validator runs real checks and a two-axis review (standards, spec).
- **Deep modules.** Small interfaces, lots of behaviour behind them; tests through the interface.
- **Phases, not pipelines.** Every task carries one phase: analyze / implement / validate. Any agent may create work in any phase; every task leaves a handoff.
- **Tickets are durable, tasks are disposable.** Everything the next run needs lives on GitHub.
- **Pointers, not imports.** `CLAUDE.md` holds a short `## Agent skills (heinzelwerk)` block; agents read `docs/agents/heinzelwerk/*` when the pointer fires.
- **Draft until validated.** Every PR a team run opens is a draft and turns ready only when the validator passes its head; a fix round turns it back. GitHub's "ready for review" therefore means "heinzelwerk validated this", and a review bot that skips drafts reviews only validated heads, so what it still finds is what the validator missed.
- **Humans merge, unless a deterministic gate allows it.** Agents open PRs and never push main. `merge-gate` lives in the plugin's `scripts/`, so no PR can change it. It merges a PR only when `merge-policy.json` on main allows it, which means all of:
  - the validator's `heinzelwerk: validated <sha>` line names the PR's current head
  - every changed file is allowed by the policy
  - CI green
  - mergeable
  - no unchecked manual check left (the validator does the ones it can)
  - the review bot the policy names (`review_bot`, e.g. CodeRabbit) has no open thread on the head; `bot_review: required` also waits for its review, `best-effort` merges without one and says so in a `note:` line
  - a PR built on another PR names it (`Depends on #170, last snapshot <sha>`), that PR is merged, and the snapshot is still its head

  Policy files, `.claude/settings*.json`, and workflows always wait for a human. The gate runs after tech-lead's diagnose finds no gap, and it covers the docs PR too. A PR stacked on a merged PR is retargeted to main first: closed and reopened once, so CI runs on the new base. Setup section G turns the gate on: policy, a PR CI workflow, and the `Bash(merge-gate *)` permission that auto mode needs. Recommended off when `main` deploys to production. One reason: the `validated` line is a protocol marker, not an authorization. Every role shares one `gh` login, so a teammate, or text a teammate reads in the repo, could post it.
- **Work never waits for a merge.** Independent tickets and tasks run in parallel. Dependent ones run in sequence, but each starts as soon as the PR it needs is open: it is stacked on that PR's branch (same repo) or names it with `Depends on` (another repo), and records the commit it was built on. `stack-check` says when the PR underneath moved; the owner then rebases with `git rebase --onto` and the validator looks again.
- **Infra auto-applies only through a deterministic gate.** `tf-gate` lives in the plugin's `scripts/`. It checks the saved plan against `infra-policy.json` on main: environment allowlist, no destroys, protected types, change limit. Tech-lead applies on pass and escalates on fail or doubt. Credential scope is the real boundary: agents never hold prod write credentials.

## What gets written into a target repo

```
CLAUDE.md                 ## Agent skills (heinzelwerk) pointer block (existing file is reused; AGENTS.md-only repos get one that imports it)
GLOSSARY.md               lazily, resolved terms only
docs/adr/                 lazily, decisions meeting all three ADR criteria
docs/agents/heinzelwerk/  heinzelwerk's own files; other files in docs/agents/ are left alone
  issue-tracker.md  triage-labels.md  domain.md  team.md  repo-map.md  learnings.md  out-of-scope.md
  design.md               UI repos: design system
  infra-policy.json       infra repos: tf-gate policy
  merge-policy.json       merge-gate policy (setup section G)
  adopted.md              ledger of adopted docs
  corrections.md          append-only ledger of in-place fixes to original docs (the docs carry no history)
  retros/                 retro records
  workspace.md            tickets repo only, workspace mode
.claude/settings.json     Bash(check-note *), Bash(spawn-context *), Bash(stack-check *) permissions; Bash(merge-gate *), Bash(review-gate *) with section G
GLOSSARY-MAP.md           tickets repo only, workspace mode
CLAUDE.workspace.md       tickets repo only; parent folder CLAUDE.md = one @import line
```

## Layout

User-invoked (you type them; they orchestrate and never call each other):
- `commands/shape.md` — shaping session with product
- `commands/feature.md`, `commands/bugfix.md` — team runs, main session as coordinator
- `skills/setup` — agentic docs setup (calls `adopt-docs`)
- `skills/retro` — weekly retrospective + architecture survey

Model-invoked (reusable discipline, agents reach for them):
- `skills/coordinator` — main-session role in runs
- `skills/queue` — several tickets in one session: order, parallel runs, runs built on an unmerged PR; loaded by coordinator
- `skills/to-spec`, `skills/to-tickets` — driven by `/shape`, also runnable directly
- `skills/phased-workflow` — phases, task lifecycle, handoffs, tickets, done notes, docs candidates
- `skills/team-modes` — routing, messaging, voice, single-repo vs workspace cooperation rules, stacked work (`stacked.md`)
- `skills/adopt-docs` — existing docs → ADRs, glossary, repo map, issues; also runnable directly
- `skills/diagnosing-bugs` — red loop → minimise → hypothesise → instrument → fix, used by `/bugfix`
- `skills/improve-codebase-architecture` — deepening opportunities; run weekly by retro, or directly for an ad-hoc survey
- `skills/prototype` — throwaway UI variations / logic walkthroughs, used by `/shape`
- `skills/model-selection` — which tier for which work, and why; the roles' triggers live in `agents/*`
- `skills/ponytail-debt` — `shortcut:` ledger, used by retro
- `skills/tdd`, `skills/code-review`, `skills/codebase-design`, `skills/domain-modeling`, `skills/grilling`, `skills/writing-for-agents`, `skills/prototype`, `skills/diagnosing-bugs`, `skills/improve-codebase-architecture`, `skills/to-spec`, `skills/to-tickets`: adapted copies of mattpocock/skills. Their descriptions say "heinzelwerk copy … Use inside heinzelwerk …". So with the mattpocock plugin also installed, your own sessions pick the upstream skill and runs pick ours. Both are namespaced (`heinzelwerk:tdd` vs `mattpocock-skills:tdd`); no rename needed.

Other:
- `scripts/` — on the Bash tool's PATH while the plugin is enabled; policy stays in the target repo, the code stays here. `scripts/tests/` holds their regression suites.

  | Script | What it does |
  |---|---|
  | `merge-gate` | gh: reads policy, CI, the PR, and `review-gate`; merges. `-C <repo dir>` with `owner/repo#N` gates another repo's PR from a workspace root. An unmerged `Depends on` PR, and a main-only inconclusive check without tech-lead's acceptance naming the head, are skip reasons |
  | `review-gate` | gh GraphQL: the policy's review bot has reviewed the head sha and left no unresolved thread → `clean`; else `open <n>` with the thread ids, `pending`, or `unavailable: <why>` such as a rate limit with its retry time |
  | `stack-check` | gh: for a PR built on other PRs, compares each `Depends on <PR>, last snapshot <sha>` line of its body with that PR's head → `OK`, `MERGED`, `STALE` with the rebase command, `CLOSED`, or `MISSING` for a stacked PR without the line; `merge-gate` skips on `STALE`, `MISSING`, and `ERROR` |
  | `tf-gate` | terraform plan check and apply against the policy |
  | `ui-shots` | pushes screenshots to the orphan branch `heinzelwerk-screenshots` |
  | `check-refs` | every `path:line` in the agent docs (and in legacy appended corrections) exists, every claim carries evidence or an `(unverified)` tag, the adopted ledger keeps its format; `--since-header` lists refs whose line changed since the doc was verified |
  | `check-note` | a done note has every field in order and one exit code, or `ci` for a check left to CI, per `team.md` check; a verdict ends with the full-sha validated line, has no bare `inconclusive`, and words a main-only one as `inconclusive: main only: <check>; …` |
  | `spawn-context` | prints the `## Context` block a spawn prompt carries: ticket, plan and run-state comments, team rules, agent-skills pointers, the PR for validator |
- `docs/GLOSSARY.md` — the plugin's own terms with the words to avoid; `docs/adr/` — plugin decisions with their rejected options; `docs/out-of-scope.md` — proposals turned down, each with the condition to revisit it. Reviews and retro read all three before proposing
- `agents/` — roles, usable as subagents or teammates
- `hooks/` — `path.sh` (SessionStart) appends `scripts/` to PATH through `CLAUDE_ENV_FILE`, nothing else. `guard.sh` (PreToolUse) blocks:
  - pushing, checking out, or moving main
  - `gh pr merge` (also through the API)
  - plain `--force`
  - `--no-verify` and hook-skipping (`core.hooksPath`, `HUSKY=0`)
  - adding secret, state, or plan files
  - raw `terraform apply/destroy/import/state`, `-auto-approve`

  Rules anchor on the command and ignore quoted text, so a verdict quoting a rule never trips it. By design it does not block a bare `git push` or `git push origin HEAD`, which push main from the main checkout: agents work in worktrees. `guard-test.sh` runs the regression cases (needs node). The secret-file rule checks file names only; a secret pasted inside a source file is not caught. Add a secret scanner (gitleaks, GitHub push protection) yourself if the repo needs one
- `docs/test-run-plan.md` — staged plan for the first runs; `docs/reviews/` — review records
- `prompts/` — loose prompts, staging area before `skills/` or `commands/` (e.g. `review-plugin.md`: independent review of this plugin)
