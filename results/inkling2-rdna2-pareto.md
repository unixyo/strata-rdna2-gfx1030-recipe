# 2026-12-04 Inkling-2-Mini (`strata-inkling`) on RX 6900 XT 16 GiB (`gfx1030`): Full-VRAM Pareto Frontier & Lossless Sampled DFlash 2

Patches [`patches/inkling2/0000..0004`](../patches/inkling2/README.md) optimize `strata-inkling` running `OpenUncensored/Inkling-2-Mini-Uncensored` (`18.19 GiB` total checkpoint: `24` physical layers with the middle `12` core layers looped `3x` = `48` virtual visits/token, `128` Top-8 MoE experts/layer, `L0..19` `NVFP4/SF4` + `L20..23` `MXFP8/MX8`, plus `dflash2.safetensors`) on a single **16 GiB AMD Radeon RX 6900 XT (`gfx1030`, RDNA2, Wave32, no WMMA)** under Linux + AMD TheRock ROCm 10.

Every measurement below was taken serially on an idle card (`16.39 MiB` idle baseline verified before and after runs), with `0` register/scratch spills across all new `gfx1030` code objects verified via `llvm-objcopy` + `clang-offload-bundler` + `llvm-readobj --notes`.

---

## 1. End-to-End Progression: Stock `v0.2.24` → `PR #7335` → Final Sealed (`0004`)

| Milestone | VRAM Residency (`24` MoE + `DF2`) | `--bench` 2K Prefill | `--serve(off)` Plain Short Decode | `--serve(auto)` Greedy Short / 2K Decode | `--serve(auto)` Real Chat (`temp=0.7`) |
|---|---:|---:|---:|---:|---:|
| **Stock `v0.2.24` (`70ac2f246`)** | `18/24` (RAM spill) | `349.7 t/s` (`5.86 s`) | `15.8–21.7 t/s` | `21.0–27.1 t/s` | *(host D2H verify)* |
| **+ Upstream `PR #7335` (`dfe1e019f`)** | `18/24` (RAM spill) | `633.5 t/s` (`3.23 s`) | `22.8–27.7 t/s` | `27.1–33.7 t/s` | *(host D2H verify)* |
| **Patch `0001` (`T0`, `sdot4` SF4 MoE)** | `18.2/24` (`4.85 GiB` RAM) | `637.4` cold / `1,079.7` warm | `18.46 t/s` (`32.86` 2K) | `26.18` / `51.26 t/s` | *(host D2H verify)* |
| **Final `0004` (`t2c_q8g32` — Best Balance)** | **`24/24` (`0` spill) + DF2** | **`1,882.0 t/s`** (`1.09 s`) | **`65.66 t/s`** (`61.01` 2K) | **`74.5–77.0`** / **`84.25 t/s`** | **`74.65`** short / up to **`90.47 t/s`** 2K |
| **Final `0004` (`t2c_sf4` — Peak Speed)** | **`24/24` (`0` spill) + DF2** | **`2,062.9–2,067.7 t/s`** (**`0.99 s`**, **`5.91x`**!) | **`64.78 t/s`** (`60.44` 2K) | **`77.7–85.8`** / **`90.28–90.44 t/s`** | **`72.02`** short / **`67.99–69.34 t/s`** 2K |

---

## 2. Empirical Gain vs. Loss Pareto Frontier (`kld-eval` vs CPU FP32 Reference, `n = 128`)

