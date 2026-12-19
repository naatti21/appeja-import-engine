# AGENTS.md: appeja-import-engine

Repository-wide instructions for Codex, Claude Code, Kimi and other coding agents. Read `README.md` before making changes, confirm the repository's purpose and current commands, and do not invent or assume a test/deploy workflow. The same GitHub handoff and independent-review rules apply here as in the other repos.

## Codi-led coordination and GitHub collaboration

Owner: Teemu (`naatti21`). **Codi** is the designated Codex coordination role: it leads planning, task routing, progress checks and final reporting. Codi is a role in a specifically started Codex session, **not** a separate always-on bot or GitHub identity. Teemu has final authority and can pause, redirect or cancel any task.

**GitHub is the durable, shared message board.** Issues hold assignments and decisions, pull requests hold code changes, reviews and CI results. Do not require Teemu to relay agent messages that can be recorded in the relevant issue/PR. Do not presume that a GitHub mention, an instruction file or a comment automatically wakes Claude, Codex or Kimi: start and connect those agents only through a supported integration or an explicit session.

### Roles and independence

| Participant | Responsibility | Branch |
| --- | --- | --- |
| **Codi** (designated Codex coordinator) | Owns issue plan, scope, routing, state, handoffs, integration summary and checks acceptance evidence; may implement only with separate review | `codex/codi-...` |
| **Codex implementer / tester** (separate task session when possible) | Targeted coding, tests, bug fixes, UI prototypes and repeatable verification | `codex/...` |
| **Claude Code** | Welcome as a visiting implementer, independent reviewer, architect or release/integration operator; it follows the same issue/PR protocol, not an alternate master plan | `claude/...` |
| **Kimi Code** (optional) | Large bounded mechanical changes, migrations, tests, translations and source-backed tables; may require Teemu to start a local session | `kimi/...` |
| **Teemu** | Product decisions, sensitive approvals, stopping work and final say | — |

The change author cannot be the only reviewer of the same change. A Codi/Codex implementation requires an independent Claude or separate reviewer; if none is available, mark review PENDING and request Teemu's decision. Never claim independent review when it did not occur. Keep the existing repository-specific tests, security and quality gates below.

### Issue-to-PR handoff protocol

1. **Codi scopes an issue** before nontrivial work: desired outcome, links to project context, intended base branch, in-scope/out-of-scope paths, acceptance criteria, risk, verification commands, responsible agent, and current status (`BACKLOG / READY / IN PROGRESS / REVIEW / BLOCKED / DONE`).
2. **Claim ownership publicly** in an issue comment before editing; other agents check the issue and open PRs first to avoid duplicate work. Independent agents use separate branches/worktrees. No simultaneous edits on one shared branch.
3. **Implementer opens a PR** against the issue's correct base branch. PR body links `Closes #N` when appropriate and states scope, tests actually run, screenshots if UI, risks, and work left undone.
4. **Review and discussion stay on GitHub** in PR reviews/comments. Respond to findings with a fix or one reasoned response; if there is a dispute after one round, involve Teemu rather than looping. If a mention such as `@codex review` is used, verify that an actual review arrived.
5. **Codi tracks the outcome** in the issue: PR link, latest verified CI/test state, accepted or unresolved findings, and next owner/action. It never describes an unrun test as passing. Use `PROJECT_STATE.md` where present for durable project state, not as a chat log.
6. **Merge authority is NOT expanded by this new coordinator role.** Preserve this repository's current branch, merge and release rules (including the existing Claude squash-merge operator where configured). Codi coordinates readiness but does not self-approve, bypass CI, or merge production/release changes without applicable approval. No direct pushes to protected/default/release branches, force-pushes to shared branches or unauthorized deployments.

PRs, issues and review conversation are written in Finnish for Teemu. Preserve the project's existing code/UI language and local validation rules.

### Handoff when an agent cannot be started directly

Codi posts a complete issue comment and gives Teemu one copyable prompt with repository, base, issue URL, assigned agent, allowed files, acceptance checks and instruction to return a PR. Claude can participate whenever Teemu starts it or a supported integration grants access; it does not need to be continuously online. GitHub comments are the shared record, **not** a guarantee that another agent has read them.


## Project-specific checks

This repository currently has a minimal root structure. Verify the actual scripts and deployment targets before implementing features. Do not copy test commands or secrets from another project. If no automated checks exist, describe what was verified manually and what remains untested.
