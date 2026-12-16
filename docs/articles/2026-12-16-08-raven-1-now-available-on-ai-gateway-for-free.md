# Raven 1 now available on AI Gateway for free

- **Source:** Vercel
- **Rank (today):** #8
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-16 22:07
- **Original:** https://vercel.com/changelog/raven-1-now-available-on-ai-gateway-for-free

## Summary

Raven 1 from LangChain is now available on AI Gateway, free through December 31, 2026. It is a trajectory model, a decision model built to evaluate entire agent trajectories: the full record of an agent run, including its messages, tool calls, and tool results. With a 5M-token context window, it takes long runs whole instead of making you truncate or summarize them, answers yes/no, multiple-choice, and score questions about them in one call, and returns probabilities rather than generated text.

## Key Takeaways

- Each answer can include evidence spans that point to the messages and tool calls behind it, so you can go straight to the part of a trajectory that explains a result.
- In the AI SDK, spans are returned in providerMetadata.langchain.evidence, each with a relevance score and the message and position it came from.
- Raven 1 reads trajectories as OpenAI Chat Completions or LangSmith message histories, and plain text is sent as a single user message.

---
_Auto-generated daily digest entry._
