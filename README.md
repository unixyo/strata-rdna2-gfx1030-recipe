# Strata on RDNA2 (gfx1030): a recipe for one RX 6900 XT + 64 GB RAM

[한국어](README.ko.md)

> **Agent-first setup:** coding agents start from [`AGENTS.md`](AGENTS.md): one default path (Qwen4-35B-A3B `Q6_K` on `unixyo/Strata` `research/qwen4-rdna2-20261204`), public core vs optional assets, and the verification gates. No individual environment support is provided.

This repository records how [Strata](https://github.com/Niko1221/Strata) was tuned to run Qwen3.8-Flash-Next on a single **AMD Radeon RX 6900 XT 16 GB** with **64 GB of RAM** under Linux (ROCm). Strata's own documentation lists the RX 6000 packages as "not tested on a real card" and asks RX 6000 owners for reports; this is one such report, with the settings, patches and measurements in one place.

**Result on this machine:** about 1,200-1,300 tok/s prefill on fresh 9.7K-119K prompts, 50-64 tok/s decode on short follow-up requests, 256K context, vision on. The same box started the day at 382-414 tok/s prefill (9.7K) and 26-37 tok/s decode.

> **2026-12-09 Qwen4-35B-A3B Upstream Status & Follow-Up (`unixyo/Strata` [`research/qwen4-rdna2-20261204`](https://github.com/unixyo/Strata/tree/research/qwen4-rdna2-20261204) and a private companion experiment repository):** Changes from two upstream Strata PRs from this RX 6900 XT stack have landed in releases through separate commits, while the original PRs themselves were closed without being merged (`merged: false`): **PR `#8318`** (`fused_gr` `Q8_0` `q8_inject` fix + `gr_parity` test changes, incorporated into `#8211` and shipped in `v0.2.28` / engine `0.1.76`, where the added test also caught an upstream CUDA `ptxas` codegen bug) and **PR `#8315`** (RX 6900 XT Q6_K benchmark documentation/results at a `384K` configured context, landed in commit `559c5cb952` and shipped in `v0.2.29`). Five remaining engine PRs were rebased onto `main` `3c18849d1` (`v0.2.29`+), with `STRATA_IDX_FP16` support added to the `block_scores_multi_tiled_kernel` new in `v0.2.29`, and carried forward as fresh draft PRs (`#8316`→`#8984`, `#8407`→`#8985`, `#8323`→`#8986`, `#8322`→`#8987`, `#8319`→`#8988`). After rebasing, targeted HIP build and unit/parity checks were run on RX 6900 XT for each PR (exact verified commits are listed in each PR body); the 128K KL/PPL checks and full end-to-end serve benchmarks were not re-run after rebasing. The fork branch `research/qwen4-rdna2-20261204` additionally carries the RDNA2 HIP `STRATA_WITH_LOOP` port (`Sol62-v1` / `alesha_v3` `THINK_ONLY`), `Eke-Hive` 2-stage Korean code-switching logit filter (`qwen4-ko-filter`), `SuffixDrafter v5`, and `--draft-conf-think`. For our long multi-session `384K` serving on this 64 GB RAM machine, we used `--kv-resident 40960` to reduce the KFD stalls we observed with PCIe KV streaming beyond `20K`, and `--conversation-cache-slots 0` to avoid conversation-cache memory pressure (in this workload, host RAM pressure had led to swap-thrash watchdog aborts).
>
> **2026-12-06 Qwen4-35B-A3B (`Q6_K`, 384K) Update ([`patches/qwen4/`](patches/qwen4/README.md), [`results/qwen4-35b-a3b-384k-q6k-rdna2.md`](results/qwen4-35b-a3b-384k-q6k-rdna2.md), [`config/engine.qwen4-384k-q6k.example.json`](config/engine.qwen4-384k-q6k.example.json)):** Runs Qwen4-35B-A3B from its `Q6_K` GGUF (no lower-bit re-pack) with a **`384K` configured context** (`--max-context 393216 --kv int8 --kv-resident 20480`; speed measured with prompts up to `16,058` tokens, quality scored at about `128K`) and DFlash2 on one **16 GiB RX 6900 XT** + Ryzen 7 7800X3D + 64 GB, with `4,884` of `10,240` experts (`47.7%`) in VRAM and the rest in pinned RAM. Seven patches on Strata `0.2.25` development commit `4e4ec7e28` (`PR #7774` + `#7786/#7782/#7784/#7797`): `gfx1030` decode kernels, bitwise zero-repack `Q6_K` expert kernels, W8A8 `dense_i8` prompt GEMMs, a `kv_stream` short-session fast path, opt-in FP16 QSA indexer keys and adaptive-tier seeding. On an already-patched build, moving experts from mmap to a pinned RAM arena, the adaptive-tier settings, `STRATA_Q6K_RDNA2=2` and `STRATA_L3_PF` off take the greedy `strata_bench` (one run per arm) to **`2,105.5 tok/s` 4K prefill (`+28.2%`)**, **`2,457.0 tok/s` 16K**, **`103.8 tok/s` chat (`+41.4%`)** and **`107.9 tok/s` agent decode (`+40.3%`)**, agent first token `2.76 → 1.67 s`. Gates: `STRATA_Q6K_RDNA2=2` bitwise (`max_abs 0.000e+00`), `STRATA_IDX_FP16=1` 128K KL `0.0274` (PPL `6.4648 → 6.4630`), `STRATA_ADAPT_CHECKRES=1` `256 windows, 0 with mismatches`. Cells with KFD GPU pauses (up to `16.4 s` on one 16K request) are marked; the baseline's 16K request carried one, so its `+62.2%` is overstated. `STRATA_DENSE_I8` and `STRATA_GR_RDNA_Q8_MODE=3` are W8A8 paths without end-to-end quality numbers.
>
> **2026-12-04 Inkling-2-Mini (`strata-inkling`, `v0.2.24` + `PR #7335`) Update ([`patches/inkling2/`](patches/inkling2/README.md), [`results/inkling2-rdna2-pareto.md`](results/inkling2-rdna2-pareto.md)):** Brings the looped-MoE `Inkling-2-Mini` (`18.19 GiB` original checkpoint) (`24 -> 48` visits/token) + `DFlash2` to **`24/24` Full-VRAM residency (`0` PCIe spill, `612–648 MiB` free)** on a single **16 GiB RX 6900 XT** with `0` VGPR/SGPR spills across all new `gfx1030` kernels. Combines Wave32 `sdot4` SF4 MoE with double-buffered software pipelining (`BM64×BN128`, `196 VGPR`), full-parity `Q8_g32` + col-2027 outlier-pin trunk, MSE-opt `L20..23 MX8 -> SF4` transcoding, 4-split FP8 tree Split-KV (`14.5 → 3.45–5.96 ms` at 2K), and race-free on-GPU lossless sampled `DFlash2` (`temperature > 0`, `120`-seed $\chi^2$ verified). Lifts stock `v0.2.24` (`349.7 t/s` 2K prefill / `15.8–27.1 t/s` decode) to **`2,067.7 tok/s` 2K prefill (`0.99 s`, `5.91×`)** and **`90.4 tok/s` 2K greedy DFlash2** with the peak-speed tier `t2c_sf4`, **`65.7 tok/s` plain decode** and **`84.3 tok/s` 2K DFlash2 with `Top-1 = 97.66%` / `PPL = 15.381` beating baseline** with the balanced tier `t2c_q8g32`, and **`72–90 tok/s` real `temperature=0.7` chat**.
>
> **2026-11-28 P4 + P5 + v4 Update (`patches/v2/0006-*.patch`, `0007-*.patch`, [`results/v4-p4-p5-and-stager-hardening.md`](results/v4-p4-p5-and-stager-hardening.md)):** Adds bit-exact **P4** decode/CPU optimizations (`STRATA_MMVQ_RDNA2_IL=1`, per-shape `DFlash2` `Q4_0` auto-dispatch `STRATA_DF2_RDNA2=1`, Zen 4 `Q2_0` 1-batch `STRATA_POOL_DEP_Q2=1` → **`DFlash2` Track A `86.17 → 91.16 tok/s`, `+5.79%`**), **P5** 16K prefill staging (`STRATA_I8_RDNA2_P5=1`, `STRATA_PF_P5_STAGE=1` → **16K combine `-57.85%`, `16k_r1` TTFT `12.97 → 12.61 s`**), and permanent **v4 `Prefill::Stager` multi-request DMA fault-recovery hardening** (`47/47` CPU fault-injection scenarios PASS with zero added fence on the normal path). Also documents the Wave32 boundary study (`WY` triangular GDN `0.33–0.91×` vs `DPP8`, `TM15`, QSA/MT) with non-winning candidates kept default `0`, plus sanitized `v4` configs ([`config/engine.v4-exact.example.json`](config/engine.v4-exact.example.json), [`config/engine.v4-dflash2.example.json`](config/engine.v4-dflash2.example.json)).
>
> **2026-11-27 v3 Update (`patches/v2/0005-v3-rdna2-zen4-exact-kernels.patch`, [`results/v3-exact-kernels.md`](results/v3-exact-kernels.md)):** Adds 6 opt-in exact RDNA2/Zen 4 kernels (`STRATA_GDN_RDNA2=2`, `STRATA_QSA_RDNA2_LDS=1`, `STRATA_MMVQ_RDNA2_ROWS=1`, `STRATA_IQ512_EXACT_DOWN=1`, `STRATA_I8_RDNA2_SINGLE=1`, `STRATA_EXP_MODE=10`) combined with `STRATA_IQ512_EXACT_GU=1` (CTest 28/28, settings 8/8, Metal `stubs_neon.cpp` strict syntax PASS). In warm symmetric ABBA on a dedicated PCIe Gen4 NVMe (`--vram-reserve-mib 896`, `LM_I8` ON, text-only), routing-off **`EXACT_V3`** reaches **`56.8–68.3 tok/s`** (`+10.4% to +14.8%` vs `EXACT_V2` on `short`/`4k_r1`/`4k_r2`, peak **`69.19 tok/s`**, step latency `-7.0% to -9.9%` across all 5 cases), while approximate-routing **`MTP6_V3`** cuts step latency `-3.5% to -4.2%` across all 5 cases (peak **`98.76 tok/s` / `15.60 s`**). First `gfx1030` **DFlash2** (`selq4`, `STRATA_DF2_GEMM4=15`, `--spec 6 --draft-conf 0.5`) 2-track ABBA shows **`+155` expert slots** (`-305 MiB` VRAM) and beats `MTP6` on coding (**`101.2 tok/s`**, `+13.7%`, peak `105.9`), 4K structured (`+5.0%`), and essays (`+10.7%`), while `MTP6` stays faster (`+4.5–5.9%`) on high-entropy `temp=1.0` creative fiction & casual chat.
>
> **2026-11-26 v2 Update (Custom Patched Build on Strata `2af30ccaa`, tag `v0.2.21.1` = Terminal version):** Opt-in Phase 1/2 RDNA2 patches ([`patches/v2/`](patches/v2/README.md), [`results/v2-phase1-2.md`](results/v2-phase1-2.md); non-standard text-only runs, `n=1–2`) show **50–59 tok/s** warm 4K–16K decode with approximate routing OFF (`EXACT_P2` routing-off ref) and **89–101 tok/s** with approximate routing ON (`P1_MTP6`, output-changing `STRATA_ROUTE_SMART`), cut matched 16K direct SSD reads by **-55.5%** (`53.97 → 23.99 GiB`, `-11.4%` prefill time / `+12.9%` tok/s via `STRATA_LM_I8=1`), add lower-drift `P2_CAL` (`-66.1%` excess NLL vs `SMART v1` on one 808-token check, 8/8 rubric + `finish_reason=="stop"`), bundle a CPU-only verified Zen 4 AVX-512 exact IQ Gate/Up patch (`STRATA_IQ512_EXACT_GU=1`, not run in E2E tables), and add fail-closed `O_DIRECT` error handling + a read-only NVMe watchdog ([`scripts/nvme_watchdog.py`](scripts/nvme_watchdog.py)).

| | |
|---|---|
| [`hardware.md`](hardware.md) | The machine, ROCm build, engine build flags |
| [`results/qwen4-35b-a3b-384k-q6k-rdna2.md`](results/qwen4-35b-a3b-384k-q6k-rdna2.md) | **2026-12-06 Qwen4-35B-A3B `Q6_K` 384K:** mmap baseline → daily config (`2,105.5 t/s` 4K, `103.8 t/s` chat, `107.9 t/s` agent decode), accuracy gates, KFD pause table |
| [`patches/qwen4/`](patches/qwen4/README.md) | **2026-12-06 Qwen4-35B-A3B patches `0001..0007`** on Strata `0.2.25` development commit `4e4ec7e28` (`PR #7774` + `#7786/#7782/#7784/#7797`) |
| [`results/inkling2-rdna2-pareto.md`](results/inkling2-rdna2-pareto.md) | **2026-12-04 Inkling-2-Mini:** `24/24` Full-VRAM Pareto frontier (`2,068 t/s` 2K `0.99 s`, `90.4 t/s` 2K DF2, `t2c_q8g32` `Top-1 97.66%`, `temp=0.7` 120-seed lossless verification) |
| [`patches/inkling2/`](patches/inkling2/README.md) | **2026-12-04 Inkling-2-Mini patches `0000..0004`** on Strata `v0.2.24` (+ squashed `PR #7335` base) |
| [`results/`](results/README.md) | Historical v0.1.42 measurements, VRAM breakdown, real-use request shape |
| [`results/v4-p4-p5-and-stager-hardening.md`](results/v4-p4-p5-and-stager-hardening.md) | **2026-11-28 P4+P5+v4:** `DFlash2` `91.16 tok/s` (`+5.8%`), 16K combine `-57.85%`, `Stager` `47/47` DMA fault hardening, and Wave32 `WY` GDN boundary notes |
| [`results/v3-exact-kernels.md`](results/v3-exact-kernels.md) | **2026-11-27 v3:** 6 new exact RDNA2/Zen 4 kernels (`0005`), synthetic verification, Gen4 NVMe warm ABBA (`EXACT_V3` +10–15%, `MTP6_V3`), and Linux NVMe/PCIe PM notes |
| [`results/v2-phase1-2.md`](results/v2-phase1-2.md) | **2026-11-26 v2:** custom-build Phase 1/2 ABBA (`n=1–2`), 16K `LM_I8` I/O, 808-tok routing drift & 8-task completion check, CPU-only AVX-512 verification, and storage mitigations |
| [`rejected.md`](rejected.md) | What was tried and lost on this hardware (updated 2026-12-06) |
| [`config/`](config/engine.v4-dflash2.example.json) | Sanitized example configs (`engine.example.json` v0.1.42; `v2`/`v3`; **`engine.v4-exact.example.json` & `engine.v4-dflash2.example.json` v4**; **`engine.qwen4-384k-q6k.example.json` Qwen4-35B-A3B 384K**) |
| [`patches/`](patches/README.md) | v0.1.42 patches (`patches/engine/`, `patches/serve/`) and **v2–v4 opt-in patches `0001..0007` on `2af30ccaa`** ([`patches/v2/`](patches/v2/README.md)) |
| [`scripts/nvme_watchdog.py`](scripts/nvme_watchdog.py) | Continuous read-only sysfs NVMe health/temperature watchdog + unit tests (`test_nvme_watchdog.py`) |

Related: the [RDNA2 gfx1030 AI optimization handbook](https://github.com/unixyo/rdna2-gfx1030-ai-handbook) collects operator-level measurements from the same machine. Its §9.18 covers later Strata prefill research (typical-J tiles, the warm bottleneck), which builds on this recipe and does not change its settings.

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
