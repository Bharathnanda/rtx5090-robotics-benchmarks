# RTX 5090 Robotics Benchmarks

Single source of truth for applied robotics benchmarks measured on one NVIDIA GeForce RTX 5090 (Blackwell) workstation.

This repository records verified results for CUDA 13, PyTorch, LeRobot v0.7, NVIDIA Isaac Lab, VLA fine-tuning, and dataset QA. Bharath Nanda's GitHub profile, Hugging Face, X, and Discord bots read [`benchmarks.json`](./benchmarks.json) as the machine-readable ledger. Human-readable notes for each run live in [`EXPERIMENTS.md`](./EXPERIMENTS.md).

Numbers appear here only after they are measured on this machine. Nothing is estimated or backfilled.

## Hardware

| Item | Value |
| --- | --- |
| GPU | NVIDIA GeForce RTX 5090 |
| VRAM | 32 GB |
| Architecture | Blackwell (sm_120) |
| OS | Ubuntu Linux |
| Driver | 595.99.02 |
| CUDA | 13.2 |

## Environment

The software stack used for the Day 1 measurements below.

| Item | Value |
| --- | --- |
| Python | 3.12.13 (uv) |
| PyTorch | 2.11.0+cu128 |
| LeRobot | 0.7.0 |
| gym-pusht | 0.1.8 |

## Results

Measured 2026-12-02 on the hardware and environment above.

| Status | Task | Model / dataset / simulator | Result |
| --- | --- | --- | --- |
| Verified | BF16 4096x4096 GEMM | — | 178.2 TFLOPS (0.77 ms/matmul) |
| Verified | Lab 1 Dataset QA | lerobot/pusht (206 episodes / 25,650 frames @ 10 Hz) | PASS (0 NaNs, 0.00 ms timestamp jitter) |
| Queued | PushT Diffusion | — | — |
| Queued | PushT ACT | — | — |
| Queued | ALOHA Transfer Cube ACT | — | — |
| Queued | SmolVLA LIBERO | — | — |
| Queued | Isaac Lab Parallel RL | — | — |

## Methodology

Every number in this repository was measured on the single workstation described above and logged in [`EXPERIMENTS.md`](./EXPERIMENTS.md). That file is the lab notebook. `benchmarks.json` is the machine-readable copy of the same facts.

Reproduction scripts and training or evaluation commands will be added to this repository as they are published. This Day 1 release records verified measurements only. It does not include run scripts, because those scripts have not been published yet.

## Reading `benchmarks.json`

Bots and downstream tools should treat [`benchmarks.json`](./benchmarks.json) as the canonical machine-readable record. Prefer this file over scraping the README.

Stable raw URL on `main`:

`https://raw.githubusercontent.com/Bharathnanda/rtx5090-robotics-benchmarks/main/benchmarks.json`

### Top-level fields

| Field | Type | Meaning |
| --- | --- | --- |
| `schema_version` | string | Schema compatibility key. Current value: `1.0.0`. |
| `updated_at` | string | ISO 8601 timestamp of the last ledger update, with timezone offset (Asia/Calcutta, UTC+5:30). |
| `hardware` | object | The measurement machine. |
| `environment` | object | The Day 1 software stack. Later entries will note any stack change in `EXPERIMENTS.md`. |
| `runs` | array | One object per verified or queued run. |

### `hardware`

| Field | Type | Meaning |
| --- | --- | --- |
| `gpu` | string | GPU product name. |
| `vram_gb` | number | Video memory in gigabytes. |
| `architecture` | string | GPU architecture name. |
| `compute_capability` | string | CUDA compute capability, for example `sm_120`. |
| `os` | string | Operating system. |
| `driver` | string | NVIDIA driver version. |
| `cuda` | string | CUDA version. |

### `environment`

| Field | Type | Meaning |
| --- | --- | --- |
| `python` | string | Python version. |
| `package_manager` | string | Tool used to manage the environment (`uv` for Day 1). |
| `pytorch` | string | PyTorch build, including the CUDA wheel tag. |
| `lerobot` | string | LeRobot version. |
| `gym_pusht` | string | gym-pusht version. |

### `runs[]`

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | Stable unique identifier. Do not reuse an `id` for a different experiment. |
| `task` | string | Short task name. |
| `model` | string or `null` | Model or policy family, if applicable. |
| `simulator` | string or `null` | Simulator, if applicable. |
| `dataset` | string or `null` | Dataset or benchmark suite, if applicable. |
| `status` | string | `verified` (measured on this machine) or `queued` (not yet measured). |
| `metrics` | object or `null` | Measured values only. `null` when `status` is `queued`. Missing keys must not be inferred. |
| `date` | string or `null` | Measurement date as `YYYY-MM-DD`, or `null` if queued. |
| `repo` | string or `null` | Related public repository URL, or `null` if none has been published. |
| `hf` | string or `null` | Related Hugging Face model or dataset URL, or `null` if none has been published. |

Consumers should:

- Use `schema_version` as the compatibility key.
- Ignore unknown fields if a later schema version adds them.
- Display only metrics that are present on a run.
- Treat `status: "queued"` as not yet measured (`metrics` is `null`).

### Current run ids

| `id` | Status | Task |
| --- | --- | --- |
| `gemm-bf16-4096` | verified | BF16 4096x4096 GEMM |
| `lab1-dataset-qa-lerobot-pusht` | verified | Lab 1 Dataset QA on lerobot/pusht |
| `pusht-diffusion` | queued | PushT Diffusion |
| `pusht-act` | queued | PushT ACT |
| `aloha-transfer-cube-act` | queued | ALOHA Transfer Cube ACT |
| `smolvla-libero` | queued | SmolVLA LIBERO |
| `isaac-lab-parallel-rl` | queued | Isaac Lab Parallel RL |

## Links

- [GitHub profile](https://github.com/Bharathnanda)
- [Hugging Face](https://huggingface.co/Bharath123456789)
- [X](https://x.com/BharathNanda200)

## License

MIT License. Copyright (c) 2026 Bharath Nanda.
