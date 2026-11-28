# v2–v4 Patches (Base: Strata `2af30ccaa` / v0.2.21.1)

Apply in order on top of upstream [Niko1221/Strata](https://github.com/Niko1221/Strata) commit `2af30ccaa0729177c4725ee2073f72bf550e2f86`. All performance flags are **opt-in (default OFF)**; safety/fault-recovery hardening in `0003` and `0007` adds zero overhead on the normal success path.

| Patch | Commit / Scope | Exact vs Approx | Notes |
|---|---|---|---|
| `0000-standalone-iq512-exact-gu.patch` | Standalone Zen 4 AVX-512 exact IQ Gate/Up (`STRATA_IQ512_EXACT_GU=1`) | **Bit-exact** | Use alone on `2af30ccaa` if you only want CPU optimization (do not apply together with `0004`). |
| `0001-phase1-rdna2-kernels-and-smart-v1.patch` | Phase 1: `STRATA_EXP_MODE=9`, `STRATA_RDNA2_HEAD=1`, `STRATA_SKIP_ZERO_PCIE=1`, `STRATA_HC_REQ4`/`STRATA_HC_REQ8`, `STRATA_ROUTE_SMART` v1 | Mixed (`EXP_MODE=9`, `RDNA2_HEAD`, `SKIP_ZERO_PCIE` exact; `HC_REQ4`/`HC_REQ8`, `ROUTE_SMART` opt-in output-changing) | `EXP_MODE=9` verified 0 differing bits across 10 real GGUF layers (`G=24, T=4`). |
| `0002-phase2-hybrid-odirect-lm-i8-smart-v2-mtp.patch` | Phase 2: `STRATA_PF_DIRECT_HYBRID=1` (4-thr default), `STRATA_LM_I8=1`, `STRATA_ROUTE_SMART_V2`, `STRATA_ADAPT_COLD_CAP`, `STRATA_MTP_ADAPT` | Mixed (`HYBRID_DIRECT`, `MTP_ADAPT` exact; `LM_I8` `KL=3.55e-5`; `SMART_V2` opt-in approx) | Apply after `0001`. |
| `0003-phase2-hardening-fail-closed-metal-stubs-register.patch` | Fail-closed `copy_blob_hybrid`/`Prefill::Stager` on `EIO`/`ENODEV`/`ENXIO`, Metal stubs (`stubs_neon.cpp`), `settings-register.json` | Hardening / integration | Apply after `0002`. `tools.test_settings_register` 8/8 PASS. |
| `0004-integrate-avx512-exact-iq-gu.patch` | Integrates `STRATA_IQ512_EXACT_GU=1` onto `0003` (with merged `settings-register.json`) | **Bit-exact** | Apply after `0003` (replaces `0000` in the full stack). |
| `0005-v3-rdna2-zen4-exact-kernels.patch` | **v3 (2026-11-27):** `STRATA_GDN_RDNA2=1|2` (GT4/GT8 DPP8), `STRATA_QSA_RDNA2_LDS=1` (`k8v4` query LDS bijection), `STRATA_MMVQ_RDNA2_ROWS=1` (`Q6_K` 1-row), `STRATA_IQ512_EXACT_DOWN=1` (Zen 4 AVX-512 `IQ4_NL` Down), `STRATA_I8_RDNA2_SINGLE=1` (OWN-I8 single LDS), `STRATA_EXP_MODE=10` (singleton `TN=1`) | **Exact** (`I8_RDNA2_SINGLE` bit-exact with `LM_I8` OWN-I8) | Apply after `0004`. Keep `STRATA_I8_RDNA2=0` when using `STRATA_I8_RDNA2_SINGLE=1`. |
| `0006-p4-p5-rdna2-decode-and-prefill.patch` | **P4+P5 (2026-11-28):** `STRATA_MMVQ_RDNA2_IL=1` (+ `STRATA_MMVQ_IL_WIDE=1`), `STRATA_DF2_RDNA2=1` (per-shape `DFlash2` `Q4_0` auto-dispatch), `STRATA_POOL_DEP_Q2=1` (Zen 4 `Q2_0` 1-batch `dep_task`), `STRATA_I8_RDNA2_P5=1` (`TM=10/12/13`), `STRATA_PF_P5_STAGE=1` (`dwordx4` combine `-57.85%` + async H2D stage issuer) | **Bit-exact** (`P4` decode/CPU + `I8_RDNA2_P5`) / exact staging (`PF_P5_STAGE`) | Apply after `0005`. `DFlash2` Track A `86.17 -> 91.16 tok/s` (`+5.79%`); 16K TTFT `12.97 -> 12.61 s`. Leave `STRATA_DF2_GEMM4` unset/`0` when using `STRATA_DF2_RDNA2=1`. |
| `0007-v4-stager-fault-hardening-and-wave32-kernels.patch` | **v4 (2026-11-28):** Multi-request `Prefill::Stager` post-H2D DMA fault-recovery hardening (`stager.inc`, `stager_fault_test.cpp`: `47/47` fault scenarios PASS) + 5 Wave32 research candidates kept **default OFF** (`STRATA_GDN_RDNA2_WY`, `STRATA_QSA_RDNA2_PROMPT`, `STRATA_I8_RDNA2_V4`, `STRATA_EXP_RDNA2_MT`, `STRATA_PF_V4_DMA_RING`) | **Hardening** (zero fast-path overhead) + research archive | Apply after `0006`. Closes the async H2D pinned-source reuse/release lifetime boundary under CUDA/HIP event or stream drain failures. |

```bash
git clone https://github.com/Niko1221/Strata.git && cd Strata
git checkout 2af30ccaa0729177c4725ee2073f72bf550e2f86
git am /path/to/strata-rdna2-gfx1030-recipe/patches/v2/000[1-7]-*.patch
```

Note: `patches/engine/*.patch` (for Strata `v0.1.42`) are preserved untouched for historical reproducibility; upstream `2af30ccaa` already includes `#1151` (`STRATA_SELECT_SIMT`) and `#1167` (`STRATA_ROCBLAS_TUNING`). All patches carry Strata's MIT license.
