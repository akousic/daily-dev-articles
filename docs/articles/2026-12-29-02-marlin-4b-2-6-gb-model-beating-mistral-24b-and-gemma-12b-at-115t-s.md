# Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s

- **Source:** Hacker News
- **Rank (today):** #2
- **Ranking metrics:** HN score 353
- **Published (UTC):** 2026-12-29 15:45
- **Original:** https://github.com/simeronAI/marlin

## Summary

Live Demo | Colab | Models | Benchmarks | Quick Start | Architecture | Paper 1 | Citation License: Apache-2.0 | Paper: arXiv:2612.39723 | Models: Hugging Face Marlin (marlin-kv) is the official PyTorch library, evaluation suite, and open-weight model family for Marlin: Recurrent KV Memory for Looped Language Models by Konstantinos Sarantinos and Gregory Sarantinos (Simeron Technologies). - Marlin-4B (2.6 GB, trained on Qwen3.5-4B, 256K context): 66.0% 6-exam average at 114.9 tok/s on Apple M4 Max, leading all <= 4 GB models and beating Devstral Small 2 24B, Ministral 3 (3B, 8B, 14B), Gemma 4 E2B (5B total), Phi-4 14B, Qwen3-8B, and base Qwen3.5-4B. - Marlin-4B-Dory (trained on NVIDIA Dory 2.0-4B, zero external teacher): 100% pure self-distillation lifting fast K=2 MATH-500 from 21.4% to 70.0% (+48.6 pp) and 6-exam avg from 51.8% to 61.1%.

## Key Takeaways

- - Marlin-9B (5.3 GB, trained on Qwen3.5-9B): Drop-in k=1 weights reaching 62.1% GPQA Diamond (+12.6 pp vs.
- base 9B), 90.8% HumanEval, and 93.2% GSM8K at 2.6x faster decode.
- - Zero extra parameters and raw logs included: Every table and chart traces directly to raw JSON files in eval_results/.

---
_Auto-generated daily digest entry._
