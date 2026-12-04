# Inkling-2-Mini RDNA2 (`gfx1030`) Patches (Base: Strata `v0.2.24` / `70ac2f246`)

Apply in order on top of upstream [Niko1221/Strata](https://github.com/Niko1221/Strata) tag `v0.2.24` (`70ac2f246`).

Because upstream [PR #7335](https://github.com/Niko1221/Strata/pull/7335) (`pr/ink-rdna2-prompt`, commit `83f5ccaea`) is still open at the time of packaging, `0000-upstream-pr7335-rdna2-base.patch` bundles its squashed diff so the full stack reproduces cleanly from a stock `v0.2.24` checkout. If PR #7335 has already been merged into your base tree, skip `0000` and apply `0001..0004` on top of it.

| Patch | Scope | Quality / Exactness | Key Switches |
|---|---|---|---|
| `0000-upstream-pr7335-rdna2-base.patch` | Squashed upstream PR #7335 (`rocBLAS` FP16 prompt GEMMs, tiled prompt attention, decode KV splits, `MOE_PROF`) | Upstream baseline | `STRATA_INK_ROCBLAS`, `STRATA_INK_ATTN_TILED`, `STRATA_INK_PIN_CORE` |
| `0001-hip-rdna2-sdot4-sf4-moe-and-pinned-sdma.patch` | Zero-spill Wave32 `v_dot4_i32_i8` (`sdot4`) SF4 W4A8 grouped MoE prefill + pinned SDMA staging | Lossless vs SF4 W4A8 (`KLD = 0.008103`) | `STRATA_INK_RDNA2_SF4_I8=1` (default ON, `=0` rollback) |
| `0002-hip-rdna2-24-24-full-vram-pareto-tiers-flashattn2-q8-mx8.patch` | `24/24` Full-VRAM Pareto tiers on 16 GiB cards: Wave32 FlashAttn-2, persistent `Q8_row`/`Q8_g32` + col-2027 outlier pin trunk, `90.4 dB` 2-pass / 1-pass `MX8` `sdot4`, MSE-opt `L20..23 MX8 -> SF4` transcoder with portable `>= 4 GiB` disk cache guard, host-pinned embed + `Q8_row` unembed | Opt-in tiers (`t1_lossless` improves KLD to `0.005279`; `t2a_q8g32` matches baseline at `0.008077`; `t2c_q8g32` beats baseline `Top-1 97.66%` / `PPL 15.381`) | `STRATA_INK_RDNA2_TIER={t1_lossless, t2a_q8g32, t2c_q8g32, t2a_hifi, t2c_sf4}`, `STRATA_INK_SF4_CACHE=1` |
| `0003-hip-rdna2-seal-q8g32-fast-sf4-moe-pipe-df2-ratio.patch` | Full-parity `Q8_g32` fast GEMV (`sXq+sXs` LDS + `sink/kdyn/vdyn` + `WO+attn_sconv` fusion) & double-buffered `64x128x32` GEMM, double-buffered software-pipelined `BM64xBN128` SF4 MoE (`196 VGPR`, `0 spill`), All-SF4 (`tier 3`) `DFlash2` `window ratio = 6.50` default, CMake HIP `DEPFILE` fix | Exact to `0002` tiers (zero KLD regression) | `STRATA_INK_RDNA2_Q8G32_FAST=1`, `STRATA_INK_RDNA2_SF4_PIPE=1`, `STRATA_INK_DFLASH2_RATIO` (`=0` opts out) |
| `0004-hip-rdna2-fp8-tree-splitkv-and-sampled-dflash2.patch` | 4-split FP8 KV tree attention (`k3_flash_tree_splitkv_part_fp8`, `37 VGPR`, `0 spill`, 2K attention `14.5 -> 3.45-5.96 ms`), on-GPU lossless sampled `DFlash2` tree verification (`temperature > 0`, SpecInfer/Chen exact walk, `0` full-vocab D2H), `sc_logits_` `invalidate_graph()` fix | Lossless (`120`-seed Pearson $\chi^2 = 0.00\text{–}3.16$, `df = 8–13`, `0` non-finite, exact rollback parity) | `STRATA_INK_RDNA2_SAMPLED_SPEC=1` (default ON on `tier >= 2`, `=0` rollback) |

## Apply & Build

```bash
git clone https://github.com/Niko1221/Strata.git && cd Strata
git checkout v0.2.24
git am /path/to/strata-rdna2-gfx1030-recipe/patches/inkling2/000[0-4]-*.patch

# Configure and build strata-inkling for gfx1030 (example using AMD TheRock ROCm 10)
source /path/to/rocm10-gfx103x/env.sh
cmake -S engine -B build-hip-ink -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DSTRATA_ENABLE_HIP=ON -DSTRATA_ENABLE_CUDA=OFF \
  -DSTRATA_HIP_ARCHS=gfx1030
cmake --build build-hip-ink --target strata-inkling -j
```

## Recommended Launch Profiles (Single RX 6900 XT 16 GiB)

- **Best Quality + Speed All-Rounder (`t2c_q8g32` — beats baseline `Top-1` & `PPL`, `24/24` + `DFlash2` in VRAM, `612 MiB` free):**
  ```bash
  STRATA_INK_RDNA2_TIER=t2c_q8g32 STRATA_INK_SF4_CACHE=1 \
    ./build-hip-ink/src/inkling2/strata-inkling --serve --native \
    /path/to/inkling-2-mini-uncensored/model.safetensors.index.json \
    --kv fp8 --parallel 1 --draft auto
  ```
- **Peak Speed (`t2c_sf4` — sub-1s 2K prefill at `2,068 tok/s`, `90.4 tok/s` 2K DFlash2, `648 MiB` free):**
  ```bash
  STRATA_INK_RDNA2_TIER=t2c_sf4 STRATA_INK_SF4_CACHE=1 \
    ./build-hip-ink/src/inkling2/strata-inkling --serve --native \
    /path/to/inkling-2-mini-uncensored/model.safetensors.index.json \
    --kv fp8 --parallel 1 --draft auto
  ```
- **Zero-ΔKLD Exact Baseline Match (`t2a_q8g32` — `Mean KLD 0.008077`, `ΔKLD = -0.00003`, `24/24` plain decode `65.1 tok/s`):**
  ```bash
  STRATA_INK_RDNA2_TIER=t2a_q8g32 STRATA_INK_SF4_CACHE=1 \
    ./build-hip-ink/src/inkling2/strata-inkling --serve --native \
    /path/to/inkling-2-mini-uncensored/model.safetensors.index.json \
    --kv fp8 --parallel 1 --draft off
  ```

All patches carry Strata's MIT license.
