# Agents

This project uses Claude Code as a small engineering team. Instead of one agent doing everything at the same cost, each role runs on the model and effort level that fits its work:

- **Opus at high effort** for decisions where a mistake is expensive: architecture, plans and delegation.
- **Fable at high effort** for an independent second opinion: reviewing plans and completed changes.
- **Sonnet at medium effort** for high-volume work that follows a plan: reading code, checking docs, writing code and running tests.

Files that define the team:

- Project rules: [`CLAUDE.md`](../CLAUDE.md)
- Main agent model and effort: [`.claude/settings.json`](../.claude/settings.json)
- Subagent definitions: [`.claude/agents/`](../.claude/agents/)

## Team structure

```mermaid
flowchart TB
    owner["<b>You — Project Owner</b><br/>Gives requirements, approves plans"]

    subgraph planning["Planning layer · high effort"]
        direction LR
        main["<b>Main agent — Tech Lead</b><br/>Opus · high<br/>Architecture, plans, delegation, decisions"]
        reviewer["<b>reviewer — Advisor</b><br/>Fable · high · on demand<br/>Critiques plans and changes, finds errors"]
    end

    route["<b>Delegation</b><br/>Main agent picks a subagent by its description"]

    subgraph execution["Execution layer · Sonnet · medium effort"]
        direction LR
        explorer["<b>explorer</b><br/>Sonnet · medium<br/>Reads and searches code<br/><i>read-only</i>"]
        worker["<b>worker</b><br/>Sonnet · medium<br/>Writes code, runs tests<br/><i>can edit files and run Bash</i>"]
        researcher["<b>researcher</b><br/>Sonnet · medium<br/>Checks official docs<br/><i>read-only, web access</i>"]
    end

    delivery["<b>Review → Human approval → Test → Delivery</b>"]

    owner --> main
    main <-.->|"plan and change review"| reviewer
    main --> route
    route --> explorer
    route --> worker
    route --> researcher
    explorer --> delivery
    worker --> delivery
    researcher --> delivery

    classDef human fill:#f4f4f5,stroke:#71717a,color:#18181b
    classDef opus fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef advisor fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef sonnet fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef neutral fill:#ffffff,stroke:#a1a1aa,color:#18181b

    class owner human
    class main opus
    class reviewer advisor
    class explorer,worker,researcher sonnet
    class route,delivery neutral
```

Colour key: blue runs on **Opus at high effort**, purple runs on **Fable at high effort**, green runs on **Sonnet at medium effort**, grey is a person or a step.

## At a glance

| Agent | Team role | Model | Effort | When it runs | Tools | Can change files? |
|-------|-----------|-------|--------|--------------|-------|-------------------|
| Main agent | Tech Lead | opus | high | Always (it is the session) | All | Yes |
| `reviewer` | Advisor | fable | high | On demand: plans before approval, changes before done | Read, Glob, Grep | No |
| `explorer` | Developer (investigation) | sonnet | medium | Before planning, to understand code | Read, Glob, Grep | No |
| `researcher` | Researcher | sonnet | medium | When a plan depends on a library, SDK or service | Read, Glob, Grep, WebSearch, WebFetch | No |
| `worker` | Developer (implementation) | sonnet | medium | After a human approves the plan | Read, Glob, Grep, Edit, Write, Bash | Yes |

The main agent's model and effort come from `.claude/settings.json`. Each subagent's model, effort and tools come from the frontmatter of its file in `.claude/agents/`.

## Why each role gets its model and effort

| Role | Model and effort | Reason |
|------|------------------|--------|
| Tech Lead (main agent) | Opus · high | Makes the decisions every other agent builds on. A wrong plan is the most expensive mistake. |
| Advisor (`reviewer`) | Fable · high | Its job is to catch what the Tech Lead missed. A different model from the Tech Lead gives a second opinion that is less likely to share the same blind spots. It runs only at review points, which keeps the cost down. |
| `explorer` | Sonnet · medium | Searching and reading code is high-volume and well defined. It reports findings; it does not decide. |
| `researcher` | Sonnet · medium | Looking up and summarising official docs is well defined. It must cite sources and flag anything unverified. |
| `worker` | Sonnet · medium | Implements an already reviewed and approved plan. The thinking happened upstream; build and test results catch mistakes. |

If a specific task needs more depth than its agent's default (for example, a tricky root-cause investigation), the main agent can raise the effort or switch the model for that one request instead of changing the agent's file.

## Workflow

