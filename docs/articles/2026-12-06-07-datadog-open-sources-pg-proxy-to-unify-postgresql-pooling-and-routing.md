# Datadog Open-Sources PG Proxy to Unify PostgreSQL Pooling and Routing

- **Source:** InfoQ
- **Rank (today):** #7
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-06 21:44
- **Original:** https://www.infoq.com/news/2026/12/datadog-pg-proxy/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global

## Summary

Datadog has open-sourced PG Proxy, a PostgreSQL proxy and transaction-level connection pooler in Go. This tool enables platform teams to manage connection pooling, routing, and destinations in one unified solution, rather than relying on separate tools. PG Proxy operates in front of thousands of PostgreSQL hosts and hundreds of logical clusters.

## Key Takeaways

- Before the project, Datadog applications reached PostgreSQL through a mix of direct connections and combinations of PgBouncer for pooling, HAProxy for load balancing and traffic shifting, and Envoy for discovery and health checks.
- That split left separate configurations, metrics, and scaling knobs, and made migrations harder because DNS, proxy settings, and application endpoints had to move together.
- PG Proxy consolidates pooling and routing into a common access layer so destinations can change while clients keep the same proxy endpoint and database name.

---
_Auto-generated daily digest entry._
