# Evolution strategies at scale: LLM fine-tuning beyond reinforcement learning

- **Source:** Hacker News
- **Rank (today):** #9
- **Ranking metrics:** HN score 197
- **Published (UTC):** 2026-12-11 17:12
- **Original:** https://arxiv.org/abs/2509.24372

## Summary

Computer Science > Machine Learning [Submitted on 29 Sep 2025 (v1), last revised 14 Jul 2026 (this version, v3)] Title:Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning View PDF HTML (experimental) Abstract:Fine-tuning large language models (LLMs) for downstream tasks is an essential stage of modern AI deployment. Reinforcement learning (RL) has emerged as the dominant fine-tuning paradigm, underpinning many state-of-the-art LLMs. In contrast, evolution strategies (ES) has largely been overlooked due to the widespread belief that it does not scale to modern model sizes.

## Key Takeaways

- This paper overturns this assumption by demonstrating the first successful application of ES to full-parameter fine-tuning of LLMs at the billion-parameter scale, without dimensionality reduction.
- ES can indeed search over extremely high-dimensional parameter spaces and outperform established RL implementations across multiple axes, including improved tolerance to long-horizon and delayed rewards, robustness across diverse base LLMs, reduced susceptibility to reward hacking, and improved training stability.
- These findings suggest that ES is not merely a viable alternative to RL, but a fundamentally different and powerful backpropagation-free post-training paradigm that opens a new direction for LLM fine-tuning beyond current RL-based approaches.

---
_Auto-generated daily digest entry._
