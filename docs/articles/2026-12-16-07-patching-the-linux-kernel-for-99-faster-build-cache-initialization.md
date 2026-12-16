# Patching the Linux kernel for 99% faster build cache initialization

- **Source:** Vercel
- **Rank (today):** #7
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-16 22:07
- **Original:** https://vercel.com/blog/patching-the-linux-kernel-for-99-faster-build-cache-initialization

## Summary

We are obsessed with speed at Vercel. That means running fast apps and agent workloads, but it also means deploying code to production as quickly as possible. For example, artifact deployments from the Vercel CLI are measured in milliseconds.

## Key Takeaways

- The faster we turn code into a live URL, the faster you and your agents can verify it and ship it to your users.
- So, over the last 18 months, we have fixated on the performance of our build and deployment infrastructure: - We cut build initialization time by 45% and I/O wait times for file writes by 75%.
- - We cut another 30% by splitting the build cache into parts and downloading them in parallel.

---
_Auto-generated daily digest entry._
