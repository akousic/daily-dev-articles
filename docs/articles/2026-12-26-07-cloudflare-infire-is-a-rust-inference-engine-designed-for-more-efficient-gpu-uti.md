# Cloudflare Infire is a Rust Inference Engine Designed for More Efficient GPU Utilization

- **Source:** InfoQ
- **Rank (today):** #7
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-26 18:43
- **Original:** https://www.infoq.com/news/2026/12/cloudflare-infire-rust-inference/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global

## Summary

Cloudflare open-sourced Infire, a Rust-based LLM inference engine built for Workers AI with the aim to improve GPU utilization, reduce inference costs, and increase throughput without compromising latency. Although Infire does not support the latest LLM architectures, Cloudflare is open-sourcing it as a reference implementation. Cloudflare Infire debuted with support for Llama 3.1-8B, later adding support for Llama 4, Kimi K2.5, and finally Kimi K2.7 Code.

## Key Takeaways

- Benchmarks developed internally for Cloudflare Workers AI showed that, when running Kimi K2.7 Code on machines equipped with eight NVIDIA H200 GPUs, "Infire achieved up to ~44% faster prefill and ~14% faster decode than SGLang 0.5.18" while also reducing time to first token.
- While each new model architecture required significant effort to be supported, Cloudflare explains: The harder work was making the models fast.
- We guided AI agents as they tuned GPU kernels, alternating between code changes and benchmark runs.

---
_Auto-generated daily digest entry._
