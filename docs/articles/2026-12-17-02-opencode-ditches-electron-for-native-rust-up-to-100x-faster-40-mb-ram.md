# OpenCode ditches Electron for native Rust: up to 100x faster, 40 MB RAM

- **Source:** Hacker News
- **Rank (today):** #2
- **Ranking metrics:** HN score 542
- **Published (UTC):** 2026-12-17 15:01
- **Original:** https://opencode.ai/changelog/v2.6.0

## Summary

- v2.6.0 Goodbye Electron: Native Desktop and Web on Rune Up to 100× faster, as low as 40 MB CPU / 90 MB GPU in Windows Task Manager, and up to 40% smaller installers. We ditched Electron for Rust on Rune with fluid motion, zero Chromium at launch, automatic v2.5.1 migration, and the same app in your browser.#70567#70593 Experimental Psychoscript GUI Plugins Extend OpenCode Desktop with zero-build plain JavaScript (.js) plugins and a plugin.toml manifest, using the same contract our built-in browser, terminal, and review plugins run on. Install with opencode plugin add, approve permissions, and live-reload with --plugin-hot.#70596#70624 Automations Workbench and Live Edits Manage automations in a full-width workbench showing full scripts and arguments inline, and inspect a session's automations inside the Details side panel.

## Key Takeaways

- Edit automations in place without losing history or state, and set an optional timeout now that the 30-second code cap is gone.#70829#69833#69595 Auto-Compaction Matches Official Providers Long sessions now compact before they grow slow and expensive.
- 1M-context Claude models auto-compact near 367k tokens (matching Anthropic's default instead of 850k), and direct OpenAI API keys cap GPT-6.1+ Sol and Terra at Codex's 500k window.
- Opt out anytime in config.#69198#70839 Two Levels of Subagents by Default Subagents can now delegate to their own subagents out of the box, with default nesting raised from 1 to 2 and general allowed to spawn child subagents.

---
_Auto-generated daily digest entry._
