# Deep Core AI Master Plan (4–6 months) — Research + Applied (2026)

**Created:** 2026-02-12  
**Goal:** Build a single deep-core stack that keeps **four paths** open:
1) Get hired (industry)  2) Build a startup  3) Transition slowly  4) Research lab path

This repo is a **playbook + schedule + project briefs** designed for:
- **20–25 hrs/week** → **~16–24 weeks**
- Hardware: **Mac M3** (prototyping/agents) + **GTX 1080 (8GB)** (training/RL/fine-tuning)

> Rule: ship artifacts. Every phase ends with a repo-quality deliverable.

---

## Repository Map

- `00-setup/` — environment, repo template, tools, conventions
- `01-core-dl-transformers/` — PyTorch 2.x + attention/transformers fundamentals
- `02-llm-finetune-posttrain/` — LoRA/PEFT + SFT/DPO (TRL)
- `03-rl-core/` — PPO (from scratch), SAC, RLHF concepts
- `04-agentic-applied/` — agents, tool use, MCP, RAG 2.0, eval & reliability
- `05-capstone/` — “one system that proves you can ship”
- `06-continuations/` — optional extensions for the 4 paths
- `07-advanced-autonomous-systems/` — optional: responsible autonomy systems
- `08-architecture-frontiers/` — optional: cutting-edge model architecture survey + demos
- `templates/` — experiment template, report template, README template
- `resources/` — curated resources (docs, courses, videos, papers)
- `CHECKLIST.md` — what “done” means
- `SCHEDULE.md` — the 4–6 month plan (week-by-week)

---

## Recommended Weekly Rhythm (20–25 hrs/week)

- **8–10h** build/implement (code)
- **4–6h** run experiments + read results
- **3–4h** reading (papers/docs)
- **2–3h** write-up (README, report, notes)

If you can do **30–40h/week**, compress by ~30–40%.  
If you can do **10–12h/week**, expect ~2× longer (still works).

---

## Canonical docs referenced (high-signal)

- PyTorch `torch.compile` tutorial: https://docs.pytorch.org/tutorials/intermediate/torch_compile_tutorial.html
- Hugging Face Accelerate: https://huggingface.co/docs/accelerate/en/index
- Hugging Face PEFT (LoRA): https://huggingface.co/docs/peft/en/index
- Hugging Face TRL (SFT/DPO/GRPO): https://huggingface.co/docs/trl/en/index
- OpenAI Spinning Up (RL): https://spinningup.openai.com/en/latest/
- CleanRL: https://github.com/vwxyzjn/cleanrl
- Stable-Baselines3: https://stable-baselines3.readthedocs.io/
- Model Context Protocol (MCP) spec: https://modelcontextprotocol.io/specification/2025-11-25
- LangGraph docs: https://docs.langchain.com/oss/python/langgraph/overview
- LlamaIndex Agents: https://developers.llamaindex.ai/python/framework/use_cases/agents/
- Promptfoo (prompt testing): https://www.promptfoo.dev/docs/intro/
- Ragas (RAG eval): https://docs.ragas.io/en/stable/
- FAISS: https://faiss.ai/

---

## Quick Start (base deps)

```bash
python -m venv .venv && source .venv/bin/activate
pip install -U pip

# core
pip install -U torch torchvision torchaudio
pip install -U wandb hydra-core rich tqdm ruff black pyright

# transformers / post-training
pip install -U transformers accelerate peft trl datasets evaluate

# RL
pip install -U gymnasium stable-baselines3

# RAG
pip install -U faiss-cpu sentence-transformers rank-bm25
```

> For GTX 1080: you may need CUDA-specific wheels depending on your driver stack.
