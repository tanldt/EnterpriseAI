# Architectural Decisions

Use one entry per decision.

## ADR-001: Agent harness with specialized subagents
- **Date:** 2026-11-26
- **Status:** Accepted
- **Context:** Complex tasks need investigation, research, implementation and review separated.
- **Decision:** Main agent (Opus) plans and delegates to Explorer, Researcher, Worker (Sonnet) and Reviewer (Opus), as defined in `CLAUDE.md` and `.claude/agents/`.
- **Consequences:** Human approval is required before implementation of complex tasks.
- **Amended by:** ADR-002 (Reviewer now runs on Fable).

## ADR-002: Reviewer runs on Fable as an independent advisor
- **Date:** 2026-11-26
- **Status:** Accepted
- **Context:** The Reviewer ran on the same model as the main agent (Opus), so its reviews could share the main agent's blind spots.
- **Decision:** The `reviewer` subagent uses `model: fable` with `effort: high` and acts as an on-demand Advisor. The main agent stays on Opus (high); Explorer, Researcher and Worker stay on Sonnet (medium). See `docs/agents.md`.
- **Consequences:** Plan and change reviews get a second opinion from a different model. Review points now depend on Fable being available to the account; if it is not, set the reviewer back to `opus`.
