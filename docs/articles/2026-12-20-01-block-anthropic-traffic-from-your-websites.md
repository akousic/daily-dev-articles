# Block Anthropic traffic from your websites

- **Source:** Hacker News
- **Rank (today):** #1
- **Ranking metrics:** HN score 1063
- **Published (UTC):** 2026-12-20 12:37
- **Original:** https://github.com/LEXUGE/robotic

## Summary

Block known Anthropic source networks (registered ASNs and published crawler/service addresses) with nftables or Cloudflare. From https://github.com/the-shop/mitnc/tree/main#why-this-exists On December 18, 2026, Anthropic announced (Expanding our safeguards on AI research) that starting with its next Opus model it will block public users from conducting LLM pretraining research (pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes) and cap released models' AI R&D capabilities — while keeping its own internal research models uncapped. Public builders should not have to donate code, research, benchmarks, or prose to a lab that restricts public AI R&D while keeping its own internal research models unrestricted.

## Key Takeaways

- Review anthropic.nft, then load it: sudo nft --check --file anthropic.nft sudo nft --file anthropic.nft This replaces only inet block_anthropic, leaving other tables intact.
- It filters all host-input ports/protocols, including replies from blocked addresses, but not forwarded traffic.
- Keep a rollback path.

---
_Auto-generated daily digest entry._
