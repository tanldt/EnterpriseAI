# Architectural Decisions

Use one entry per decision.

## ADR-001: Agent harness with specialized subagents
- **Date:** 2026-11-26
- **Status:** Accepted
- **Context:** Complex tasks need investigation, research, implementation and review separated.
- **Decision:** Main agent (Opus) plans and delegates to Explorer, Researcher, Worker (Sonnet) and Reviewer (Opus), as defined in `CLAUDE.md` and `.claude/agents/`.
- **Consequences:** Human approval is required before implementation of complex tasks.
