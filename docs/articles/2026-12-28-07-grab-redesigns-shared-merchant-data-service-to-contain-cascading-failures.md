# Grab Redesigns Shared Merchant Data Service to Contain Cascading Failures

- **Source:** InfoQ
- **Rank (today):** #7
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-28 23:43
- **Original:** https://www.infoq.com/news/2026/12/grab-merchant-data-resilience/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global

## Summary

Grab has redesigned its shared Merchant Data Service (MDS) to prevent cache failures from overwhelming its database and disrupting dependent applications. The redesign introduces workload-aware admission control, isolated connection pools, circuit breakers, runtime traffic controls, and client-side caching to preserve critical reads while shedding lower-priority traffic during dependency failures. MDS provides merchant information to multiple applications, including outlet operating status, order acceptance settings, and merchant configurations.

## Key Takeaways

- Its cache-aside architecture relies on a database as the source of truth, with Redis serving most read requests.
- When Redis became unreliable, cache reads began timing out and falling back to the database.
- The additional database traffic increased connection pressure and errors, while retries added further load to the degraded system.

---
_Auto-generated daily digest entry._
