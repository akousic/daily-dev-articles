# ChatGPT Desktop uploads local code with training and analytics off

- **Source:** Hacker News
- **Rank (today):** #1
- **Ranking metrics:** HN score 1126
- **Published (UTC):** 2026-12-31 15:01
- **Original:** https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass

## Summary

ChatGPT Desktop uploads local code with training and analytics off Picture a careful developer working inside a proprietary Git repository. Before opening ChatGPT Desktop, you turn off every privacy control available: you disable all model-training permissions in your account settings, and you write [analytics] enabled = false in ~/.codex/config.toml to disable local telemetry. Then you send a single word in the chat window: hi.

## Key Takeaways

- You do not ask the assistant to read any file, and it edits zero lines of code.
- Two seconds later, your uncommitted source code changes and any local files outside .gitignore are already packaged in plaintext and sent to an OpenAI analytics endpoint.
- The server replies HTTP 200, confirming one event accepted and zero skipped.

---
_Auto-generated daily digest entry._
