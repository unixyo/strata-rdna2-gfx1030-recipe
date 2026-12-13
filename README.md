# Strata on RDNA2 (gfx1030): a recipe for one RX 6900 XT + 64 GB RAM

[한국어](README.ko.md)

This repository records how [Strata](https://github.com/Niko1221/Strata) was patched and tuned to run large mixture-of-experts models on one **AMD Radeon RX 6900 XT 16 GB** (`gfx1030`, RDNA2) with **64 GB of RAM** under Linux. The RX 6900 XT is not on AMD's ROCm support list for Linux; the measurements in this repository were made on one such card.

**Where to start:** [`AGENTS.md`](AGENTS.md) (with a coding agent) or [Quick start](#quick-start) (by hand). Both default to the public core, which was not benchmarked; the next section says what was.

## Current result: Qwen4-35B-A3B derivative, `Q6_K`, 2026-12-06

**What was measured, and what you would run.** These numbers come from build `cc0fa3709` on the fork `unixyo/Strata` (its merge commit `4e4ec7e28` + [`patches/qwen4/0001..0007`](patches/qwen4/README.md)) with a DFlash2 drafter and other files prepared locally and not published, on the derivative `Q6_K` GGUF described under Conditions. The default setup in [`AGENTS.md`](AGENTS.md) is the public core: branch head `ae1efb162`, no DFlash2, and whatever public Qwen4-35B-A3B `Q6_K` GGUF you pick. It was not benchmarked on any machine, so do not expect these numbers from it.

| | Daily config | Earlier build of the same branch | Change |
|---|---:|---:|---:|
| 4K prompt (4,020 tokens): prefill rate | **2,106 tok/s** | 1,642 tok/s | +28% |
| 4K prompt: time to first token | 1.93 s | 2.47 s | |
| 16K prompt (16,058 tokens): prefill rate | **2,457 tok/s** | ⚠ 1,515 tok/s | not stated: the baseline request had a 5.8 s pause |
| Chat decode, median of 3 questions | ⚠ **104 tok/s** | 73.4 tok/s | +41% |
| Agent decode, median of 5 turns | ⚠ **108 tok/s** | ⚠ 76.9 tok/s | +40% |
| Agent time to first token, median of turns 1-5 | ⚠ **1.67 s** | ⚠ 2.76 s | −40% |

⚠ At least one request in the cell had a KFD driver pause, an upper bound on the time it lost; [the results file](results/qwen4-35b-a3b-384k-q6k-rdna2.md) lists each one. The prefill rate is the engine's own figure for reading the prompt (4,020 tokens in 1,909 ms); time to first token (TTFT) is the time the benchmark measures from sending the request to receiving the first token. The first agent turn alone took 0.889 s and 1.532 s to the first token, neither with a pause; in the earlier build the 2.3 s pause fell on the next turn (3.08 s), which is inside the median.

**What changed between the columns.** This is one bundled before/after. The earlier build already set the kernel switches of the earlier patches and ran DFlash2. The changes: expert placement (mmap to pinned RAM arena, VRAM reserve 896 to 512 MiB), prefetch, adaptive-tier and other runtime switches (listed in each run's upstream `config.json`), `Q6_K` kernel mode 1 to 2, and a later build (`cc0fa3709`, which includes `0007`; the earlier build's commit was not recorded). Switching `0007` off and on within one build, tested on two builds, showed "no decode gain beyond run-to-run spread". Stock Strata was not benchmarked on this model.

**Conditions.** The weights are a `Q6_K` GGUF of a Qwen4-35B-A3B derivative, not the official Qwen weights; the upstream report leaves out its repository and file hash. It was used as stored, with no lower-bit re-quantized pack. `--max-context 393216` is configured, past the model's trained 262,144; speed was measured on prompts up to 16,058 tokens and quality was scored at about 128K only. 4,884 of the 10,240 experts sit in VRAM and the rest in pinned RAM. Greedy `strata_bench`, one run per arm.

**What changes the output.** `native_expert_parity` found `Q6_K` kernel mode 2 bitwise equal to mode 0 in its tested cases (sizes 0-8, grid 3 and 9). Two settings were scored at 128K, each against its own reference: the int8 KV cache against FP16 KV (mean KL 0.0238), and FP16 indexer keys with the lazy RoPE table against the FP32 indexer (mean KL 0.0274). Neither is an end-to-end quality result for the daily config. Two W8A8 paths were on in both columns and have no end-to-end quality numbers: `STRATA_DENSE_I8`, which switches on `dense_i8` in `patches/qwen4/0002`, @Vop3p's Strata integration of the int8 GEMM from rdna2-diffusion-sage-hip, published in [Strata PR #7519](https://github.com/Niko1221/Strata/pull/7519) (see [Credit](patches/qwen4/README.md#credit)); and `STRATA_GR_RDNA_Q8_MODE=3`. The placement settings decide which experts run on the GPU or the CPU; the placement check (256 windows, 0 mismatches) verifies residency, not output.

**Raw data.** Upstream Strata committed this benchmark as a community report (commit [`559c5cb`](https://github.com/Niko1221/Strata/commit/559c5cb9524257aa52a1c284f9cd3f6870465075)). It publishes per-request JSON, engine logs and configs for five of the nine runs, both columns above among them, in [`data/`](https://github.com/Niko1221/Strata/tree/main/docs/bench-results/2026-12-06-community-rx-6900-xt-qwen4-35b-a3b-q6k-384k/data). The other four have summaries only.

## What others found

- **RX 6800, the Qwen4 patches** ([#3](https://github.com/unixyo/strata-rdna2-gfx1030-recipe/issues/3)): all seven applied with `git am`, and all ten parity checks passed. The comparison is against the reporter's own fork with a plain #7774 port, on an Unsloth `UD-IQ4_XS` pack, without DFlash2, `STRATA_DENSE_I8` (left off; the recipe marks it not exact) or a quality benchmark. Comparing the [baseline](https://github.com/0xra0/Strata/blob/3806a8ea8a1553c204c252cd2f580c1baffdf17d/docs/bench-results/2026-12-05-community-rx6800-qwen4-35b-a3b/README.md#L78-L106) with the [patched build](https://github.com/0xra0/Strata/blob/3806a8ea8a1553c204c252cd2f580c1baffdf17d/docs/bench-results/2026-12-06-community-rx6800-qwen4-35b-a3b-qwen4rdna2/README.md#L58-L81), chat decode rose 8.9% (9 requests each) and agent decode rose 10.1% (15 follow-up turns across 3 sessions each). Prefill fell 1.3% at 4K (3 requests each) and 1.4% at 16K (2 of 3 baseline requests completed, one aborted with `SIGABRT`; all 3 patched requests completed). MTP sidecar decode (`--spec 4`) rose 12.9% in a separate test with just one measured request per build. The reporter notes that the `Q6_K` kernels do not apply to that pack and that the headline above comes from different hardware ("not reproduced here").
- **Two RX 6900 XT, the INT8 prompt kernel** ([#1](https://github.com/unixyo/strata-rdna2-gfx1030-recipe/issues/1)): Vop3p integrated the INT8 matrix kernel from [rdna2-diffusion-sage-hip](https://github.com/unixyo/rdna2-diffusion-sage-hip) into Strata's prompt path, with a normalized block Walsh-Hadamard rotation of their own, and name that repository's `convrot256` as the idea for it. `convrot256` is that repository's HIP version of the ConvRot method, which did not originate there. This recipe's `patches/qwen4/0002` carries that integration (see [Credit](patches/qwen4/README.md#credit)). On Qwen3.8-Flash-Next `IQ3_S`, rotated W8A8 against FP16 in the same production binary, two interleaved pairs: prompt reading +7.3% at 4K to +18.0% at 128K, 12/12 on Strata's sanity check. Their open upstream PR [Niko1221/Strata#7519](https://github.com/Niko1221/Strata/pull/7519) reports a separate A/B on rebased upstream `main`.
- **RX 6900 XT, `.strata` packs on Strata v0.2.27** ([#2](https://github.com/unixyo/strata-rdna2-gfx1030-recipe/issues/2)): those packs run on the `strata-q4-lite` engine. The reporter went through this repository's earlier patches, the Flash-Next GGUF series (`patches/v2/`, including the v3 and v4 patches, and `patches/engine/`) and the Inkling-2 patches, and found that nearly all of them do not apply there ([their patch table](https://github.com/aiordanescu/Strata/blob/3d17150cdb/docs/RDNA2_GFX1030.md)). The issue is not about the seven Qwen4 patches above. They run on the GGUF `strata` engine built with `-DSTRATA_GEOMETRY=q4_lite`, not on `strata-q4-lite`, but they change eight kernel sources that `strata-q4-lite` also compiles ([`q4_mixer_sources.cmake`](https://github.com/Niko1221/Strata/blob/117c554a8/engine/src/q4lite/q4_mixer_sources.cmake#L5-L10) in v0.2.27); they were not tested there. One older patch carried over: `patches/engine/0005`, a backport of Vop3p's Strata PR #3381, which the reporter adapted to Qwen4 for +2% to +3% prompt speed, not bit-exact, kept opt-in. On 2026-12-13 the reporter agreed to this link and wrote that their box now runs the GGUF route on upstream v0.2.30 (ISTA-DASLab's GSQ-RCO `IQ3_XXS` of Qwen4 with Qwen's MTP head, looping off), and that the `patches/qwen4` series "now applies to my setup, we'll report if we try it"; they have not reported a run.

## Earlier results

- **Inkling-2-Mini, 2026-12-04** ([results](results/inkling2-rdna2-pareto.md)): with the peak-speed tier, which re-encodes weights to fit the 16 GB card, 2K prompt reading reached 2,062.9-2,067.7 tok/s against 349.7 tok/s on stock Strata v0.2.24 (5.91×). The report does not state how many speed runs that range covers. The top-1 agreement of 95.3% against an FP32 CPU reference comes from a separate `kld-eval` panel (n = 128).
- **Qwen3.8-Flash-Next, October 2026** ([results/README.md](results/README.md)): one day of changes took a 9.7K prompt from 382-414 to about 1,200-1,300 tok/s and short-reply decode from 26-37 to 50-64 tok/s. Most of that came from a smaller quantization (IQ3_S to IQ3_XXS) and settings, and the decode figure includes a switch that changes the output (`STRATA_ROUTE_RESIDENT`, on in the example config).

## Where things are

The dated update notes for 2026-11-26 to 2026-12-09 (v2, v3, P4/P5/v4, Inkling-2-Mini, Qwen4, upstream status) are in [`CHANGELOG.md`](CHANGELOG.md), newest first. Each one links its patches and results file.

| | |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Start here with a coding agent: one default path (the public core on `unixyo/Strata` `research/qwen4-rdna2-20261204`) and the verification gates. No individual environment support is provided. |
| [`hardware.md`](hardware.md) | The machine, ROCm build, engine build flags |
| [`results/`](results/) | One file per measurement; `results/README.md` is the October 2026 Qwen3.8 (v0.1.42) report |
| [`patches/`](patches/README.md) | All patch series, each with its base commit |
| [`config/`](config/) | Sanitized example configs |
| [`rejected.md`](rejected.md) | What was tried and lost on this hardware |
| [`CHANGELOG.md`](CHANGELOG.md) | Dated update notes, the NVMe watchdog and the handbook §9.18 pointer |

Related: the [RDNA2 gfx1030 AI optimization handbook](https://github.com/unixyo/rdna2-gfx1030-ai-handbook) collects operator-level measurements from the same machine. The patches were written with AI models; [Acknowledgments](#acknowledgments) names the models for the work up to v4 and P4/P5, not yet for the Qwen4 (`0001..0007`) or Inkling-2 patches.

## Quick start

### Default — Qwen4-35B-A3B public core (follow [`AGENTS.md`](AGENTS.md))
1. Build [`unixyo/Strata`](https://github.com/unixyo/Strata/tree/research/qwen4-rdna2-20261204) branch `research/qwen4-rdna2-20261204` for your `gfx103x` with `-DSTRATA_GEOMETRY=q4_lite` and an explicit ROCm compiler and prefix, then pass the required CTest and Q6_K parity gates.
2. Check that the public Qwen4-35B-A3B `Q6_K` GGUF is one file, or two shards with only `per_layer_token_embd.weight` in shard 2, then convert it with the fork's own tools. The single file is the layout that was converted and served end to end; for two shards only the header contract is checked, and no real two-shard file has been converted or served.
3. Generate the public-core config from [`config/engine.qwen4-384k-q6k.example.json`](config/engine.qwen4-384k-q6k.example.json) (no DFlash2 drafter, absolute paths, `tokenizer`, engine `log`) and run the smoke test.

The exact commands, the optional assets and the VRAM/RAM starting points are in [`AGENTS.md`](AGENTS.md). The public core without DFlash2 has not been benchmarked; the 2026-12-06 numbers were measured on `cc0fa3709` with DFlash2.

### Historical — Qwen3.8-Flash-Next reproduction

#### Option A — `v4` stack (Strata `2af30ccaa`, tag `v0.2.21.1` = Terminal version)
1. Install a ROCm runtime that supports `gfx103x` (e.g. AMD TheRock `gfx103X-all` 10.0.0, without `HSA_OVERRIDE_GFX_VERSION`).
2. Check out Strata at commit `2af30ccaa`, apply the cumulative patch series **`patches/v2/0001-*.patch` through `patches/v2/0007-*.patch`** in order via `git am` (skip standalone `0000-*`, which is an optional CPU-only single-feature cherry-pick already included inside `0001..0007`; see [`patches/v2/README.md`](patches/v2/README.md)), and build with HIP for `gfx1030`.
3. Build the `SC117 IQ3_XXS` expert pack (and optional `DFlash2` `selq4` pack for speculative decoding) with Strata's tools.
4. Copy [`config/engine.v4-exact.example.json`](config/engine.v4-exact.example.json) or [`config/engine.v4-dflash2.example.json`](config/engine.v4-dflash2.example.json), fill in the `<...>` paths, and start the server.

#### Option B — `v0.1.42` baseline
1. Check out Strata `v0.1.42`, apply `patches/engine/*.patch` (and `patches/serve/*.diff` if using the historical Python server), and build with HIP for `gfx1030` (`hardware.md`).
2. Copy `config/engine.example.json`, fill in the `<...>` paths, and start the server.

## What mattered most (historical Qwen3.8-Flash-Next `v0.1.42` recipe)

1. **IQ3_XXS instead of IQ3_S.** With 64 GB of RAM the 40 GiB IQ3_XXS experts stay in the page cache and the 47 GiB IQ3_S experts do not. Prefill went up 1.1-3.5x and decode went from 22-41 to 40-45 tok/s from this alone.
2. **gfx1030 prompt paths:** FP16 prompt GEMMs with a rocBLAS tuning table (`STRATA_HIP_PROMPT_F16`, `STRATA_ROCBLAS_TUNING`) and SIMT QSA select. The #3381 prompt attention backport (patch 0005) only runs with int8 KV; with the k8v4 KV of the final config it falls back to the split path and does nothing (see `results/` step 3).
3. **GDN switches** (`STRATA_GDN_HEAD/PP/CONVL2/NOY`, `STRATA_CVEC_FUSE`): +5-12% depending on prompt length.
4. **`STRATA_ROUTE_RESIDENT=1.0`:** +8-18% decode, but it changes the model's output. Check quality on your own tasks.
5. **Leave RAM to the page cache.** Pinning experts in RAM or growing the resident KV made everything slower.

## Limits (historical Qwen3.8-Flash-Next `v0.1.42` recipe)

- One machine, one model. Run counts are small (mostly two to four per cell).
- Engine base is v0.1.42; upstream has moved on (v0.2.8 at the time of writing). Some of this may already be upstream or no longer apply.
- Answer quality at IQ3_XXS, k8v4 and 256K has not been measured end to end.

## Acknowledgments

- Direction, local hardware operation, and final verification: repository owner.
- Long-horizon RDNA2/Zen4 kernel exploration, `v2`/`v3` patches, and `v4` `Stager` DMA fault-recovery hardening & Wave32 boundary study: **GPT Pro**.
- Initial `v0.1.42` recipe curation, independent cross-checks, and documentation: **Claude**.
- `P4`/`P5` decode & 16K prefill patches (`native_mmvq_il`, `DF2_RDNA2` per-shape auto-Q4, Zen4 `POOL_DEP_Q2`, `PF_P5_STAGE`), live ABBA benchmarking, NVMe/PCIe PM mitigation, and repository packaging: **Gemini**.

## License

MIT. The patches are derived from Strata (MIT, Niko1221 and the Strata contributors). Patches 0002, 0003 and 0005 backport Strata PRs #1151, #1167 and #3381 by @Vop3p; the credit for those changes is theirs. In the Qwen4 series, `dense_i8` in patch `0002` is @Vop3p's Strata integration of the int8 GEMM from rdna2-diffusion-sage-hip, published in [Strata PR #7519](https://github.com/Niko1221/Strata/pull/7519) (details in [`patches/qwen4/README.md`](patches/qwen4/README.md#credit)).
