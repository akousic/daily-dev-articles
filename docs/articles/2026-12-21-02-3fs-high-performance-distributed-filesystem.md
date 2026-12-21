# 3FS: High Performance Distributed Filesystem

- **Source:** Hacker News
- **Rank (today):** #2
- **Ranking metrics:** HN score 294
- **Published (UTC):** 2026-12-20 18:22
- **Original:** https://github.com/deepseek-ai/3fs

## Summary

Note Compared with main, this vnext branch adds erasure coding (EC) support and a dedicated KVCache client. Whereas KVCache was previously stored as regular files, the new client accesses the storage service directly via its chunk API. The Fire-Flyer File System (3FS) is a high-performance distributed file system designed to address the challenges of AI training and inference workloads.

## Key Takeaways

- It leverages modern SSDs and RDMA networks to provide a shared storage layer that simplifies development of distributed applications.
- Key features and benefits of 3FS include: - Performance and Usability - Disaggregated Architecture: Combines the throughput of thousands of SSDs and the network bandwidth of hundreds of storage nodes, enabling applications to access storage resources in a locality-oblivious manner.
- - Strong Consistency: Implements Chain Replication with Apportioned Queries (CRAQ) for strong consistency, making application code simple and easy to reason about.

---
_Auto-generated daily digest entry._
