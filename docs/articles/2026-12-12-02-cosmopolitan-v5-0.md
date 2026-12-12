# Cosmopolitan v5.0

- **Source:** Hacker News
- **Rank (today):** #2
- **Ranking metrics:** HN score 240
- **Published (UTC):** 2026-12-11 23:10
- **Original:** https://github.com/jart/cosmopolitan/releases/tag/5.0.0

## Summary

Repository navigation Cosmopolitan Libc makes C/C++ a build-once run-anywhere language, like Java, except it doesn't need an interpreter or virtual machine. Instead, it reconfigures stock GCC and Clang to output a POSIX-approved polyglot format that runs natively on Linux + Mac + Windows + FreeBSD + OpenBSD 7.3 + NetBSD + BIOS with the best performance and reliability. This release elevates the quality of cosmo significantly.

## Key Takeaways

- For starters, it fixes one of our most embarrassing historical quirks, of using errno values that are symbolic rather than constants.
- Therefore our changes to the C/C++ language for switching on case symbol: will no longer be necessary and will be removed in the next release.
- We now have thread scalable malloc() and realloc() functions, thanks to our new restartable sequence dlmalloc wrapper and clever cosmo_mremap() tricks across OSes.

---
_Auto-generated daily digest entry._
