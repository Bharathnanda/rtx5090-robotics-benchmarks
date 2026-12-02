# Experiments

Lab notebook for measurements recorded in this repository. Each entry is written after the run completes on the workstation described in the README. Corresponding machine-readable records live in [`benchmarks.json`](./benchmarks.json).

## Day 1 — 2026-12-02

### Environment

- Hardware: NVIDIA GeForce RTX 5090 (32 GB VRAM, Blackwell sm_120)
- OS: Ubuntu Linux
- Driver: 595.99.02
- CUDA: 13.2
- Python: 3.12.13 (uv)
- PyTorch: 2.11.0+cu128
- LeRobot: 0.7.0
- gym-pusht: 0.1.8

### Measurements

**BF16 4096x4096 GEMM**

- 178.2 TFLOPS
- 0.77 ms/matmul
- Status: verified

**Lab 1 Dataset QA — lerobot/pusht**

- 206 episodes / 25,650 frames @ 10 Hz
- 0 NaNs
- 0.00 ms timestamp jitter
- Result: PASS
- Status: verified

### Result

Day 1 hardware and software stack confirmed. GEMM throughput and PushT dataset integrity are recorded as the first verified entries in `benchmarks.json`.

### Next steps

Queued runs (no metrics until they are measured on this machine):

1. PushT Diffusion
2. PushT ACT
3. ALOHA Transfer Cube ACT
4. SmolVLA LIBERO
5. Isaac Lab Parallel RL

Reproduction scripts for these runs will be added as they are published.
