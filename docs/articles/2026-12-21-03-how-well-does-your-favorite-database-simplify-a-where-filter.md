# How well does your favorite database simplify a WHERE filter?

- **Source:** Lobsters
- **Rank (today):** #3
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-21 08:10
- **Original:** https://theconsensus.dev/p/2026/12/13/databases-dont-simplify-where-filters.html?focus=1

## Summary

How well does your favorite database simplify a WHERE filter? We test how well major databases simplify WHERE filters. Even the most popular databases miss the easy cases, and the ones that don't miss the easy cases choke when cases compose.

## Key Takeaways

- Databases don't do a good job statically simplifying WHERE filters.
- For example, a human might read a filter like x > 5 AND x > 3 and see that this can be simplified to x > 5.
- PostgreSQL 19, SQLite 3.55, and MySQL 26.10 don't spot that.

---
_Auto-generated daily digest entry._
