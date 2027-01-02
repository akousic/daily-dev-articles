# Detecting speech without AI in just 18 KiB of C

- **Source:** Hacker News
- **Rank (today):** #9
- **Ranking metrics:** HN score 288
- **Published (UTC):** 2027-01-01 20:54
- **Original:** https://arxiv.org/abs/2612.49265

## Summary

Computer Science > Sound [Submitted on 30 Dec 2026] Title:code-vad: Explainable Pure-Code Streaming Voice Activity Detection in 18 KiB of C99 View PDF HTML (experimental) Abstract:Modern streaming voice activity detectors (VADs) rely on opaque neural networks and external runtimes, making decisions hard to audit or explain. We present code-vad, a pure-code, fully inspectable 16 kHz streaming conversational VAD achieving state-of-the-art competitive accuracy at under 1% of Silero v5's ONNX weight size--and using that readability to explain how streaming VAD works. In 1,532 lines of standalone C99 with no neural network, runtime, or per-frame heap allocation, the stripped library is 17.9 KiB (18.3 kB)--0.79% of Silero v5's 2.22 MiB ONNX weights (0.05% deployed), 17.1x smaller than TEN VAD's core library (90.3x deployed), and 2.8x smaller than WebRTC VAD--running causally on 10 ms frames at 0.00125 pure-C RTF (801x real-time on one core).

## Key Takeaways

- All learned state reduces to 857 closed-form Gaussian parameters (772 INT8 + 85 FP32 entries with 51 scales; 1.29 KiB, 0.06% of Silero v5's weights): a 13-class regularized QDA scorer in an 8D Fisher subspace with whitened pitch-motion, 8-harmonic phase-vocoder, and minimum-statistics noise cues in a two-state HMM.
- On the frozen dev split (vs.
- untuned baselines, with disclosed dev selection exposure; sealed holdout pending), code-vad reaches 0.0777 FA@5% miss--far below TEN VAD (0.2508) and WebRTC modes 1/2 (0.5624/0.4991 fixed-point FA)--competitive with Silero v5 on FA@5% (0.0887) and ROC-AUC (0.9764 vs.

---
_Auto-generated daily digest entry._
