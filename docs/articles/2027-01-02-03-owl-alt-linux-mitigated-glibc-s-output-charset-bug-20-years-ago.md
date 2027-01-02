# Owl/ALT Linux mitigated glibc's OUTPUT_CHARSET bug 20 years ago

- **Source:** Lobsters
- **Rank (today):** #3
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2027-01-02 08:21
- **Original:** https://www.openwall.com/lists/oss-security/2026/12/31/4

## Summary

| | | Follow @Openwall on Twitter for new release announcements and other news | Message-ID: <20261231063315.GA20987@openwall.com> Date: Thu, 31 Dec 2026 07:33:15 +0100 From: Solar Designer <solar@...nwall.com> To: oss-security@...ts.openwall.com Cc: Özgün Kültekin <ozgun@...efield.co>, "Dmitry V. Levin" <ldv@...linux.org>, Gleb Fotengauer-Malinovskiy <glebfm@...linux.org> Subject: Re: The GNU C Library security advisories update for 2026-12-08 On Tue, Dec 29, 2026 at 08:52:39PM +0000, Sam James wrote: > Siddhesh Poyarekar <siddhesh.poyarekar@...il.com> writes: > > > The following security advisories have been published: > > > > GLIBC-SA-2026-0033 > > ================== > > > > Privilege escalation in AT_SECURE programs using OUTPUT_CHARSET > > environment variable > > > > The OUTPUT_CHARSET environment variable is not sanitized and is passed > > to AT_SECURE programs in the GNU C Library versions from 2.2 to 2.44, > > which may allow an attacker to pass a crafted value for the environment > > variable, resulting in a privilege escalation. > > > > The attacker must have access to influence the environment on the target > > system to exploit this, and must also have access to execute standard > > setuid programs on that system.

## Key Takeaways

- > > > > CVE-Id: CVE-2026-136270 > > Public-Date: 2026-12-08 > > Vulnerable-Commit: c90a2db6e0c4661091a9c5b1454a9beffc611e9e > > (glibc-2.1.9000-385) > > Fix-Commit: 360590d3b2339f1418e82806c334a3dffc7313e7 (2.45) > > CVSS: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H - 7.8 > > Reported-By: ozgun kultekin, wakefield (wakefield.co) > > The writeup for this one is now available: > https://wakefield.co/research/glibc-local-privilege-escalation Dmitry V.
- Levin patched this for Owl and ALT Linux over 21 years ago: https://github.com/openwall/Owl/commit/03b1fd005496961bd951c3e794861884455e61ca commit 03b1fd005496961bd951c3e794861884455e61ca Author: Dmitry V.
- Levin <ldv@...linux.org> Date: Sun May 15 19:44:16 2005 +0000 - Reworked sanitize-env patch to take into account AT_SECURE value of the auxiliary vector in addition to AT_*ID values.

---
_Auto-generated daily digest entry._
