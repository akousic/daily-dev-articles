# Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)

- **Source:** Hacker News
- **Rank (today):** #10
- **Ranking metrics:** HN score 392
- **Published (UTC):** 2026-12-18 19:57
- **Original:** https://github.com/V3sr/chonk.cpp

## Summary

CUDA extensions for running sparse mixture-of-experts models with llama.cpp when the weights exceed GPU memory. On an RTX 3090 with 24 GB of VRAM, chonk.cpp decodes NemoChonk-Nano-95B-A7B (49.7 GiB on disk) at 108.2 tokens/s on diverse 4,096-token prose prompts and 119.3 tokens/s on warm short-code prompts. The runtime caches frequently used experts in VRAM, overlaps PCIe expert fills with computation, and uses speculative decoding (MTP-2) with compact recurrent-state rollback.

## Key Takeaways

- Installation | Hardware Requirements | Single-GPU Benchmarks | Controlled Speedups | Quality & Fidelity | Concurrent Serving | Linux Source Build Prebuilt CUDA 12.8 and Vulkan binaries with SHA256SUMS.txt verification and staged upgrade rollback (Python 3 and model weights are separate prerequisites; latest release: v1.2.0): Linux: curl -fsSL https://raw.githubusercontent.com/V3sr/chonk.cpp/main/scripts/install.sh | bash Windows (PowerShell): irm https://raw.githubusercontent.com/V3sr/chonk.cpp/main/scripts/install.ps1 | iex Run with chonk_launch.py (auto-detects GPU VRAM tier, OS headroom, CPU cores, and GGUF architecture): chonk --model /path/to/NemoChonk-Nano-95B-A7B-Preview-Q8_0-MXFP4.gguf \ --draft /path/to/mtp-NemoChonk-Nano-Q3Kout-Q2Kexp.gguf - Weights: NemoChonk-Nano-95B Q8_0-MXFP4 + MTP-2 draft (49.72 GiB target, 1.80 GiB draft).
- - Linux source build: ./scripts/build_linux_cuda.sh --v1.2 (see docs/LINUX.md).
- - Google Colab G4 (96 GB RTX PRO 6000): (setup notes) | GPU VRAM Tier | Execution Mode | Recommended Host RAM | Notes | |---|---|---|---| | 12 GB (RTX 3060) | GPU expert cache + host RAM offload | 64 GB+ | 8K context | | 16 GB (RTX A4000) | GPU expert cache + host RAM offload | 64 GB+ | 16K context | | 24 GB (RTX 3090 / 4090) | GPU expert cache + host RAM offload | 64 GB+ | 16K–32K context | | 32 GB (RTX 5090) | GPU expert cache + host RAM offload | 64 GB+ | 16K–32K context | | 48 GB (RTX A6000) | GPU expert cache + host RAM offload | 64 GB+ | 16K–32K context | | 96 GB (RTX PRO 6000 Max-Q) | Fully VRAM-resident | 32 GB+ | Full model in VRAM | Measured on NemoChonk-Nano-95B-A7B-Preview-Q8_0-MXFP4 + mtp-NemoChonk-Nano-Q3Kout-Q2Kexp (q8_0 KV cache, --temp 0 --seed 35028).

---
_Auto-generated daily digest entry._
