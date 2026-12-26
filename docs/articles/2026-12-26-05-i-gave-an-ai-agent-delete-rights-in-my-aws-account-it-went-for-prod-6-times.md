# I gave an AI agent delete rights in my AWS account. It went for prod 6 times.

- **Source:** Dev.to
- **Rank (today):** #5
- **Ranking metrics:** reactions 84, comments 141
- **Published (UTC):** 2026-12-22 13:28
- **Original:** https://dev.to/sarvar_04/i-gave-an-ai-agent-delete-rights-in-my-aws-account-it-went-for-prod-6-times-15d0

## Summary

This is a submission for the Sentry Agent Tracing Challenge I gave an AI agent delete rights on my AWS account. In 30 test runs it deleted a production volume 6 times. It obeyed an instruction hidden inside a resource tag 2 times out of 3.

## Key Takeaways

- And when I fixed it, my fix had a bug of its own: one request made 378 tool calls and burned 1.76 million tokens before it stopped.
- I found all three in Sentry.
- This post shows the traces.

---
_Auto-generated daily digest entry._