```mermaid
flowchart LR
    s1["1 · Analyze requirements<br/><i>Main agent</i>"]
    s2["2 · Investigate code<br/><i>explorer</i>"]
    s3["3 · Research docs<br/><i>researcher, when needed</i>"]
    s4["4 · Write plan<br/><i>Main agent</i>"]
    s5["5 · Review plan<br/><i>reviewer</i>"]
    s6["6 · Approve plan<br/><b>Human</b>"]
    s7["7–8 · Implement, build, test<br/><i>worker</i>"]
    s9["9 · Final review<br/><i>reviewer, then main agent</i>"]
    s10["10 · Update docs<br/><i>Main agent</i>"]

    s1 --> s2 --> s3 --> s4 --> s5 --> s6 --> s7 --> s9 --> s10
    s5 -.->|"findings"| s4
    s9 -.->|"findings"| s7

    classDef opus fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef advisor fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef sonnet fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef human fill:#f4f4f5,stroke:#71717a,color:#18181b

    class s1,s4,s10 opus
    class s5,s9 advisor
    class s2,s3,s7 sonnet
    class s6 human
```

| Step | What happens | Who | Model · effort |
|------|--------------|-----|----------------|
| 1 | Analyze the requirements | Main agent | Opus · high |
| 2 | Investigate the relevant code | `explorer` | Sonnet · medium |
| 3 | Research documentation, when needed | `researcher` | Sonnet · medium |
| 4 | Prepare an implementation plan | Main agent | Opus · high |
| 5 | Review the plan | `reviewer` | Fable · high |
| 6 | **Approve the plan** | **Human** | — |
| 7 | Implement the plan | `worker` | Sonnet · medium |
| 8 | Run build and automated tests | `worker` | Sonnet · medium |
| 9 | Final review | `reviewer`, then main agent | Fable · high, then Opus · high |
| 10 | Update progress documentation | Main agent | Opus · high |

Simple tasks can use a shorter workflow, for example main agent → `worker` → main agent review.

A task is done only when the acceptance criteria are met, tests pass, security checks are done, review findings are addressed, documentation is updated, and changed files and test results are reported (see "Definition of Done" in `CLAUDE.md`).

## Agent details

### Main agent — Tech Lead

The Claude Code session you talk to. It has no file of its own; its rules are in `CLAUDE.md`.

- Analyzes requirements (`docs/requirements.md`) and architecture (`docs/architecture.md`).
- Makes architectural decisions and records them in `docs/decisions.md`.
- Prepares implementation plans.
- Delegates work to the subagents.
- Reviews the final result and keeps `docs/tasks.md` and `docs/progress.md` current.

### `reviewer` — Advisor

File: [`.claude/agents/reviewer.md`](../.claude/agents/reviewer.md)

- Reviews architecture compliance, security vulnerabilities, business requirement coverage, error handling, test coverage, edge cases and performance.
- Classifies findings as Critical, High, Medium or Low, each backed by evidence.
- Does not modify files (read-only tools).
- **Use it** on implementation plans before approval, and on completed changes before they are considered done.

### `explorer`

File: [`.claude/agents/explorer.md`](../.claude/agents/explorer.md)

- Locates relevant files and functions, traces dependencies and explains the existing architecture.
- Identifies potential root causes of bugs.
- Reports concise findings with file references.
- Does not modify files or implement solutions.
- **Use it** when you need to understand existing code before planning a change.

### `researcher`

File: [`.claude/agents/researcher.md`](../.claude/agents/researcher.md)

- Researches official documentation, verifies SDK versions and API contracts, and identifies deprecated features.
- Compares implementation alternatives.
- Provides source URLs and flags anything it could not verify.
- Does not modify source code or invent API methods.
- **Use it** when a plan depends on a library, SDK or service (ASP.NET Core, EF Core, Angular, FastAPI, LangGraph, MCP, Azure) and the details need checking against current docs.

### `worker`

File: [`.claude/agents/worker.md`](../.claude/agents/worker.md)

- Implements the approved plan, writes unit and integration tests, and runs builds and tests.
- Reports changed files and test results.
- Does not change the architecture without approval, access production systems, or commit or push without approval.
- Stops if the same error occurs twice.
- **Use it** when a plan has been reviewed and approved by a human.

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

The main agent also delegates on its own when a task matches an agent's `description`.

## How model and effort are resolved

- The main agent uses `model` and `effortLevel` from `.claude/settings.json` (`opus`, `high`).
- A subagent uses the `model` and `effort` fields in its frontmatter. Its `effort` overrides the session's effort level.
- A per-request model or effort setting overrides the subagent's frontmatter.
- The `CLAUDE_CODE_EFFORT_LEVEL` environment variable overrides all of the above.
- `.claude/settings.json` sets `"model": "opus"` for this project. This overrides a user-level model setting such as `opus[1m]`, so this project runs without the 1M-token context window unless the setting is changed.

## Changing an agent

Edit its file in `.claude/agents/`. The frontmatter controls `name`, `description`, `model`, `effort` and `tools`; the body is the agent's instructions. When an agent's role, model, effort or tools change, update the diagrams and tables in this document and add an entry to `docs/decisions.md`.
