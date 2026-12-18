# NoModem – LTE on a $5 ESP32-S3: no modem chip, no SIM card

- **Source:** Hacker News
- **Rank (today):** #1
- **Ranking metrics:** HN score 566
- **Published (UTC):** 2026-12-18 05:40
- **Original:** https://github.com/jonathanmuller/NoModem

## Summary

A real mobile network and real data. Any ESP32-S3 should do. Left: a plain dev kit (photo: Espressif).

## Key Takeaways

- Right: our own board, built around an ESP32-S3-WROOM-1U; its extra parts only helped debugging.
- An ESP32-S3 normally does Wi-Fi and Bluetooth.
- This project turns its radio into a 4G LTE phone: - The radio: the S3's Wi-Fi radio is used as a software-defined radio (SDR), based on esp-sdr: it reads the raw I/Q samples (the radio wave itself, as numbers) and, added by this project, plays computed I/Q samples out of the transmitter.

---
_Auto-generated daily digest entry._
