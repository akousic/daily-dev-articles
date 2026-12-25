# My vibe-coded Go WiFi supplicant gets me online

- **Source:** Lobsters
- **Rank (today):** #3
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-25 02:41
- **Original:** https://michael.stapelberg.ch/posts/2026-12-25-gokrazy-wifi-vibe-supplicant/

## Summary

Table of contents gokrazy is my Linux-based Go appliance platform for the Raspberry Pi and other computers (PCs, Cloud VMs, other single-board computers, …). On top of this platform, I have built and am running projects like router7, which runs my 25 Gbit/s FTTH connection, or scan2drive to digitize my incoming paper mail, or regelwerk which orchestrates my smart home automation devices with a few Go loops on top of MQTT. For a long time, WiFi support was a gap on gokrazy: because all software (except for the Linux kernel itself) is written in Go, parts of the Linux stack that required C software were not usable.

## Key Takeaways

- In this blog post, I want to tell you about how the community originally made WiFi work (❤️) and how coding agents can be used to implement a more durable solution (more WiFi standards, more device support) from now on.
- gokrazy WiFi history When I started the project back in March 2017, I figured encrypted WiFi support was impossible without using C software: the Linux WiFi stack requires a “wireless supplicant” in userspace, meaning a program which implements the gnarly bits related to cryptographic key exchange.
- At that time, the only existing open source supplicants I could find were projects like iwd or wpa_supplicant and after exploring them for a while I concluded that supplicants are too complex (gokrazy issue #13) to re-implement from scratch in Go.

---
_Auto-generated daily digest entry._
