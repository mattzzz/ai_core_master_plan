# Autonomous Systems Failure Modes (Checklist)

Use this to harden any agentic system.

## Control flow failures
- infinite loops (no stop condition)
- oscillation (plan ↔ reflect)
- over-planning (too many subtasks)
- tool thrashing

## Tool failures
- invalid inputs (schema mismatch)
- partial failures (timeouts, rate limits)
- unsafe actions (path traversal, SQL injection)
- tool output not verified

## Model failures
- hallucinated citations
- hidden assumptions
- inconsistent state updates
- overconfident wrong answers

## Data & memory failures
- retrieving irrelevant memory
- storing incorrect facts as memory
- prompt injection via stored content
- context window overflow

## Mitigations
- explicit budgets (tokens/time/steps)
- allowlists + sandboxing
- structured outputs + strict validators
- evaluation harness + regression suite
- tracing and step-by-step logs
