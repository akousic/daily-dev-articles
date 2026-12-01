# Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs

- **Source:** Hacker News
- **Rank (today):** #1
- **Ranking metrics:** HN score 836
- **Published (UTC):** 2026-11-30 12:24
- **Original:** https://github.com/QuixiAI/nvdriver

## Summary

nvdriver (nvidia_rs.ko) is a clean-room, open-source #![no_std] Rust Linux kernel driver for NVIDIA GPUs — built to be a drop-in replacement for NVIDIA's proprietary kernel driver while giving you back full control of the hardware you own. It works out of the box with unmodified NVIDIA userspace (CUDA, PyTorch, cuDNN, NCCL, llama.cpp, nvidia-smi, NVENC/NVDEC) and unmodified stock companion modules (nvidia-uvm.ko, nvidia-modeset.ko, nvidia-drm.ko), without reproducing the artificial software locks NVIDIA ships in its closed driver. That means PCIe & BAR1 P2P across consumer and datacenter GPUs, Resizable BAR1 enabled by default, GPUDirect RDMA, unlocked NVENC sessions, no vGPU/hypervisor/CSP allowlists, and native support for pre-GSP architectures (Maxwell, Pascal, Volta) alongside modern Turing–Blackwell–Rubin GSP-RM GPUs.

## Key Takeaways

- On Tesla V100 (GV100) cards, nvdriver also unlocks HBM2 memory clocks to 1107 MHz (V100S factory spec, +26.2% memory bandwidth, 1,041.7 GB/s per card / 8.33 TB/s across 8× V100) alongside dynamic P0 boost (1290 MHz all-bin stable default / 1425 MHz golden-bin OC, 1380 MHz XBAR, and a 1 Hz on-die thermal guard) and live hardware nvidia-smi telemetry — made possible by the pioneering hardware research of arikamidotnet and FBR-ROM/FBR-RAM-Downloader.
- - Drop-In Compatibility: Runs unmodified libcuda.so, libnvidia-ml.so, nvidia-smi, libnvidia-encode.so, libnvcuvid.so, PyTorch, cuDNN, NCCL, and llama.cpp — plus unmodified stock nvidia-uvm.ko and nvidia-modeset.ko / nvidia-drm.ko via exact CONFIG_MODVERSIONS bridges.
- - Unlocks Artificial Software Restrictions: Removes NVIDIA's closed-driver product-tier and chipset gates — enabling PCIe & Dynamic BAR1 P2P (RMDynBar1P2PEnable=1 + RMDisableFeatureDisablement=1, including optional PCIe P2P Atomics), Resizable BAR1 by default, Native Linux dma-buf + P2PDMA / GPUDirect RDMA, unrestricted NVENC sessions/telemetry, CMP Mining Card Full Compute Unlock (CMP 100-210, 170HX, 90HX, 70HX, 50HX, 40HX, 30HX), Ada Lovelace SM Speed-Select Tensor Unlock (unlock_ada_tensor=1), Unprivileged Hardware Profiling (unpriv_profiling=1 default for non-root ncu/nsys/CUPTI), Zero-Reboot Dynamic ECC Toggle (disable_ecc=1), and vGPU / SR-IOV without CPUID or GRID licensing timers.

---
_Auto-generated daily digest entry._
