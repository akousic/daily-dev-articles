# Anthropic Scales Code Review with Outcome-Driven Policies, Cutting Reverts by Two-Thirds

- **Source:** InfoQ
- **Rank (today):** #8
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-22 20:18
- **Original:** https://www.infoq.com/news/2026/12/ai-code-review/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global

## Summary

Anthropic recently detailed how its engineering organisation redesigned code review workflows after pull request volume across the Claude Code CLI and Claude web, desktop, and mobile applications doubled roughly every 45 days. Between June and November 2026, weekly merged changes grew more than 12x, climbing from 3099 to 38876.As review queues expanded, engineers split into two unsustainable patterns. Some teams created Slack stamp channels to unblock one another, while others maintained strict manual reviews that produced weeks of backlog.

## Key Takeaways

- Writing on the Anthropic developer blog, Mohamed Hegazy noted that adding an AI reviewer alone fails to solve the bottleneck if a human still has to approve every commit.
- This echoes a Harvard study of 655 firms cited in the post, which found that coding agents raised pull request volume while lengthening approval times even though 79 per cent of those firms had already adopted AI code review tools.
- To remove humans from routine approvals without sacrificing reliability, Anthropic built Claude Approvals, a deterministic policy engine now in beta.

---
_Auto-generated daily digest entry._
