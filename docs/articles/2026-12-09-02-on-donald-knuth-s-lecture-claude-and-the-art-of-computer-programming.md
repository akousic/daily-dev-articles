# On Donald Knuth’s lecture “Claude and The Art of Computer Programming”

- **Source:** Hacker News
- **Rank (today):** #2
- **Ranking metrics:** HN score 622
- **Published (UTC):** 2026-12-08 14:48
- **Original:** https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end

## Summary

He told Wolfram how disappointed he was that Wolfram was spending time on this obvious fakery, instead of getting back to fixing binomial coefficients, which Knuth felt was more worthy of his mighty intellect. (I feel this is a Knuth joke that went over my head; I will enjoy finding out its secrets.) Mathematica handles binomial coefficients with negative arguments inconsistently. It simplifies them in ways that are incorrect for negative arguments, so it's not far from the standard example of what you don't want a computer algebra system to do, simplifying to without an assumption about the sign.

## Key Takeaways

- But it's different because there's different valid conventions, and everything would work fine if Mathematica just stuck to one of them consistently.
- When I was using Mathematica for my PhD I had a whole email thread with the devs complaining about this, which I would pick back up with every new version release.
- Back then I even had an example of a sum Mathematica couldn't do because of it.

---
_Auto-generated daily digest entry._
