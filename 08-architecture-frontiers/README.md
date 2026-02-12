# Frontier Model Architectures (Concept + Practical Demos)

You do NOT need to master all of these to ship applied AI.
But knowing them helps you:
- talk to researchers credibly
- pick the right tools
- understand where the field is going

This module is split into:
- **Conceptual mastery** (what/why)
- **Tiny practical demos** (where feasible on your hardware)

---

## 1) State Space Models (SSMs) — e.g., S4, Mamba
**Why it matters**
- long sequence efficiency
- memory-friendly scaling

**Learn**
- recurrence / state-space intuition
- how they differ from attention

**Practical**
- run an open SSM implementation on a small sequence task
- compare speed/memory vs attention baseline

---

## 2) RWKV (hybrid RNN/Transformer)
**Why it matters**
- streaming-friendly
- efficient long context behaviors

**Practical**
- run inference + small fine-tune (if feasible)
- compare throughput and memory

---

## 3) Mixture of Experts (MoE)
**Why it matters**
- sparse activation → larger models at lower inference cost
- routing + load balancing issues

**Practical**
- implement a tiny MoE MLP layer
- visualize routing distribution
- measure training stability

---

## 4) Efficient Attention / Kernels
**Concept**
- attention is bandwidth/memory bound
- flash attention is an optimization

**Practical**
- profile attention memory usage
- explore xFormers/FlashAttention if available

---

## 5) Retrieval-augmented architectures
**Concept**
- not just RAG outside the model
- retrieval baked into training/inference workflows

**Practical**
- compare naive RAG vs reranked hybrid RAG (Project 6)
- add context compression step

---

## 6) Diffusion + Flow variants (optional)
- consistency models
- rectified flow / flow matching (conceptual)

---

## 7) World Models / Model-based RL
**Why it matters**
- autonomy + embodied AI
- planning with simulated rollouts

**Practical**
- build a simple latent dynamics model on a toy env
- compare to model-free baseline (PPO/SAC)

---

## How deep should you go?
- Applied engineer: conceptual + 1–2 demos
- Research engineer: implement one line of work more deeply
