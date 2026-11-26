# Architecture

> Draft skeleton. Replace or extend with the content of the Enterprise AI Platform design document.

## Overview
Enterprise AI IT Support Platform.

## Components

### Frontend (Angular) — `frontend/`
User-facing portal for IT support requests, conversations and approvals.

### Control Plane (ASP.NET Core Web API) — `backend/`
- Authentication and authorization
- Ticket / request management
- Approval Engine (human approval for sensitive actions)
- Persistence via Entity Framework Core on Azure SQL

### Execution Plane (Python FastAPI + LangGraph) — `ai-runtime/`
- Agent orchestration with LangGraph
- RAG over internal knowledge sources
- Tool access through MCP servers

### Data
- Azure SQL (transactional data)
- Vector store for RAG (TBD)

### Deployment
- Docker containers on Azure

## Key Flows
_TBD: request intake → AI execution → approval → action → audit._

## Open Questions
_TBD_
