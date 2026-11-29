# FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have

- **Source:** Hacker News
- **Rank (today):** #10
- **Ranking metrics:** HN score 213
- **Published (UTC):** 2026-11-29 06:58
- **Original:** https://arxiv.org/abs/2609.37693

## Summary

Computer Science > Distributed, Parallel, and Cluster Computing [Submitted on 29 Sep 2026] Title:FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have View PDF HTML (experimental) Abstract:Ozaki scheme II emulates FP64 matrix products with INT8 ones through residues modulo pairwise coprime moduli, and variants for FP8 and FP4 have followed. We treat these schemes as one family and pose the choice of a scheme as a combinatorial program that minimizes the number of low-precision GEMMs. Given, for each modulus, a finite set of ways to compute products modulo it from low-precision GEMMs, we find the choice of moduli and ways with the fewest GEMMs, for any format, accumulator and inner dimension, and derive lower bounds on the GEMM count over the whole family.

## Key Takeaways

- Applied to the formats of current GPUs, the method gives the first FP6 schemes, an FP8 scheme with fewer GEMMs than any previous one, and an FP4 scheme that the bounds show needs the fewest GEMMs of any scheme in the family whose moduli lie in a stated range.
- Implemented on three Blackwell GPUs, the INT8, FP8 and FP4 schemes run faster than native FP64, up to 83x on B300.
- Additional Features References & Citations Loading...

---
_Auto-generated daily digest entry._
