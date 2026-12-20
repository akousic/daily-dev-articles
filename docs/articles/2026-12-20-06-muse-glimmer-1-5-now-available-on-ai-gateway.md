# Muse Glimmer 1.5 now available on AI Gateway

- **Source:** Vercel
- **Rank (today):** #6
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-20 18:14
- **Original:** https://vercel.com/changelog/muse-glimmer-1-5-now-available-on-ai-gateway

## Summary

Muse Glimmer 1.5 from Meta is now available on AI Gateway. It is a 30B dense open-weight model that improves on Muse Glimmer 1.0 at coding and multi-step agentic tasks, with shorter reasoning traces and fewer tool calls. The context window grows from 131K to 1M tokens, and video is now a native input alongside text and images.

## Key Takeaways

- It supports tool calling, structured outputs, and prompt caching, and always reasons Use meta/muse-glimmer-1.5 as the model name: import { streamText } from 'ai'; const result = streamText({ model: 'meta/muse-glimmer-1.5', prompt: 'Write a Python function that retries a flaky HTTP call with backoff.',}); for await (const text of result.textStream) { process.stdout.write(text);} To use it in Claude Code, Codex, Cursor, and more, install the latest Vercel CLI and run setup: npx vercel@latest ai-gateway setup Then select meta/muse-glimmer-1.5 in the agent.
- See the coding agents guide for details.
- Try Muse Glimmer 1.5 in the model playground.

---
_Auto-generated daily digest entry._
