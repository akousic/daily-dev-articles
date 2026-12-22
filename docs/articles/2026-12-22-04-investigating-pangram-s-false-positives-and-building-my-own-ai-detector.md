# Investigating Pangram's false positives and building my own AI detector

- **Source:** Lobsters
- **Rank (today):** #4
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-22 04:13
- **Original:** https://www.xda-developers.com/spent-three-months-investigating-pangram-building-own-ai-detector/

## Summary

Pangram advertises a false-positive rate of just 1 in 10,000. I randomly selected 19 articles of my own writing in 2025, and six contained passages it identified as AI-generated. In our testing, we discovered that changing a single year, replacing apostrophes, or copying and pasting text using Pangram's own copy button could dramatically change the results.

## Key Takeaways

- Over three months, I built my own AI detectors using parts of Pangram's published methodology.
- I discovered that both inadvertently learned to use chronological information in their assessment of authorship.
- I was able to use these to predict some of Pangram's behaviour, and they made it possible for me to demonstrate how an 806-word article copied directly from ChatGPT could be identified as 100% human-written with high-confidence.

---
_Auto-generated daily digest entry._
