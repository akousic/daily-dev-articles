# Uncovering Hidden TCP Throttling in the Linux Kernel

- **Source:** Hacker News
- **Rank (today):** #10
- **Ranking metrics:** HN score 335
- **Published (UTC):** 2026-11-30 13:15
- **Original:** https://www.cdn77.com/blog/debugging-nginx-linux-contribution

## Summary

Uncovering Hidden TCP Throttling in the Linux Kernel One day, a customer was complaining about slow download speeds from one of our edge servers. Since the internet is full of unpredictability, complaints like that occasionally happen, but this time, there were no error codes. We couldn't reproduce the issue.

## Key Takeaways

- The only thing we could see was lower traffic on the network interface.
- The strangest part was that it happened randomly, recovered on its own, and it didn't affect all clients connected to that server.
- CDNs are usually built in a multi-layer setup.

---
_Auto-generated daily digest entry._
