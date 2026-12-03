# Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth

- **Source:** Hacker News
- **Rank (today):** #1
- **Ranking metrics:** HN score 943
- **Published (UTC):** 2026-12-02 21:26
- **Original:** https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html

## Summary

Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth Jason A. Donenfeld jason at zx2c4.com Wed Dec 2 21:05:49 UTC 2026 Hey folks, If you've been following the Internet lately, I'm sure you've noticed the recent chatter [1] about mathematical advances via AI that might impact cryptographic security. I wanted to email you all to let you know that the WireGuard Project is aware of this, and is actively charting a path forward.

## Key Takeaways

- Firstly, it seems this is as good of a time as any to mention that WireGuard has a 256-bit pre-shared key option.
- If you have the ability to use this, and you're worried about the implications of the various advances being made, you might consider using it.
- If you can actually pre-share a key over a secure offline means, the security of the WireGuard protocol comes down to breaking that 256-bit ChaCha20 key, which isn't going to happen, rather than any asymmetric primitive.

---
_Auto-generated daily digest entry._
