# Tried and rejected on gfx1030 + 64 GB

Measured on the machine in `hardware.md`. "Rejected" means it was slower, unstable or did not run here; it may still help on other hardware.

| What | Result |
|---|---|
| `--resident-budget-gib 32` (pin experts in RAM) | MemAvailable fell to 6.5-9.9 GiB, warm 9.7K +55% slower (21-23 s vs 14 s), warm 19.8K and 119K ended in HTTP 503 / timeouts, boot 3x longer. Pinned memory blocks the page cache from giving memory back. Lower budgets (16-24 GiB) are not recommended either. |
| Decode bundle: `Q8_PACKED`, `Q6_PACKED`, `MMVF_ROWS`, `ATTN_LANECELL`, `EXPERT_V2`, `TSUM`, `LFUSE`, `GDN_SPLIT`, `QFUSE`, `PLE_BATCH` | No decode gain (49-51 either way), warm prefill consistently -4 to -7%. The gains reported on gfx1151 did not carry over. Measured as one bundle, not switch by switch. Notes from the source: `EXPERT_V2` only acts on IQ3_S gate/up, so it does nothing on IQ3_XXS layers; `Q8_PACKED` and `Q6_PACKED` allocate a second VRAM copy of the packed weights, which takes room from the expert cache (a likely, unconfirmed cause of the prefill loss). `MMVF_ROWS` alone was 9-43% slower than the default kernel on its own benchmark (bit-identical output). |
| `STRATA_PF_PAD=1` + `STRATA_PF_GEMM=1` | Boots, then every request returns 503. Does not run on this card. |
| `--kv-resident 20480` / `32768` | Decode -18 to -21% and RAM pressure |
| `--adapt-swaps 192`, `--adapt-every 2` | Decode dropped |
| `STRATA_ROUTE_TAIL_SKIP=7` | Within noise |
| `STRATA_SH_STREAM=1` | No effect |
| `STRATA_HC_PERSIST=1` (backport of the upstream persistent HC kernel) | On hold, not adopted. The operator alone was 1.35-2.1x faster (bit-identical), but a whole-model A-B-B-A (one run per cell) showed no repeatable decode gain. By the share of the decode window it touches, the ceiling is about 3%. The backported runtime path also has no fail-closed handling when its grid barrier times out. |
| `STRATA_HIP_ADAPT_KERNEL_COPY` | Present in 0.1.42 (upstream #884). It is a workaround for an SDMA stall during adaptive swaps, not a speed switch. Not used here. |
| QSA K8V4 prompt attention (lets the #3381 kernel read k8v4 KV) | Withdrawn. The attention stage was 24-28% faster and the kernel output matched, but whole-request 119K prefill stayed in the old band (about 1,319 vs 1,258-1,316 tok/s), and the first cold 119K request after promotion died with a GPU memory fault (page not present, HTTP 503). That is the only GPU fault in this server's logs. |
| Conversation cache | Promoted, then withdrawn in favour of `STRATA_PREFILL_CPU_SHARE=auto` |
| `--kv-grow` | Not available in the 0.1.42 HIP build. Upstream added a HIP path in 0.2.0-beta; not tested here. |

General lesson for this machine: any setting that takes more RAM away from the page cache lost. With 64 GB the remaining big levers are more RAM, a newer engine, or more VRAM.

## 2026-11-26 additions (Strata `2af30ccaa` / v0.2.21.1)

| What | Result |
|---|---|
| `STRATA_IO_PREFETCH=0` | Severe cold-decode regression (`19.9 tok/s`, `CPU 97.2 ms/win`, `124,952` major faults for `519.6 MB`). Disabling `STRATA_IO_PREFETCH` turns off `io_fill_` 1.6 MiB demand `pread`s even when `PF_AHEAD=0`. Always keep `STRATA_IO_PREFETCH=1 STRATA_IO_PF_AHEAD=0 STRATA_IO_PF_STAGE=0`. |
| `STRATA_SPEC_COST=1` | Cold-miss windows (`70–80 ms`) poisoned its per-width EMA cost estimates for `T=5,6`, leaving `avgT = 2.30–2.48` (slower than fixed `--spec 4` `3.06–3.62`) even after VRAM warmed up. Replaced by `STRATA_MTP_ADAPT`. |
| `STRATA_EXPERTS_SEQ_READAHEAD=1` (`MADV_SEQUENTIAL`) alone | Insufficient under ~31 GiB available RAM (`4k_r1` `43.4 s` / `1.06M` major faults, `16k_r1` `92.5 s` / `2.12M` faults) because buffered readahead still thrashes the LRU page cache across a 40 GiB scan. |
| `STRATA_ADAPT_OVERLAP=1` with `STRATA_SKIP_ZERO_PCIE=1` | Automatically disabled by the engine when on-device residency planning is active. |
| `STRATA_PF_DIRECT_HYBRID=1` at 12 stager threads | Sustained ~6.89 GB/s scanning coincided with a KIOXIA EXCERIA PRO NVMe controller drop (`CSTS=0xffffffff`, `-19 ENODEV`). Lowered default to **4 threads** (`6,598 MB/s` = 95.8% peak, 1/3 queue depth), made `copy_blob_hybrid`/`Prefill::Stager` **fail-closed** on `EIO`/`ENODEV`/`ENXIO`, added continuous read-only sysfs watchdog (`scripts/nvme_watchdog.py`), and removed swap from the model SSD. |
| `STRATA_LM_I8=1` with `--spec 6`, `--vision`, and `--vram-reserve-mib 768` | Left `736 MiB` free VRAM after graph capture (50 MiB short of the `786 MiB` 16K super-chunk threshold), silently falling back to chunk-major. Raising to `--vram-reserve-mib 896` leaves `874 MiB` free and reliably activates `LM_I8` (with `--vision` OFF, `768` left `888 MiB` free). |
| `STRATA_IQ4NL_PAIR_ROWS=1` (CPU IQ4_NL down two-row; experimental, not in `patches/v2/`) | Bit-exact, but multi-core 7-worker pool A/B regressed down-phase time by **+5.99% slower** (`1.852 -> 1.963 ms`). Not adopted. |

## 2026-11-27 additions (Strata v3 exact-kernel study)

| What | Result |
|---|---|
| QSA paired-score attention candidate | Bit-exact, but regressed `n_q=256` to **0.866×** (resident) / **0.822×** (masked). Removed from production flags (diagnostic only). |
| OWN-I8 `64×64` smaller tile (`STRATA_I8_TM=9`) | Raised queried occupancy `1 → 2`, but lost data reuse / arithmetic intensity and ran **19.45–26.52% slower**. Replaced by `STRATA_I8_RDNA2_SINGLE=1` (keeps `128×128` tile, halves LDS buffers). |
| `STRATA_I8_RDNA2_SINGLE=1` combined with `STRATA_I8_RDNA2=1` | On large 128-group cache-exceeding weights (`IQ3_XXS / Q2_0`), enabling both regressed by **-2.21%** (`0.9784×`). Keep `STRATA_I8_RDNA2=0` when enabling `STRATA_I8_RDNA2_SINGLE=1`. |
| Unconditional `STRATA_EXP_MODE=10` `TN=1` / global `STRATA_NO_MMVQ_ROWS2` | `TN=1` regressed `2+`-entry groups to **0.45–0.79×** (restricted to `max_group_entries==1` supported pairs); global 1-row MMVQ regressed `Q8_0` out / `Q3` projections and large `Q6_K` `NC=5` (restricted to measured `Q6_K` `K=2560` geometries). |

## 2026-11-28 additions (Strata v4 Wave32 boundary study)

| What | Result |
|---|---|
| Chunkwise WY triangular-solve GDN (`STRATA_GDN_RDNA2_WY`) | Mathematically valid chunkwise reformulation, but ran at **0.33–0.91×** of `STRATA_GDN_RDNA2=2` (`DPP8_NOY`) on `gfx1030` because Wave32 SIMT without matrix cores spends more work forming/solving the intra-chunk triangular system than running direct `DPP8` recurrence. Kept `0`. |
| `STRATA_I8_RDNA2_V4` (`TM=15` OWN-I8 tile) | Ran at **0.90–0.95×** of `P5` (`STRATA_I8_RDNA2_P5=1` `TM=10/12/13`). Kept `0`. |
| `STRATA_QSA_RDNA2_PROMPT=1` + `STRATA_EXP_RDNA2_MT=1` as global defaults | Improved sparse masked synthetic QSA (`1.51×`), uniform `T=5,6` expert groups (`1.16–1.20×`), and buffered `DFlash2` (`+1.65%` / `+4.72%`), but regressed `EXACT/MTP6` 16K prefill by **+5.11%** (`12.179 → 12.801 s`), decode by **-4.12%**, and raised 16K held-out PPL by **+1.23%** (up to `+3.70%` on English 16K). Kept default `0`. |
| `STRATA_PF_V4_DMA_RING` | Did not beat `STRATA_PF_P5_STAGE=1` on real 16K prefill. Kept `0`. |

## 2026-12-04 Inkling-2-Mini (`strata-inkling`, RX 6900 XT 16 GiB) — Disproved & Removed

| Candidate | Measured Result | Why It Lost on `gfx1030` |
|---|---|---|
| `Q8ROW_32K` (`32 KiB` XOR-swizzled `Q8_row` GEMM, `125 VGPR`) | `-2.1%` 2K prefill (`1,998 → 1,957 t/s`) | Splitting `4× ds_read_b128` into `16× ds_read_b32` + XOR index math outweighed LDS savings under `128 KiB/WGP`. Removed. |
| `SF4_BM32` (`BM32×BN64` grouped SF4 MoE, `77 VGPR`, `7.8 KiB` LDS) | `-21.7%` 2K prefill (`1,998 → 1,565 t/s`; MoE `150.1 → 217.2 ms`) | `gfx1030` physical VGPR pool is `1,024/SIMD32` (not `256`); halving the tile doubled `X` reads and caused hot-expert weight re-reads. Double-buffered `BM64×BN128` (`196 VGPR`, `0 spill`) won instead. Removed. |
| `Active Q8_16` compacted verify (`B = 5..16`, `45–73 VGPR`) | `+4.1%` vs legacy FP16 active (`73.7 → 76.7 t/s`), but lost to default `EXACT_ROWS=1` direct `fdot2` (`77.6 / 79.6 t/s`) | At `B = 7..8` average tokens per active expert is only `1.20×` (`56 / 46.6`), so 6 extra launches + strided loads + 72 barriers outweighed 17% weight deduplication while losing exact-row parity. Removed. |
| `DF2_CAL` hardcoded `kv_ms = 0.012 * kv_span` | Boosted `t2a_hifi` short to `80.78 t/s`, but regressed `t2c_q8g32` 2K (`72.5 → 53.85 t/s`) | Over-penalized 2K verify steps on `All-SF4`; replaced by lossless `df2_ratio_ = 6.50` default on `tier 3` + 4-split FP8 tree Split-KV. Removed. |
| RDNA2 `DFlash2` runner-up sibling tree fan-out (`emit_runner_up = true`) | Regressed `t2c_sf4` `short_greedy` (`81.48 → 78.38 t/s`) and `short_t06` (`79.49 → 66.43 t/s`) | On a `128`-expert Top-8 MoE (`4.48 MB/expert × 48 visits`), each extra sibling node expands expert-union GDDR6 bandwidth more than its marginal acceptance value. Pure linear chains win on RDNA2. Disabled. |

## 2026-12-06 Qwen4-35B-A3B (`Q6_K`, 384K, RX 6900 XT 16 GiB) — Disproved & Removed

Details and run conditions: [`results/qwen4-35b-a3b-384k-q6k-rdna2.md`](results/qwen4-35b-a3b-384k-q6k-rdna2.md). Speed rows are greedy `strata_bench` runs, one per arm.

| Candidate | Measured Result | Why It Lost on `gfx1030` |
|---|---|---|
| Lower-bit expert sets (`allQ3`, `Sq4_MIq3`, `planA` uniform / by routing profile; experts rounded to 2–4 bits and stored back as `Q6_K`, quality only) | 128K mean KL `0.109–0.234` vs `Q6_K`, top-1 agreement `79.7–87.7%`, PPL `×1.010–×1.092` | About 4–10× the KL of the not-bit-exact paths that were kept (`--kv int8` `0.0238`, `STRATA_IDX_FP16=1` `0.0274`). Experts stay in the GGUF's `Q6_K`. |
| `--rope-scaling yarn --rope-scale 1.5` | 128K mean KL `0.0690` vs no scaling, top-1 agreement `90.0%`, PPL `6.4648 → 6.6479` (`×1.028`) | Costs quality inside the trained range. The config runs 384K without rope scaling; positions past `262,144` were not scored. |
| `STRATA_L3_PF=1` (next-layer CPU expert L3 prefetch) | Same build, skip-prefill: turning it off gave agent `108.2 → 114.8` (`+6.1%`), chat `108.3 → 118.6 tok/s` (`+9.5%`); the on run had one `1,850 ms` pause | With it on the engine logs `expert pool: static row slices on`, and decode windows ran `0.4–1.0 ms` longer (`20.76–22.54` vs `20.33–21.51 ms`). Left unset, which is off on cards above 13 GiB. |
| `STRATA_PIN_BY_NEED=1` + `STRATA_ARENA_PIN_GIB=14` | `pin by need: 2613 ranges, 13.23 GiB pinned`, then `mlock failed (raise ulimit -l)` and `2613 ranges registered (14332 MiB), the cap was reached`; agent `98.0 → 89.8` (`-8.4%`), chat `88.3 → 87.3 tok/s` | Thousands of pinned ranges hit the lock limit and lost decode. Both runs carried KFD pauses (up to `4,534 ms`), so the size of the loss is rough. |
| `STRATA_SH_STREAM=1` | Agent `114.8 → 98.6` (`-14.1%`), chat `118.6 → 106.5 tok/s` (`-10.2%`), no pauses in either measured run | Slower on this stack; not traced further. |
| `--spec 7` (`--draft-conf 0.15` / `0.0`), `--draft-conf 0.35`, `--draft-conf 0.45` + `--adapt-swaps 96` | Against `--spec 6 --draft-conf 0.25`: `--spec 7` agent `93.6` / `92.8` vs `114.8`, chat `95.4` / `87.6` vs `118.6` (the `0.15` run had two pauses, up to `467 ms`); `0.35`: agent `96.4` vs `108.2`, chat `88.7` vs `108.3` (with pauses up to `4,736 ms`); `0.45` + `96` swaps: `103.8` / `106.0` | Every longer or looser draft lost. Inferred, not traced: each extra verified token routes more experts into windows already bound by expert misses (`47.7%` of experts in VRAM). |
| GDN lazy commit (port from basalt) | `commit graph 0.250 ms GPU on average over 300 commits` | At most about `1.2%` of a `20–23 ms` decode window. Not implemented. |
| Multi-token `q6k_dot<NT>` / `int8` pre-unpacked CPU expert kernels (port from basalt) | `kq_cpu_bench`: `nt 1 threads 8: 49.8 GB/s of weights (0.432 ms per expert per thread)`; live pool `experts=23335 entries=27151` (`nt = 1.164` tokens per expert run) | Multi-token kernels pay only when one expert serves several tokens; live decode averages `1.16`, and the one-token kernel already reads `49.8 GB/s`. Not implemented. |
| Block verification for DFlash2 (from gufo) | Analysis only, not run | DFlash2 proposes point-mass drafts; the analysis found no expected gain over token-by-token matching. Not implemented. |
