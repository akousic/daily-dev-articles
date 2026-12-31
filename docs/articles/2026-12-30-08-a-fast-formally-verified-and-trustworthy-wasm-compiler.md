# A fast, formally verified, and trustworthy Wasm compiler

- **Source:** Hacker News
- **Rank (today):** #8
- **Ranking metrics:** HN score 197
- **Published (UTC):** 2026-12-30 07:55
- **Original:** https://arxiv.org/abs/2612.42643

## Summary

Computer Science > Programming Languages [Submitted on 26 Dec 2026] Title:A fast, formally verified, and trustworthy Wasm compiler View PDF HTML (experimental) Abstract:We describe Unute, the first formally verified WebAssembly (Wasm) compiler. Wasm is widely used as an intermediate language for isolation: systems ranging from Firefox to Akamai's serverless platform simply compile untrusted code to Wasm (before compiling to native code) to get isolation "for free". Alas, the recent flurry of AI-driven vulnerability reports has not spared the Wasm ecosystem: toolchains like Wasmtime release security patches almost weekly.

## Key Takeaways

- Rather than chasing bugs, we address correctness at the source: we implement Unute in Rocq and, like recent verification efforts, use AI agents to develop its proof.
- Unlike these efforts, however, we write the specifications ourselves.
- Our initial attempt took a wholly agent-driven approach and produced a compiler with a mechanically checked 100KLOC proof that passed all Wasm specification tests, but whose seemingly reasonable specifications were subtly wrong.

---
_Auto-generated daily digest entry._
