# Bend 2: A New Fast Language for LLMs With Lean-Like Proofs That Compiles Seamlessly to CPUs and GPUs

- **Source:** InfoQ
- **Rank (today):** #7
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-27 18:46
- **Original:** https://www.infoq.com/news/2026/12/bend-formal-autoresearch-loops/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global

## Summary

Victor Taelin, a functional programming researcher, presented Bend 2 at the SF Lean Meetup. Bend 2 is a Python-like language with automatic parallelism that compiles straight to native machine code or GPU kernels with minimal engineering effort, e.g., no threads, locks, mutexes, CUDA, Metal abstractions in the code. Taelin focused in his talk on a concrete developer promise: writing ordinary high-level code once and letting the compiler target both CPUs and GPUs without using low-level concurrency and hardware abstractions, or manually managing memory.

## Key Takeaways

- The compiler produces executables that can run at C-like speed, with no garbage-collection pauses.
- In Taelin’s self-reported 16-program benchmark, Bend averaged 3.62 seconds, close to C (2.78 seconds) and faster than Lean (6.54 seconds) and TypeScript (7.33 seconds).
- The exact same Game of Life source code dropped from 7.80 seconds on 1 core to 0.65 seconds on 16 cores on an M4 Max (and 0.063 seconds on the GPU in upstream benchmarks).

---
_Auto-generated daily digest entry._
