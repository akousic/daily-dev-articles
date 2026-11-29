# Google Antigravity ACP using "custom-agent" consumes 4x quota per token

- **Source:** Hacker News
- **Rank (today):** #1
- **Ranking metrics:** HN score 549
- **Published (UTC):** 2026-11-29 10:46
- **Original:** https://github.com/google-antigravity/antigravity-cli/issues/1890

## Summary

Repository navigation Description Antigravity CLI Version 1.5.17 (regressed vs 1.5.16) Environment Context - OS: Linux x86_64 (Fedora 45) - Shell: bash - Terminal Emulator: not applicable (reproduced via headless agy acp stdio client) - Runtime Version: Antigravity CLI 1.5.16 vs 1.5.17 (consumer OAuth plan, Gemini Models) - Hardware Details: x86_64 desktop, single isolated process per run (no concurrent sessions) Steps to Reproduce Summary Starting in agy 1.5.17, running agy acp --agent <custom-agent> consumes exactly 4.00× Gemini weekly and 5-hour quota per token compared to 1.5.16 on the exact same custom agent, model, and prompt. On the default agent (agy acp without --agent), 1.5.16 and 1.5.17 consume the exact same quota per token. Nothing in the 1.5.17 release notes mentions a 4× multiplier for custom agents.

## Key Takeaways

- Minimal reproduction - Create an empty directory with a .git/ folder and a minimal custom agent (no tools, minimal 1-line prompt) at .agents/agents/notools-custom.md: --- name: notools-custom description: Minimal custom agent with no tools mainAgent: true subagent: false tools: [] inheritCustomizations: false excludeDefaultComponents: true --- You are a terse assistant.
- - Check baseline quota until two consecutive reads agree: AGY_CLI_DISABLE_AUTO_UPDATE=1 agy -p "/usage" --output-format json Record remaining_fraction for gemini-weekly and gemini-5h under Gemini Models.
- - Run one turn against agy acp --agent notools-custom with Gemini 4 Neon (XHigh) using a minimal stdio ACP client (initialize → authenticate → session/new with mcpServers: [] and no _meta → session/set_model → session/prompt, then exit): import json, os, subprocess, sys, threading binary, work, prompt = sys.argv[1], sys.argv[2], sys.argv[3] extra = sys.argv[4:] # e.g.

---
_Auto-generated daily digest entry._
