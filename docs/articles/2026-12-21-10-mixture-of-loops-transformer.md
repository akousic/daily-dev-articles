# Mixture-of-Loops Transformer

- **Source:** Hacker News
- **Rank (today):** #10
- **Ranking metrics:** HN score 166
- **Published (UTC):** 2026-12-20 22:37
- **Original:** https://arxiv.org/abs/2611.34923

## Summary

Computer Science > Machine Learning [Submitted on 25 Nov 2026] Title:Mixture-of-Loops Transformer View PDF Abstract:Looped Transformers boost expressivity by reusing shared layers across loops, yet at the cost of efficiency. Pushing their expressivity-efficiency frontier requires rethinking the core mechanism connecting adjacent loops: What should be passed as a Transformer loops? We introduce Mixture-of-Loops Transformer (MoLT), whose Mixture-of-Loops Attention (MoLA) uses keys and values (KV) as memory for selective reuse across depths and loops.

## Key Takeaways

- Under loop residual, MoLT-R retains the residual stream and reads local KV across loops for expressivity.
- Under loop KV, MoLT-KV instead restarts from embeddings and reads current-loop local KV with preceding-loop memory KV at earlier positions for efficiency.
- MoLT-KV eliminates same-position cross-loop dependence and, paired with loop forcing for parallel training, unlocks single-traversal Mixture-of-Loops (MoL) decoding beyond the training loop horizon.

---
_Auto-generated daily digest entry._
