# BYOK teams on AI Gateway can now use their own keys for fallback

- **Source:** Vercel
- **Rank (today):** #6
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-02 12:21
- **Original:** https://vercel.com/changelog/byok-teams-on-ai-gateway-can-now-use-their-own-keys-for-fallback

## Summary

Teams that bring their own provider keys (BYOK) on AI Gateway can now fall back to their own keys instead of Vercel keys. By default, if a request on your provider keys fails, AI Gateway retries it on Vercel keys. You can now turn off fallback to Vercel keys so that failed requests retry only on your own keys.

## Key Takeaways

- You can now choose to use your own keys for fallback requests.
- For teams with strict compliance requirements, such as HIPAA, or provider agreements that keep all usage on their own accounts, this lets them use AI Gateway as one API across every provider, without sending a single request through Vercel keys.
- When you turn off fallback to Vercel keys, AI Gateway will try your keys for the model's other providers, then any fallback models you've configured (also on your own keys).

---
_Auto-generated daily digest entry._
