# Completion Checklist

## Repo hygiene (every project)
- [ ] Reproducible run command
- [ ] `requirements.txt` or `pyproject.toml`
- [ ] Clear README with goal, setup, run, results, failure modes, next steps
- [ ] Logs stored (W&B/MLflow or local JSONL)
- [ ] For RL / high variance: multi-seed evaluation (>=3)

## Research artifacts
- [ ] ≥3 short writeups (1–3 pages) with hypothesis → method → results → ablations → next steps

## Applied artifacts
- [ ] Agent with tool calling + structured outputs
- [ ] MCP server + security notes (permissions, sandboxing)
- [ ] RAG system with eval harness + citations
- [ ] Prompt/agent regression tests integrated into CI

## Capstone bar
- [ ] One-command run (or Makefile)
- [ ] Graceful error handling
- [ ] Cost & latency tracked (rough ok)
- [ ] Evaluation dataset exists
