# Gemini Helium now available on AI Gateway

- **Source:** Vercel
- **Rank (today):** #6
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-19 18:11
- **Original:** https://vercel.com/changelog/gemini-helium-now-available-on-ai-gateway

## Summary

Gemini Helium from Google (google/gemini-helium) is now available on AI Gateway. It succeeds Gemini Hydrogen as a faster, more token-efficient option at the same token price for coding agents, parallel subagent tasks, and high-volume automation. - Coding and subagents: Suited for targeted edits, bug fixes, UI iteration, and parallel tool calls when a larger reasoning model is more than the task needs.

## Key Takeaways

- - 1M-token multimodal context: Handles text, images, video, and PDFs with tool calling, structured outputs, and Google Search grounding.
- - Five thinking levels: Supports minimal, low, medium, high (default), and xhigh, so you can trade off latency and reasoning depth per request.
- Use google/gemini-helium as the model name: import { streamText } from 'ai'; const result = streamText({ model: 'google/gemini-helium', prompt: 'Explain the difference between a mutex and a semaphore.',}); for await (const text of result.textStream) { process.stdout.write(text);} To use it in Claude Code, Codex, Cursor, and more, install the latest Vercel CLI and run setup: npx vercel@latest ai-gateway setup Then select google/gemini-helium in the agent.

---
_Auto-generated daily digest entry._
