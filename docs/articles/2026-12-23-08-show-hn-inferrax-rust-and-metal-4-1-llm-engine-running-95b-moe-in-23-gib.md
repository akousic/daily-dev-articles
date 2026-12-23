# Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB

- **Source:** Hacker News
- **Rank (today):** #8
- **Ranking metrics:** HN score 261
- **Published (UTC):** 2026-12-23 13:43
- **Original:** https://github.com/erfanzar/inferrex

## Summary

Inferrax is an inference-only LLM engine and OpenAI/Anthropic server built from scratch in Rust and Metal 4.1. It reads MLX SafeTensors checkpoints directly via read-only mmap — without Python, the MLX runtime, or llama.cpp — and hosts 95B-A7B MoE models in ~23 GiB of unified memory. Apple M5 Max (40-core GPU, 64 GiB, macOS 27.3, Metal 4.1).

## Key Takeaways

- Greedy decoding, 128 output tokens, Mach phys_footprint peak memory.
- Full methodology and reproduction script in BENCHMARKS.md.
- Note Apple Silicon macOS only.

---
_Auto-generated daily digest entry._
