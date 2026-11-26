# Agents

This project uses Claude Code with a main agent and four specialized subagents. The main agent plans and coordinates; the subagents investigate, research, implement and review.

- Project rules: [`CLAUDE.md`](../CLAUDE.md)
- Project settings: [`.claude/settings.json`](../.claude/settings.json)
- Subagent definitions: [`.claude/agents/`](../.claude/agents/)

## At a glance

| Agent | Model | Effort | Tools | Can change files? | Role |
|-------|-------|--------|-------|-------------------|------|
| Main agent | opus | high | All | Yes | Plans, decides, delegates, gives final review |
| `explorer` | sonnet | medium | Read, Glob, Grep | No | Investigates the codebase |
| `researcher` | sonnet | medium | Read, Glob, Grep, WebSearch, WebFetch | No | Checks official documentation |
| `worker` | sonnet | medium | Read, Glob, Grep, Edit, Write, Bash | Yes | Implements approved tasks and runs tests |
| `reviewer` | opus | high | Read, Glob, Grep | No | Reviews plans and completed changes |

The main agent's model and effort come from `.claude/settings.json`. Each subagent's model, effort and tools come from the frontmatter of its file in `.claude/agents/`.

## Main agent

The Claude Code session you talk to. It does not have its own file; its rules are in `CLAUDE.md`.

**Does**
- Analyzes requirements (`docs/requirements.md`) and architecture (`docs/architecture.md`).
- Makes architectural decisions and records them in `docs/decisions.md`.
- Prepares implementation plans.
- Delegates work to the subagents below.
- Reviews the final result and keeps `docs/tasks.md` and `docs/progress.md` current.

## explorer

File: [`.claude/agents/explorer.md`](../.claude/agents/explorer.md)

**Does**
- Locates relevant files and functions.
- Traces dependencies.
- Explains the existing architecture.
- Identifies potential root causes of bugs.
- Reports concise findings with file references.

**Does not**
- Modify files (it has read-only tools).
- Implement solutions.

**Use it when** you need to understand existing code before planning a change.

## researcher

File: [`.claude/agents/researcher.md`](../.claude/agents/researcher.md)

**Does**
- Researches official documentation.
- Verifies SDK versions and API contracts.
- Identifies deprecated features.
- Compares implementation alternatives.
- Provides source URLs for its claims, and flags anything it could not verify.

**Does not**
- Modify source code (it has no edit tools).
- Invent API methods.

**Use it when** a plan depends on a library, SDK or service (ASP.NET Core, EF Core, Angular, FastAPI, LangGraph, MCP, Azure) and the details need checking against current docs.

## worker

File: [`.claude/agents/worker.md`](../.claude/agents/worker.md)

**Does**
- Implements the approved implementation plan.
- Writes unit and integration tests.
- Runs builds and tests.
- Reports changed files and test results.

**Rules**
- Does not change the architecture without approval.
- Does not access production systems.
- Does not commit or push without approval.
- Stops if the same error occurs twice.

**Use it when** a plan has been reviewed and approved by a human.

## reviewer

File: [`.claude/agents/reviewer.md`](../.claude/agents/reviewer.md)

**Reviews**
- Architecture compliance.
- Security vulnerabilities.
- Business requirement coverage.
- Error handling.
- Test coverage.
- Edge cases.
- Performance issues.

**Output**: findings classified as Critical, High, Medium or Low, each backed by evidence.

**Does not** modify files (it has read-only tools).

**Use it** on implementation plans before approval, and on completed changes before they are considered done.

## How they work together

For complex tasks, `CLAUDE.md` requires this sequence:

| Step | What happens | Who |
|------|--------------|-----|
| 1 | Analyze the requirements | Main agent |
| 2 | Investigate the relevant code | `explorer` |
| 3 | Research documentation, when needed | `researcher` |
| 4 | Prepare an implementation plan | Main agent |
| 5 | Review the plan | `reviewer` |
| 6 | **Approve the plan** | **Human** |
| 7 | Implement the plan | `worker` |
| 8 | Run build and automated tests | `worker` |
| 9 | Final review | `reviewer`, then main agent |
| 10 | Update progress documentation | Main agent |

Simple tasks can use a shorter workflow.

A task is done only when the acceptance criteria are met, tests pass, security checks are done, review findings are addressed, documentation is updated, and changed files and test results are reported (see "Definition of Done" in `CLAUDE.md`).

## Guardrails

Some rules are enforced by the harness, others only by instructions.

| Rule | How it is enforced |
|------|--------------------|
| `explorer`, `researcher` and `reviewer` cannot modify files | **Enforced**: their `tools` lists contain no Edit, Write or Bash |
| `researcher` is the only agent with web access | **Enforced** by its `tools` list |
| Never commit, push or merge without authorization | Instruction only (`CLAUDE.md`, `worker.md`); `worker` has unrestricted Bash |
| Never run destructive database operations without approval | Instruction only |
| Never deploy to production without approval | Instruction only |
| Never expose secrets or API keys | Instruction only; `.gitignore` excludes `.env`, keys and local settings files |
| Stop after the same error occurs twice | Instruction only |

The instruction-only rules can be hardened by adding `permissions.deny` rules to `.claude/settings.json` (for example, to block `git push`).

## Using the agents

Ask the main agent in plain language, for example:

- "Use the explorer agent to find where ticket status is updated."
- "Have the researcher check the current EF Core guidance for Azure SQL retries."
- "Ask the reviewer to review this plan."

The main agent also delegates on its own when a task matches an agent's description.

## Effort and model settings

- A subagent's `effort` field overrides the session's effort level.
- A per-request effort setting overrides the `effort` field.
- The `CLAUDE_CODE_EFFORT_LEVEL` environment variable overrides all of the above.
- `.claude/settings.json` sets `"model": "opus"` for this project. This overrides a user-level model setting such as `opus[1m]`, so this project runs without the 1M-token context window unless the setting is changed.

## Changing an agent

Edit its file in `.claude/agents/`. The frontmatter controls `name`, `description`, `model`, `effort` and `tools`; the body is the agent's instructions. Update this document when an agent's role, model, effort or tools change.
