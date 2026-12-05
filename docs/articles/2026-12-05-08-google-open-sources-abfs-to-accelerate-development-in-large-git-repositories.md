# Google Open-Sources ABFS to Accelerate Development in Large Git Repositories

- **Source:** InfoQ
- **Rank (today):** #8
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-05 21:49
- **Original:** https://www.infoq.com/news/2026/12/google-abfs-large-git-repos/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global

## Summary

Recently released on GitHub, Google ABFS (Another Build File Service) aims to accelerate development on large Git repositories by reducing checkout and build times. Originally developed to speed up Android builds, ABFS is being extended to work with Bazel and Chromium. According to Google, ABFS grants significant improvements on Android's codebase, reducing checkout times from ~36 minutes to under 8 seconds and full build times from ~80 minutes to just over 2 minutes.

## Key Takeaways

- ABFS makes building Android fast by replacing massive local source checkouts with a virtual, content-addressable filesystem (CASFS).
- ABFS streams files on demand only when a build actually touches them and utilizes shared build caching to help eliminate redundant downloads and compilation.
- Beyond checkout and build speedups, ABFS enables parallel agentic workflows, which often requires duplicating substantial amount of work and improves shared cache reuse across CI and developers workspaces.

---
_Auto-generated daily digest entry._
