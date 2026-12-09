# Who compiled the compiler? Verifying the OCaml bootstrap

- **Source:** Lobsters
- **Rank (today):** #3
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-08 14:27
- **Original:** https://www.lexifi.com/blog/ocaml/ocaml-bootstrap-check/

## Summary

The OCaml compiler is written in OCaml. To build it, you need an OCaml compiler, which presents a chicken-and-egg problem. To sidestep this difficulty, the repository contains a binary version of the OCaml compiler, boot/ocamlc, the “bootstrap compiler”.

## Key Takeaways

- This binary compiler is used to build the current compiler from its source code.
- The bootstrap compiler typically lags behind the current compiler.
- The only requirement is that it should understand the subset of the language used by the current compiler source code.

---
_Auto-generated daily digest entry._
