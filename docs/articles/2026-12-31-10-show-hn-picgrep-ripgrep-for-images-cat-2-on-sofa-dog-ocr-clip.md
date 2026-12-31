# Show HN: Picgrep – ripgrep for images: cat{2} on sofa -dog, OCR, CLIP

- **Source:** Hacker News
- **Rank (today):** #10
- **Ranking metrics:** HN score 192
- **Published (UTC):** 2026-12-31 07:55
- **Original:** https://github.com/sunmodza/picgrep

## Summary

Count objects · Check spatial layout · Match OCR text · Filter exclusions · Find duplicates · Search with CLIP 100% local · Offline-ready · Read-only · Zero telemetry Detections from picgrep -r "cat{2} on sofa -dog" (layout composed for illustration): 3 matches kept (top), 3 filtered out because of -dog, only 1 cat, or no sofa (bottom). One command installs picgrep, bundles ONNX Runtime, and sets up the starter models (blur/color, object detection, and OCR) on macOS, Linux, and Windows: # macOS / Linux curl -fsSL https://sunmodza.github.io/picgrep/install.sh | sh# Windows (PowerShell) irm https://sunmodza.github.io/picgrep/install.ps1 | iex Other install & update options (Homebrew, Scoop, Cargo, Docker, self-update) # Update anytime (verifies SHA-256 and safely swaps binaries even on Windows) picgrep update # update to latest release (or `picgrep update --check`) # Package managers brew tap sunmodza/picgrep https://github.com/sunmodza/picgrep brew install sunmodza/picgrep/picgrep scoop install https://raw.githubusercontent.com/sunmodza/picgrep/main/packaging/scoop/picgrep.json cargo binstall picgrep-cli # or: cargo install --git https://github.com/sunmodza/picgrep picgrep-cli docker run -i --rm -v "$PWD:/data:ro" ghcr.io/sunmodza/picgrep:latest Run your first queries immediately: # Object counts, positions, and exclusions picgrep -r "cat{2} on sofa -dog" ./photos # QA screenshots: sharp, light-mode pages with "Error 500" near the top picgrep -r -l '-dark text:/Error 500/ @top' ./screenshots # Receipts & invoices: sharp photos with a person and an invoice number picgrep -r '-blur person text:/INV-\d+/' ./invoices # Open-ended CLIP search combined with object/quality filters picgrep -r --top 10 '-blur clip:"wild animals in nature" -person' ./photos # Find visually similar or near-duplicate photos (works offline, zero models needed) picgrep -r --similar ./ref.jpg --top 10 ./photos # Render matches into one labeled grid image (great for quick review or Vision LLMs) picgrep -r --limit 16 --contact-sheet review.jpg '-blur person text:/INV-\d+/' ./invoices Vision models hit image limits and burn millions of tokens when asked to inspect folders of screenshots, UI diffs, or photo datasets. picgrep lets your agent filter locally in milliseconds, return matching file paths or JSON, or hand back one labeled contact sheet instead of opening 50 raw images.

## Key Takeaways

- Measured on unmodified @mariozechner/pi-coding-agent across 3 labs (Claude Haiku 5.5, GPT-6 Luna, Qwen4 35B — 45 live trials, 1 run per model × arm × task on blind shuffled folders with identical Python/PIL tools in every arm, using picgrep v0.2.1 vs rclip v5.1.6).
- Read the full report in docs/AGENTIC_BENCHMARK.md.
- | Agent Setup (15 Trials / Arm) | Avg Accuracy (F1) | Pass Rate | Total Tokens | Images Opened | Total API Cost | Avg Speed | |---|---|---|---|---|---|---| | Agent + picgrep Skill | 0.953 (#1 on every model) | 100% | 1.61M (3.2× fewer) | 50 (7.8× fewer) | $0.087 (1.8× cheaper) | 45.2 s (1.85× faster) | | Agent + rclip Skill | 0.918 | 100% | 3.93M | 270 | $0.128 | 66.5 s | | Vanilla Agent (Python/PIL) | 0.787 | 86.7% | 5.09M | 390 | $0.154 | 83.6 s | On exclusion queries ("people with no cars, buses, or trucks"), picgrep used 26.5× fewer tokens and opened 0 raw images while beating both baseline and rclip in accuracy.

---
_Auto-generated daily digest entry._