| Tier (`STRATA_INK_RDNA2_TIER`) | Residency | `Mean KLD` (`ΔKLD` vs `T0`) | `Top-1` / `PPL` (`ref 15.272`) | `--bench` 2K / 4K Prefill | `--serve(auto)` Short / 2K Greedy | `--serve(off)` Short / 2K Plain | Free VRAM (`auto` / `off`) |
|---|---|---:|---:|---:|---:|---:|---:|
| **`T0` (`0001` baseline)** | `18.2/24` + DF2 | `0.008103` (`0.00000`) | `96.88%` / `15.493` | `637.4` (`1,079.7` warm) / `546.0` | `26.18` / `51.26 t/s` | `18.46` / `32.86 t/s` | `1,426` / `1,843 MiB` |
| **`t1_lossless`** | `20.5/24` + DF2 | **`0.005279`** (**`-0.00282`!**) | `96.88%` / `15.591` | `1,292.7` / `637.5 t/s` | `31.44` / `40.75 t/s` | `25.57` / `24.29 t/s` | `1,032` / `1,449 MiB` |
| **`t2a_q8g32`** | **`24/24`**, no-DF2 | **`0.008077`** (**`-0.00003`!**) | `96.88%` / **`15.402`** | **`1,913.1`** / **`1,807.3 t/s`** | *(no-DF2)* | **`65.08`** / **`60.82 t/s`** | `627` / `627 MiB` |
| **`t2c_q8g32`** *(Recommended)* | **`24/24` + DF2 (`c512`)** | **`0.008676`** (`+0.00057`) | **`97.66%`** / **`15.381`** | **`1,882.0`** / **`1,776.6 t/s`** | **`74.5–77.0`** / **`84.25 t/s`** | **`65.66`** / **`61.01 t/s`** | **`612`** / `1,115 MiB` |
| **`t2a_hifi`** | **`24/24` + DF2 (`c256`)** | `0.010454` (`+0.00235`) | **`98.44%`** / `15.645` | `1,703.9` (`c256`) / `1,597.1` | `73.60` / `66.4–78.4 t/s` | `64.40` / `60.16 t/s` | `325` / `661 MiB` |
| **`t2c_sf4`** *(Peak Speed)* | **`24/24` + DF2 (`c512`)** | `0.010779` (`+0.00268`) | `95.31%` / `15.541` | **`2,067.7`** (`0.99 s`) / **`1,948.6 t/s`** | **`77.7–85.8`** / **`90.44 t/s`** | `64.78` / `60.44 t/s` | **`648`** / `1,157 MiB` |

### Key Architectural Findings
1. **Why `Q8_g32` was originally `-25%` slower on decode—and how it reached full parity (`48.2 → 65.7 t/s`, `+34.9%`):** The penalty was not per-32 FP32 rescaling, but dispatching a `64x64` GEMM at `B=1` without `sXq+sXs` LDS caching or `sink`/`k_dyn`/`v_dyn` and `WO+attn_sconv` fusion. Adding full-parity Wave32 GEMV (`30–65 VGPR`, `0 spill`) made `t2c_q8g32` match `Q8_row` plain decode while outperforming the baseline checkpoint's `Top-1` (`97.66%` vs `96.88%`) and `PPL` (`15.381` vs `15.493`).
2. **True `gfx1030` Occupancy Model (`1,024 VGPR / SIMD32`, `128 KiB LDS / WGP`):** Under WGP mode, `BM64xBN128` grouped SF4 MoE (`160–196 VGPR`, `31.3 KiB` LDS) was not occupancy-starved—its bottleneck was `72` single-buffered `sync_lds` barriers and zero global-load overlap. Double-buffered software pipelining (`#pragma unroll 1` on `kk=0..3` to eliminate register spills) halved barriers `72 → 36` and cut `B=512` `[MOE-PROF]` `150.4 → 141.5 ms` (`min 137.8 ms`), breaking the 1-second barrier on 2K prefill (`0.99 s`).
3. **FP8 Tree Split-KV Attention (`k3_flash_tree_splitkv_part_fp8`, `37 VGPR / 0 spill`):** Previously, FP8 KV tree verification fell back to the 4-wave non-split `k3_flash_swa_gqa_tree<true>`, burning **`14.18–14.54 ms/step`** at 2K context. Switching to 4-split × 8-wave (`32 waves/head`) cut 2K attention to **`3.45–5.96 ms/step` (`2.44×–4.11×`)**, boosting 2K greedy DFlash2 decode by **`+12.7%` (`80.3 → 90.4 t/s` on `t2c_sf4`)** and **`+15.2%` (`73.1 → 84.3 t/s` on `t2c_q8g32`)**.

