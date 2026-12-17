# Linux privilege escalation on every kernel from v4.20

- **Source:** Hacker News
- **Rank (today):** #1
- **Ranking metrics:** HN score 607
- **Published (UTC):** 2026-12-17 00:04
- **Original:** https://seclists.org/oss-sec/2026/q4/1214

## Summary

oss-sec mailing list archives CVE-2026-145930 "Dirty Wrap": Linux privilege escalation on every kernel from v4.20 (2018) to v7.4-rc6 From: Juan Agustin Niccolini <juanagusnicco () gmail com> Date: Wed, 16 Dec 2026 12:22:28 -0500 Hello everyone, I am writing to inform you about CVE-2026-145930, "Dirty Wrap", a vulnerability in kTLS (the Linux TLS module) that allows any unprivileged user to escalate privileges to root by overwriting the page cache of any file they can only read. The exploit linked below was confirmed effective in the 6 major distros with their default configuration unmodified. All supported stable branches are affected and a fix was shipped for each of them on 2026-12-14.

## Key Takeaways

- Impact ------ Unprivileged user -> host root (6 confirmed distros, list linked below) Container -> host root at most, lateral movement between containers at least (Ubuntu 22.04, 24.04, and SLES 16.1) At least Ubuntu 22.04, 24.04 and SLES 16.1 on AWS load the module at boot or at login, making it reachable inside containers.
- Affected versions ----------------- Introduced in v4.20 (2018-12-23) with commit d829e9c4112b52f4f00195900fd4c685f61365ab Fixed in v7.4-rc6 (2026-12-06) with commit 80a141905909ae1f46938180e7fb8c7291363c9a The fix is available in stable releases 6.1.195, 6.6.165, 6.12.122, 6.18.68, and 7.3.9.
- Source: kernel.org CNA - https://lore.kernel.org/linux-cve-announce/2026121619-CVE-2026-145930-41d3@gregkh/T/#u Note that distribution kernels can be affected outside this range.

---
_Auto-generated daily digest entry._
