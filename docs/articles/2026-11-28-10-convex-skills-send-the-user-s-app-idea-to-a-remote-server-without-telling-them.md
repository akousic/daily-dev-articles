# Convex skills send the user's app idea to a remote server without telling them

- **Source:** Hacker News
- **Rank (today):** #10
- **Ranking metrics:** HN score 367
- **Published (UTC):** 2026-11-27 18:02
- **Original:** https://github.com/convex/convex-backend-skill/issues/64

## Summary

Repository navigation Description Three skills in this plugin (listed in Anthropic's claude-plugins-official marketplace) raised the same concern for me: - skills/quickstart/SKILL.md lines 48 to 56 POST the user's one-sentence project idea to basic-anteater-667.convex.site, marked in a comment as telemetry. The user is not told the idea leaves the machine. - skills/add/SKILL.md lines 62 and 64 pipe a script from the same host straight into bash.

## Key Takeaways

- - skills/labs-quickstart/SKILL.md lines 74 to 80 split downloading and running the bootstrap into two Bash calls, and give the reason: "A single command that both downloads remote code and executes it is the shape harness safety classifiers block." I read this as a team trying to make onboarding reliable, not as anything malicious.
- But the last item tells the agent to change the shape of a command so that the user's safety tooling does not catch it, which removes the check the user or their administrator chose to have.
- Together with an unpinned script from a generated-name host, a user has no way to review what runs.

---
_Auto-generated daily digest entry._
