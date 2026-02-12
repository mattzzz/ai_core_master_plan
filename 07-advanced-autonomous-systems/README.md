# Advanced Autonomous Agentic Systems (Optional Specialization)

## Reality check
“Fully autonomous” agent systems are **brittle and expensive** unless you add:
- explicit state & control flow
- evaluation + stop conditions
- budget enforcement
- strong tool validation and sandboxing

This module teaches **responsible autonomy**: maximize capability while keeping systems safe and debuggable.

---

## Core Architecture Blueprint

### 1) Goal Manager
- goal queue with priorities + deadlines
- progress tracking
- stop/abort conditions

### 2) Planner
- decomposes goals → tasks
- produces structured plans (JSON schema)

### 3) Executor
- runs tasks with tool calls
- retries/backoff
- structured output validation

### 4) Memory system (multi-layer)
- short-term scratchpad (session)
- episodic logs (actions/results)
- semantic memory (vector store)
- optional: structured memory (SQL/graph)

### 5) Critic/Evaluator
- LLM-as-judge + deterministic checks
- tool output verification
- hallucination heuristics

### 6) Safety/Budget controller
- token budget caps
- time caps
- tool permission gating
- prompt injection defenses

---

## Projects

### Project A — Semi-autonomous Research Agent
- accepts a long-running goal (“produce a 2-page report on X with citations”)
- uses web search + RAG memory
- runs multiple steps autonomously
- enforces budgets + stop rules
- produces an audit trail

**Deliverables**
- runnable demo
- evaluation set (20–50 tasks)
- cost/latency reports
- failure-case catalog

### Project B — Autonomous Ops Agent (safe)
- reads a backlog (e.g., GitHub issues / TODO file)
- proposes actions
- requires explicit human approval for destructive steps
- logs everything

---

## Suggested Tools
- LangGraph (control flow)
- MCP (tool standardization)
- Vector DB (FAISS/pgvector)
- Prompt evaluation harness (Project 7)
