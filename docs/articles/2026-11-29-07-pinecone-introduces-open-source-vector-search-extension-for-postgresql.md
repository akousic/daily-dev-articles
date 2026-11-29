# Pinecone Introduces Open Source Vector Search Extension for PostgreSQL

- **Source:** InfoQ
- **Rank (today):** #7
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-11-29 21:38
- **Original:** https://www.infoq.com/news/2026/11/pinecone-postgresql-vector/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global

## Summary

Pinecone has announced pg_pinecone, an open source PostgreSQL extension that adds vector search to existing pgvector columns without requiring a Pinecone account. Its native engine uses an IVF index with RaBitQ quantization and applies filters during search rather than after candidate retrieval, addressing a limitation of pgvector's HNSW approach for selective queries. Known primarily for its managed vector database for AI applications, Pinecone says that filters are applied during search, avoiding the need to retrieve a larger set of candidates before filtering.

## Key Takeaways

- The extension runs entirely within the local PostgreSQL database.
- Harshita Daddala, staff product manager at Pinecone, and Anthony Mahanna, software engineer at Pinecone, explain how the new extension works: It indexes the vector columns you already have.
- Rather than a graph, its index stores a compact summary of each vector, so search stays fast on a small memory footprint and indexes build quickly.

---
_Auto-generated daily digest entry._
