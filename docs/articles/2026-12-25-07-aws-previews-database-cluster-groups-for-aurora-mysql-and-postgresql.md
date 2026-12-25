# AWS Previews Database Cluster Groups for Aurora MySQL and PostgreSQL

- **Source:** InfoQ
- **Rank (today):** #7
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-25 19:41
- **Original:** https://www.infoq.com/news/2026/12/aurora-database-cluster-groups/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global

## Summary

AWS recently introduced Database Cluster Groups in preview for Aurora MySQL and PostgreSQL, allowing multiple independent database clusters to be managed as a single group. The feature coordinates upgrades, maintenance, telemetry, and backups, including point-in-time recovery across clusters. A database cluster optionally includes a managed router that exposes a single endpoint and directs queries to the appropriate cluster based on data placement metadata, as well as a data mover that supports online migration of tables and schemas between clusters with atomic cutover.

## Key Takeaways

- Abhinav Dhandh, product leader at AWS, explains: You can adopt the capabilities incrementally: start by grouping clusters for coordinated operations and consistent recovery, then optionally enable the router and the data mover for the applications that need them.
- Source: AWS blog Applications use standard database drivers to connect to the router, as they would with an Aurora MySQL or PostgreSQL endpoint.
- Adoption requires only a connection string change, with no application rewrite, while member clusters remain directly accessible.

---
_Auto-generated daily digest entry._
