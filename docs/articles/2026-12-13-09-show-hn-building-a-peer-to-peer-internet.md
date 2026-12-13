# Show HN: Building a peer to peer "internet"

- **Source:** Hacker News
- **Rank (today):** #9
- **Ranking metrics:** HN score 225
- **Published (UTC):** 2026-12-12 10:35
- **Original:** https://github.com/plainprince/pwb

## Summary

A serverless web with native decentralized search and optional identifiability. Indexing, ranking, verification, and domain allocation are all done by the network itself, sharded across nodes. Browse official built-in pages on .plain and publish unofficial .pwb sites, with built-in decentralized search and domain registration — powered by Rust.

## Key Takeaways

- PlainWeb has no built-in bootstrap list.
- For a stranger to join from anywhere on the public internet, they fetch the signed join descriptor (deploy/join.json) and dial a seed (a long-running pwb-node with a public address).
- That descriptor is now live: it lists 1 seed and is signed by 137b303838f79e03eda3f26b4c62838d8c1cfca00ec6c113a0c89183f6add60a, so pwb-node with no flags joins the public seed automatically.

---
_Auto-generated daily digest entry._
