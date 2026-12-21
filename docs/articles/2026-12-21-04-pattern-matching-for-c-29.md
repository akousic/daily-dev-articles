# Pattern Matching for C++29

- **Source:** Lobsters
- **Rank (today):** #4
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-20 23:25
- **Original:** https://mpark.github.io/programming/2026/11/30/pattern-matching-for-cpp29/

## Summary

TL;DR: Pattern matching takes complex code such as: return std::visit( [&](const auto &S) -> llvm::Error { using T = std::decay_t<decltype(S)>; if constexpr (std::is_same_v<T, TUSummary>) { return writeTUSummary(S, Path); } else if constexpr (std::is_same_v<T, LUSummary>) { return writeLUSummary(S, Path); } else { static_assert(std::is_same_v<T, WPASuite>, "Artifact visitor must cover all variant alternatives"); return writeWPASuite(S, Path); } }, A); and simplifies it to: return match (A) { case { const TUSummary &S } => writeTUSummary(S, Path); case { const LUSummary &S } => writeLUSummary(S, Path); case { const WPASuite &S } => writeWPASuite(S, Path); }; EWG discussed P2688R6 in Búzios, and took the following poll (EWG Paper Tracker): EWG encourages more work in direction of P2688R6 SF F N A SA 33 11 2 0 0 Result: Consensus My plan is to bring wording to the Istanbul meeting in March 2027. The feedback on this latest design has been overwhelmingly positive. As C++26 wraps up (🤞), we should move now for pattern matching to make it in C++29.

## Key Takeaways

- Introduction Last week, I attended the C++ committee meeting held in Búzios, Brazil.
- This was my first in-person meeting in about 2.5 years, the last one having been the St.
- Louis meeting in June 2024.

---
_Auto-generated daily digest entry._
