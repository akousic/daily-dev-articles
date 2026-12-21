# Deepgram now available on AI Gateway

- **Source:** Vercel
- **Rank (today):** #8
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-21 21:59
- **Original:** https://vercel.com/changelog/deepgram-now-available-on-ai-gateway

## Summary

Deepgram is now available on AI Gateway, adding six audio models across four capabilities: recorded speech-to-text, real-time streaming transcription with built-in turn detection, batch text-to-speech, and streaming conversational speech. Building voice agents and audio workflows typically means wiring up separate providers, credentials, and billing dashboards for transcription, turn detection, LLM reasoning, and speech synthesis. With Deepgram on AI Gateway, the full listen, think, and speak loop runs through one API key and one observability view: - Listen and detect turns: deepgram/flux-general-en and deepgram/flux-general-multi stream live audio and detect when a caller finishes speaking without a separate voice activity detector, while deepgram/nova-3 and deepgram/nova-3-medical handle general and clinical transcription.

## Key Takeaways

- - Think with any model: Route transcripts to any language model in the AI Gateway catalog under the same key and billing account.
- - Speak as tokens arrive: Pipe LLM output directly into deepgram/flux-tts so your agent starts speaking before the full reply finishes, or use deepgram/aura-2 as a lower-cost option for pre-generated audio.
- Every request runs at Deepgram's rates with zero markup, appears in the same usage and spend views as your language models, and automatically opts out of Deepgram's Model Improvement Program on Vercel's provider keys at no extra cost.

---
_Auto-generated daily digest entry._
