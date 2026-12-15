# Google Antigravity CLI: 287 GB written in ~3.5h for a 25 MB background task log

- **Source:** Hacker News
- **Rank (today):** #2
- **Ranking metrics:** HN score 530
- **Published (UTC):** 2026-12-14 10:40
- **Original:** https://github.com/google-antigravity/antigravity-cli/issues/1641

## Summary

Repository navigation Description Version: Antigravity CLI 1.5.11, Linux x86_64, model Orchestrator (Carbon). What happens A run_command step went to the background (WaitMsBeforeAsync 5000) and never ended: a test runner that redraws its status block once a second. The model turn ended a minute later (last model call 21:01:40), so nothing cancelled or read the task.

## Key Takeaways

- From then on, the agy process truncated and rewrote the task's whole output file ~/.gemini/antigravity-cli/brain/<conversation>/.system_generated/tasks/task-107.log about once a second.
- The file grew by ~1 KB/s, to 25 MB.
- Evidence (measured) - Sampling the file's size every 5 ms for 6 s (same inode) showed it falling to 0 and climbing back to 25 MB in 1 MB steps, 7 times in 6 s.

---
_Auto-generated daily digest entry._