---

## 3. Real Chat Sampling (`temperature > 0`) Verification (`0004`)

With `STRATA_INK_RDNA2_SAMPLED_SPEC=1` (default ON on `tier >= 2`), `df2_spec_step_sampled_rdna2` runs tree verification + exact top-128 extraction (`k_rdna2_logits_topk128`, `41 VGPR / 0 spill`, with race-free `s_win` barrier synchronization) + exact SpecInfer/Chen sequential rejection walk (`k_rdna2_tree_verify_stochastic_walk`, `55 VGPR / 0 spill`, LDS `s_p[128]` and `s_wp`), shrinking per-step D2H transfer from **`6.4 MB`** of full-vocabulary logits to **`68 bytes`**.

- **Multi-seed A/B (`temperature=0.7, top_k=40, top_p=0.9, min_p=0.05`, `SAMPLED_SPEC=0 → 1`):**
  - `t2c_sf4`: 5-seed short **`70.68 → 72.02 t/s`** (`+1.9%`), 3-seed 2K **`64.58 → 67.99 t/s`** (`+5.3%`, `75.0%` acc; final smoke `70.64` short / `69.34` 2K / `89.33` 2K greedy).
  - `t2c_q8g32`: 5-seed short **`72.17 → 74.65 t/s`** (`+3.4%`), matched high-acceptance 2K seed (`seed=101`, `118/131` vs `109/130`) **`81.49 → 90.47 t/s`** (`+11.0%`).
- **120-Seed Statistical Lossless Verification (`draft=auto` vs `draft=off` exact `sample_logits`):**
  - Same-seed determinism: **`True`** (`24/24` tokens).
  - Non-finite logits: **`0 / 120`**.
  - Mid-tree truncation (`max_new=3`) + `rollback_slot` + greedy follow-up parity: **`True`** (exact match).
  - Empirical token distribution across positions `0..3`: Pearson $\chi^2 = 0.00,\ 2.17,\ 3.16,\ 1.36$ ($df = 8,\ 10,\ 13,\ 9$; $z = -2.00 \text{ to } -1.75$ — statistically indistinguishable from `draft=off`).

---

## 4. `gfx1030` Code-Object Spill Audit (`llvm-readobj --notes`)

All newly added RDNA2 kernels compile with **`private_segment_fixed_size = 0`, `vgpr_spill_count = 0`, `sgpr_spill_count = 0`**:

| Kernel | VGPR | SGPR | Spill (`VGPR` / `SGPR` / `Priv B`) |
|---|---:|---:|---:|
| `k_rdna2_q8g32_gemv_qkvrg<MC∈{1,4,8,16}>` | `30–65` | `46–56` | `0 / 0 / 0` |
| `k_rdna2_q8g32_gemv_wo<MC∈{1,4,8,16}>` | `30–46` | `46–54` | `0 / 0 / 0` |
| `k_rdna2_q8g32_gemm_64x128_sdot4_db` | `192` | `64` | `0 / 0 / 0` |
| `k_moe_grouped_w13_situ_q8_rdna2_sf4_i8_pipe` | `196` | `94` | `0 / 0 / 0` |
| `k_moe_grouped_w2_rdna2_sf4_i8_pipe` | `196` | `92` | `0 / 0 / 0` |
| `k3_flash_tree_splitkv_part_fp8` | `37` | `43` | `0 / 0 / 0` |
| `k_rdna2_logits_topk128` | `41` | `30` | `0 / 0 / 0` |
| `k_rdna2_tree_verify_stochastic_walk` | `55` | `107` | `0 / 0 / 0` |
