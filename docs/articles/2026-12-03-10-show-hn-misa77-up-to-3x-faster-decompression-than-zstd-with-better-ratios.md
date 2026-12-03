# Show HN: misa77 – Up to 3x faster decompression than zstd, with better ratios

- **Source:** Hacker News
- **Rank (today):** #10
- **Ranking metrics:** HN score 168
- **Published (UTC):** 2026-12-03 08:07
- **Original:** https://github.com/welcome-to-the-sunny-side/misa77/tree/main

## Summary

misa77 is an LZ-based compressor that targets the write-once, read-many niche. In particular, it aims to satisfy the following criteria: - Extremely high decompression throughput (single-threaded and in-memory). - Good compression ratios relative to decode throughput.

## Key Takeaways

- For reference, misa77 levels that correspond to LZ4 and zstd-class ratios decode roughly 2 times faster than their counterparts.
- - Constant memory use during compression, regardless of input size.
- Slow compression is the obvious tradeoff that we make to achieve the above.

---
_Auto-generated daily digest entry._
