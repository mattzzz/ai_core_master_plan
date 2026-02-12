# Schedule (16–24 weeks)

Designed for **20–25 hrs/week**.

- 30–40 hrs/week → compress to ~12–16 weeks
- 10–12 hrs/week → expand to ~28–36 weeks

## Week-by-week plan

### Week 0 — Orientation & ground rules
- Set up environment + tooling (format/lint/typecheck)
- Create a clean monorepo template (configs, logging, reproducibility)
- Pick tracking: W&B or MLflow

**Deliverable**
- `00-setup/research-template/` runnable baseline with logging + configs

---

## Phase 1 — Modern DL + Transformer Core (Weeks 1–4)

### Week 1 — PyTorch 2.x mastery
**Topics**
- Dataset/Dataloader
- AMP / grad accumulation
- `torch.compile`
- profiling (time + memory)

**Mini-project**
- CIFAR-10 baseline (ResNet18)
- Add AMP + compile + sweeps

**Deliverables**
- `01-core-dl-transformers/week1-cifar-baseline/`
- `reports/week1_training_baseline.md`

### Week 2 — Attention + tiny transformer from scratch
**Topics**
- causal attention + masking
- position embeddings (sinusoidal or RoPE)
- LayerNorm + residuals

**Mini-project**
- Tiny GPT on Shakespeare
- Add KV-cache for faster inference

**Deliverables**
- `01-core-dl-transformers/week2-tiny-transformer/`
- `reports/week2_transformer_from_scratch.md`

### Week 3 — Vision: ViT vs CNN
**Topics**
- patch embedding + CLS token
- inductive bias & optimization

**Mini-project**
- Train small ViT on CIFAR-10
- Compare to ResNet with matched compute

**Deliverables**
- `01-core-dl-transformers/week3-vit-vs-resnet/`
- `reports/week3_vit_vs_resnet.md`

### Week 4 — Hugging Face fluency + LoRA
**Topics**
- transformers + tokenizers
- accelerate
- PEFT (LoRA)
- quantization basics (concepts)

**Main Project #1**
- Fine-tune a 1–3B model via LoRA on a small domain dataset
- Minimal eval set + rubric

**Deliverables**
- `02-llm-finetune-posttrain/project1-lora-finetune/`
- `reports/week4_lora_finetune.md`

---

## Phase 2 — RL Core + RL for LLMs (Weeks 5–8)

### Week 5 — RL foundations
**Topics**
- MDPs, returns, advantage
- policy gradients, actor-critic

**Mini-project**
- REINFORCE baseline on CartPole + value baseline

**Deliverables**
- `03-rl-core/week5-reinforce/`
- `reports/week5_rl_foundations.md`

### Week 6 — PPO from scratch (research-grade)
**Main Project #2**
- PPO + GAE + clipping + entropy bonus
- Evaluate across 3–5 seeds

**Deliverables**
- `03-rl-core/project2-ppo-from-scratch/`
- `reports/week6_ppo.md`

### Week 7 — Modern RL: SAC
**Mini-project**
- Train SAC on continuous control task
- Compare PPO vs SAC stability/sensitivity

**Deliverables**
- `03-rl-core/week7-sac/`
- `reports/week7_sac_vs_ppo.md`

### Week 8 — RL for LLMs: SFT + DPO (TRL)
**Main Project #3**
- Build toy preference dataset
- Train SFT model
- Train DPO model
- Compare + analyze

**Deliverables**
- `02-llm-finetune-posttrain/project3-sft-dpo/`
- `reports/week8_dpo.md`

---

## Phase 3 — Applied AI Core (Weeks 9–12)

### Week 9 — Model fluency + multi-model harness
**Mini-project**
- Model playground: compare 2–3 models/providers (or local)
- Track latency, cost estimate, quality

**Deliverables**
- `04-agentic-applied/week9-model-playground/`

### Week 10 — Agent patterns (planner/executor + reflection)
**Main Project #4**
- Planner-executor agent with tool use
- Reflection + retries
- Structured outputs (JSON schema)

**Deliverables**
- `04-agentic-applied/project4-planner-executor-agent/`

### Week 11 — MCP server
**Main Project #5**
- MCP server (sandboxed file + DB tool)
- Permissions + audit logs

**Deliverables**
- `04-agentic-applied/project5-mcp-server/`

### Week 12 — RAG 2.0
**Main Project #6**
- Hybrid retrieval (BM25 + embeddings)
- Reranking
- citations
- evaluation harness + failure-case log

**Deliverables**
- `04-agentic-applied/project6-rag-2/`

---

## Phase 4 — Reliability & Synthesis (Weeks 13–16)

### Week 13 — Prompt/agent evaluation harness (CI)
**Main Project #7**
- 50+ test cases
- schema validation
- regression testing
- integrate promptfoo or a custom harness

**Deliverables**
- `04-agentic-applied/project7-eval-harness/`

### Week 14 — Observability + guardrails
- tracing (LangSmith or custom)
- prompt injection defenses
- tool input validation

**Deliverables**
- upgrade prior projects with observability

### Week 15 — Multi-agent systems
**Mini-project**
- manager-worker / specialist pattern
- shared memory store
- measure cost blowups + failure modes

**Deliverables**
- `04-agentic-applied/week15-multi-agent/`

### Week 16 — Capstone (ship one product-quality system)
**Capstone options**
- AI Research Assistant (search + cite + report)
- AI Startup Co-founder (market research + strategy)
- AI Code Review Agent (PR review + tests + security)
- AI Product Analyst (feedback → insights → actions)

**Deliverables**
- `05-capstone/`
- demo + README + evaluation report
