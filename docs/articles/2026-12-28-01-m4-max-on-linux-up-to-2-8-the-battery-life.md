# M4 Max on Linux: up to 2.8× the battery life

- **Source:** Hacker News
- **Rank (today):** #1
- **Ranking metrics:** HN score 739
- **Published (UTC):** 2026-12-28 00:56
- **Original:** https://axxzywastaken.github.io/aurora-feed/

## Summary

This is one 16-inch MacBook Pro, measured before and after 18 battery fixes to Linux, plus work on the graphics driver and the desktop. It now uses 32% to 64% less power, depending on what you are doing. Hours show how long a full battery would last if you did only that one thing, calculated from the measured power draw.

## Key Takeaways

- The screen was very dim (30 out of 1000), so expect less at higher brightness.
- Hours on a full battery.
- Before After macOS, idle only Screen on, doing nothingThe desktop is just sitting there Before 28.5 h3.49 W After 41.9 h2.38 W macOS 20.8 h4.78 W 1.5× longer32% less power 32% less1.11 W saved Light desktop useWindows and menus updating Before 18.1 h5.50 W After 32.7 h3.04 W 1.8× longer45% less power 45% less2.46 W saved Video in a window1080p at 60 fps in a video player Before 11.3 h8.83 W After 31.6 h3.16 W 2.8× longer64% less power 64% less5.67 W saved Video in the browser1080p at 60 fps on a web page Before 11.7 h8.50 W After 28.0 h3.56 W 2.4× longer58% less power 58% less4.94 W saved Nonstop scrollingA page moving constantly at 120 fps Before 6.4 h15.50 W After 17.5 h5.71 W 2.7× longer63% less power 63% less9.79 W saved Exact measurements for each test Test Before Aftermedian Afterlowest Change Full battery Technical notes Screen on, doing nothingStatic idle 3.49 W 2.38 W 2.34 W -32%-1.11 W 28.5 → 41.9 h Linux 7.4 k304, bl=30 Light desktop useActive desktop 5.50 W 3.04 W 2.91 W -45%-2.46 W 18.1 → 32.7 h 60 Hz UI compositing, DCS 0 / SOC 0 Video in a windowWindowed mpv 1080p60 8.83 W 3.16 W 3.07 W -64%-5.67 W 11.3 → 31.6 h plane[45] NV12 hardware underlay, 0.6 GPU IRQ/s Video in the browserBrowser video 1080p60 8.50 W 3.56 W 3.31 W -58%-4.94 W 11.7 → 28.0 h Helium, VP9, VA-API hardware decode, 120.7 GPU IRQ/s Nonstop scrolling120fps nonstop scroll 15.50 W 5.71 W 5.64 W -63%-9.79 W 6.4 → 17.5 h fps=120 long=0, host_gpu 31‰, DCS 0 / SOC 0, 483.1 GPU IRQ/s - Half the idle power of macOS - 2.38 W here, 4.78 W on macOS at matching screen brightness.

---
_Auto-generated daily digest entry._
