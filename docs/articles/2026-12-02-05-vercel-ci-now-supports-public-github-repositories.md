# Vercel CI now supports public GitHub repositories

- **Source:** Vercel
- **Rank (today):** #5
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-02 12:21
- **Original:** https://vercel.com/changelog/vercel-ci-now-supports-public-github-repositories

## Summary

Vercel CI now supports public GitHub repositories. Setup and task configuration work the same way as for private repositories. From a local clone of your repository, run: vercel ci enable Enable Vercel CI for the repository.

## Key Takeaways

- In turbo.json, tag the tasks you want to run in Vercel CI: { "tasks": { "build": { "dependsOn": ["^build"] }, "test": { "dependsOn": ["^build"], "tags": ["ci"] } }} Tag test for CI and declare the builds it depends on.
- On each push, Vercel CI runs affected, uncached tasks tagged ci and any dependencies they need.
- It reuses cached results and skips unaffected tasks.

---
_Auto-generated daily digest entry._
