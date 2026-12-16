# Researcher releases iOS zero-day after no response from Apple

- **Source:** Hacker News
- **Rank (today):** #1
- **Ranking metrics:** HN score 2035
- **Published (UTC):** 2026-12-15 16:03
- **Original:** https://github.com/lostfnm/hotd0g

## Summary

Hotd0g is a sandbox escape for iOS 15.0 to 27.3 (RC). (Note: as of writing, Hotd0g is a 0 day. This section will be updated once it is finally fixed.) Hotd0g can read and write the following roots and anything mobile owned under them (excluding Keychain, TCC and live Health): - /private/var/mobile/Containers - /private/var/mobile/Media - /private/var/mobile/Library siriactionsd coordinates running and syncing of shortcuts created in the Shortcuts application, among other Shortcuts-related auxiliary tasks.

## Key Takeaways

- It runs as mobile but has a bunch of sandbox exceptions and exposes an XPC interface.
- It looked interesting enough so I decided to spend some of my time and tokens on it.
- In the following I'll describe what I found while exploring VoiceShortcuts and how I managed to chain it with another bug in PhotosFileProvider to largely improve its impact.

---
_Auto-generated daily digest entry._
