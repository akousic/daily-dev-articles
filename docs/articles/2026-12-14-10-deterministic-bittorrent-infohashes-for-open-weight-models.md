# Deterministic BitTorrent Infohashes for Open-Weight Models

- **Source:** Hacker News
- **Rank (today):** #10
- **Ranking metrics:** HN score 274
- **Published (UTC):** 2026-12-13 14:26
- **Original:** https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md

## Summary

Help keep open-weight models free: install with uv tool install pirateface and seed with pirateface seed --budget 10GiB. This standard makes independent tools produce the same torrent from the same model folder. A torrent is identified by its infohash, a hash of its info dictionary.

## Key Takeaways

- BEP 47 (padding files) and BEP 52 (BitTorrent v2) leave room for choices inside info, and tools differ on piece size, file order, pad file names, and layout.
- Two compliant tools can therefore pack the same folder into different infohashes.
- Peers on one infohash do not find peers on the other, so the swarm splits and each half has fewer seeders.

---
_Auto-generated daily digest entry._
