# Unprivileged users can hijack TCP ports on Linux kernels since 4.11

- **Source:** Hacker News
- **Rank (today):** #2
- **Ranking metrics:** HN score 430
- **Published (UTC):** 2026-12-07 21:06
- **Original:** https://www.openwall.com/lists/oss-security/2026/12/07/3

## Summary

| | | Follow @Openwall on Twitter for new release announcements and other news | Message-ID: <20261207201113.10424-1-juanagusnicco@gmail.com> Date: Mon, 7 Dec 2026 15:11:13 -0500 From: Juan Agustin Niccolini <juanagusnicco@...il.com> To: oss-security@...ts.openwall.com Subject: CVE-2026-143532: Linux TCP port hijack by unprivileged users (4.11 to 7.4-rc3, any configuration) Hello everyone, I am writing to inform you about CVE-2026-143532, a vulnerability in the Linux kernel TCP implementation that allows unprivileged users to hijack ports belonging to other users. The flaw was introduced in v4.11 (2017) by a performance optimization that skipped conflict checks under certain circumstances; the fix keeps the optimization and is available on all supported stable releases. A deterministic proof of concept of the attack is available below.

## Key Takeaways

- All unpatched kernels are affected no matter the configuration they use.
- Impact ------ An unprivileged user, process, or sandboxed app can hijack a port in use by another process and get all of its traffic.
- No special configuration is needed to be vulnerable.

---
_Auto-generated daily digest entry._
