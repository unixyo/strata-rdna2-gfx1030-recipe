# 2026-11-28 P4 + P5 + v4 Update: Decode/Prefill Polish & Stager DMA Fault Hardening

Patches [`0006-p4-p5-rdna2-decode-and-prefill.patch`](../patches/v2/0006-p4-p5-rdna2-decode-and-prefill.patch) and [`0007-v4-stager-fault-hardening-and-wave32-kernels.patch`](../patches/v2/0007-v4-stager-fault-hardening-and-wave32-kernels.patch) build directly on top of `0001..0005` (`2af30ccaa`).

---

## 1. P4 Decode & Zen 4 CPU (`0006`, All Bit-Exact, Opt-In)

| Flag | Target | Mechanism | Measured Gain |
|---|---|---|---|
| `STRATA_MMVQ_RDNA2_IL=1` (+ `STRATA_MMVQ_IL_WIDE=1`) | `gfx1030` 80-CU Wave32 `native_mmvq` | Interleaved `Q8_1` row-table dispatch across `T=1..8` (yields `n_out >= 32768` vocab/head to `rdna_kq_mmvq` when `STRATA_RDNA2_HEAD=1`) | Bitwise identical across 35 geometries (`T=1..8`, rows `1/2/4`) |
| `STRATA_DF2_RDNA2=1` | `gfx1030` `DFlash2` drafter (`dflash2.cu`) | Per-shape `Q4_0` GEMM auto-dispatch (`variants 21/30/31/38`) across all 8 Flash-Next `DFlash2` shapes when `STRATA_DF2_GEMM4` is unset/`0` | Bitwise identical to variant 1; combined `P4` lifts **`DFlash2` Track A `86.17 → 91.16 tok/s` (`+5.79%`)** |
| `STRATA_POOL_DEP_Q2=1` | Zen 4 CPU `ExpertPool` (`pool.cpp`) | Extends one-batch mode-7 `dep_task` path to `Q2_0` down layers (`n_ff == FF`, `n_embd == H`), quantizing per-expert `ActQ` without the inter-phase barrier | Bitwise identical (`pool_dep_q2_parity` PASS) |

> **Important `serve.server` config note for `DFlash2`:** Placing `--draft dflash2` inside `args` alone is stripped by `drafting.apply`. Always specify top-level `"drafting": "dflash2"` and `"user_args": ["--draft-model", "...", "--spec", "6", "--draft-conf", "0.5"]` as shown in [`config/engine.v4-dflash2.example.json`](../config/engine.v4-dflash2.example.json).

---

## 2. P5 16K Layer-Major `OWN-I8` Prefill (`0006`, Opt-In)

- **`STRATA_I8_RDNA2_P5=1`:** Adds `TM=10/12/13` tiling specializations on top of `STRATA_I8_RDNA2_SINGLE=1` (verified bit-exact against baseline `OWN-I8` in `native_i8_parity`).
- **`STRATA_PF_P5_STAGE=1`:** Vectorizes `combine` scatter-add via `float4` (`dwordx4`, **cutting 16K combine kernel time by `-57.85%`**) and overlaps async H2D ring staging (`lm_issue_worker`), lowering warm `16k_r1` TTFT from **`12.97 s → 12.61 s` (`-2.75%`)**.

---

## 3. v4 Multi-Request `Prefill::Stager` Fault-Recovery Hardening (`0007`, Permanent Keep)

Closes the async H2D pinned-source lifetime hazard where `hipMemcpyAsync` had already been enqueued on the copy stream, but a subsequent event record, event wait, or stream drain failed:

1. Publishes the first fault (`code`, `layer`, `expert`) and halts new work claims immediately.
2. Advances completion watermarks and unblocks waiters **only after** a verified copy-stream drain succeeds.
3. Marks failed event-wait or drain paths as **persistently poisoned**, preventing subsequent requests (even empty or larger buffer-reallocation requests) from overwriting or freeing pinned host memory while DMA may still be in flight.
4. Recovers cleanly on a later request once stream synchronization succeeds; if the final destructor/release fence itself fails to prove DMA quiescence, terminates fail-closed (`_Exit`) instead of freeing live pinned pages.
5. Adds **zero mutexes or stream synchronizations** on the normal error-free fast path. Verified across **47/47 fault-injection scenarios** (`stager_fault_test`) against the production `stager.inc` implementation.

---

## 4. v4 Wave32 Kernel Boundary Study (`0007`, Kept Default OFF)

Five additional Wave32 kernel hypotheses (`STRATA_GDN_RDNA2_WY`, `STRATA_QSA_RDNA2_PROMPT`, `STRATA_I8_RDNA2_V4`, `STRATA_EXP_RDNA2_MT`, `STRATA_PF_V4_DMA_RING`) were implemented end-to-end without dogmatic `0-bit` pre-filtering and evaluated via symmetric ABBA + a 4,096-token log-probability panel:

- **Chunkwise WY triangular-solve GDN (`STRATA_GDN_RDNA2_WY`):** Ran at **`0.33–0.91×`** of `P4+P5` `DPP8_NOY` on `gfx1030`. Without matrix cores (WMMA/MFMA), triangular matrix formation/inversion overhead exceeds SIMT `DPP8` state recurrence.
- **2-pass `sdot4` QSA prompt & multi-token `T=5,6` experts (`QSA_RDNA2_PROMPT=1` + `EXP_RDNA2_MT=1`):** Showed isolated microbenchmark wins (`1.51×` sparse masked QSA; `1.16–1.20×` uniform `T=5,6` groups) and a small `DFlash2` gain (`+1.65% / +4.72%` under buffered I/O), but regressed `EXACT/MTP6` 16K prefill (`12.18 → 12.80 s`, `+5.11%`) and increased 16K held-out PPL by `+1.23%` (worst case `+3.70%`).

Accordingly, **`P4 + P5 + v4 Stager hardening` (with all five v4 experimental kernel switches `0`) is the recommended configuration** for `gfx1030`. Full derivations and raw tables are archived in [`strata-rdna2-phase2-research/reports/REPORT_V4_STRATA.md`](https://github.com/unixyo/strata-rdna2-phase2-research).
