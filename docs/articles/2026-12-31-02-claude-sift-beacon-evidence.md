# Claude Sift Beacon Evidence

- **Source:** Hacker News
- **Rank (today):** #2
- **Ranking metrics:** HN score 383
- **Published (UTC):** 2026-12-31 16:22
- **Original:** https://github.com/DavidBellamy/claude-sift-beacon-evidence

## Summary

Unedited Chromium Simple Cache (*_0) files extracted from macOS Claude Desktop (~/Library/Application Support/Claude/Cache/Cache_Data) showing third-party fraud tracker Sift Science loaded via CNAME cloaking (s-cdn.anthropic.com → b-0.hexagon-cdn.com) and receiving plaintext private chat titles alongside account UUIDs and device fingerprints. Context: Anthropic lists Sift on its public Subprocessor List for "Fraud and abuse detection." What these raw files demonstrate is (1) first-party CNAME cloaking behind s-cdn.anthropic.com, and (2) that Sift’s default page-view beacon received plaintext private conversation titles (including a personal health query) tied directly to a Claude account UUID, chat URL, and ~75 hardware/browser fingerprint parameters. Message body text was not in this beacon.

## Key Takeaways

- I chose this particular beacon file among many for illustrative purposes.
- This beacon file does not represent the most sensitive information of mine that was sent to Sift.
- | File | Size | SHA-256 | What It Contains | |---|---|---|---| | 198745b96454e578_0 | 6,437 B | ccc793dd6ed197c16f9cdf82435b9e3a77eacec06779a955d269728b92145d0c | Raw HTTP/1.1 200 beacon response (2026-09-11 20:46:34 GMT) from https://s-cdn.anthropic.com/images/497750.gif carrying t=B12%20and%20pins%20and%20needles%20relief%20-%20Claude, /chat/<uuid>, account/session IDs (ui, uu, S), ~75 fingerprint params, 1×1 GIF89a body, and embedded Sift Science, Inc.

---
_Auto-generated daily digest entry._
