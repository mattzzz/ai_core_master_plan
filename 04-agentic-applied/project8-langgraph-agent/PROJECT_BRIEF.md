# Project 8 — LangGraph Agent (Production Control Flow)

## Why LangGraph?
LangGraph makes agent behavior explicit via a **graph/state machine**:
- predictable control flow
- easier debugging
- composable nodes
- safer tool orchestration

## Objective
Build a LangGraph-based agent with:
- explicit state (inputs, plan, tool results, draft, final)
- tool node (search, file/db tool via MCP, calculator, etc.)
- reflection node (critic + revise)
- error handling edge (retry/backoff/fallback model)
- cost + latency logging
- optional: memory node (short-term + vector memory)

## Deliverables
- runnable graph agent demo (CLI or minimal web UI)
- tracing/logging screenshots or artifacts
- README: architecture diagram + state transitions
- eval: run 20–50 regression tests (reuse Project 7 harness)

## Suggested graph skeleton
- START → PLAN → (TOOL | RESPOND)
- TOOL → OBSERVE → (REFLECT | PLAN)
- REFLECT → (RESPOND | PLAN | TOOL)
- ERROR → (RETRY | ESCALATE | STOP)
- END
