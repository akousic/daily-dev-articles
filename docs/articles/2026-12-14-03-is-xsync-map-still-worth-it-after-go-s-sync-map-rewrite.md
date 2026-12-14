# Is xsync.Map Still Worth It After Go's sync.Map Rewrite?

- **Source:** Lobsters
- **Rank (today):** #3
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-13 14:19
- **Original:** https://puzpuzpuz.dev/is-xsync-map-still-worth-it-after-go-s-sync-map-rewrite

## Summary

Is xsync.Map Still Worth It After Go's sync.Map Rewrite? Ever since Go 1.24 quietly replaced the internals of sync.Map with internal/sync.HashTrieMap, a fair question has come up: is xsync.Map still faster, or has the standard library caught up? The short answer is that the new sync.Map is a massive improvement over the old one, and it is genuinely good now.

## Key Takeaways

- At the same time, xsync.Map is still noticeably faster across integer keys, string keys, and map sizes from 16 to 100,000 entries, uses 2.2x–3.2x less memory once populated, and offers an API that sync.Map still cannot match.
- I expanded xsync's comparison benchmarks on Go 1.27.5 - covering xsync.Map, sync.Map, and a sync.RWMutex-guarded built-in map - and documented the full results here.
- Here is the short version.

---
_Auto-generated daily digest entry._
