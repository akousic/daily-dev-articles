# I built an LLM where Gemini 4 wrote the initial weights as code

- **Source:** Hacker News
- **Rank (today):** #2
- **Ranking metrics:** HN score 493
- **Published (UTC):** 2026-11-30 13:00
- **Original:** https://weights-as-code.pages.dev/

## Summary

Independent Researcher An LLM writes the program that fills 97% of a language model's stored weights with corpus statistics, with no gradient step. Gradient descent trains only a 103M-parameter network on top, and the model supports continual knowledge updates without training. Abstract Weight-space programming (WSP) is the idea that a frontier LLM can read and write the weights of a neural network directly, without gradient descent.

## Key Takeaways

- So far, however, WSP has been limited to small networks or to sparse edits of existing models, and it has not been used to build a language model from scratch.
- We instead have an LLM write a compiler that builds the model's initial weights.
- The compiler turns 31.8B tokens of corpus statistics into a 7.96 GiB bank of sparse tables, over 97% of the model's stored bytes, without a single gradient step.

---
_Auto-generated daily digest entry._
