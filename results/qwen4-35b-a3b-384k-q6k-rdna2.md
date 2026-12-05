# 2026-12-06 Qwen4-35B-A3B (`Q6_K`, 384K) on RX 6900 XT 16 GiB (`gfx1030`) + Ryzen 7 7800X3D: Hybrid VRAM/RAM Experts with `--kv int8` and DFlash2

Patches [`patches/qwen4/0001..0007`](../patches/qwen4/README.md) and the config [`config/engine.qwen4-384k-q6k.example.json`](../config/engine.qwen4-384k-q6k.example.json) run Qwen4-35B-A3B from a `Q6_K` GGUF (`40` MoE layers × `256` experts, top-8; one expert is `2.46 MiB` in `Q6_K`, `24.6 GiB` for all `10,240`) on Strata `4e4ec7e28` with a 384K window (`--max-context 393216`). About half of the experts fit in VRAM; the rest stay in pinned host RAM and run on the CPU when routed and missing.

---

## 0. Setup

- **Machine** ([`hardware.md`](../hardware.md)): AMD Radeon RX 6900 XT 16 GB (`gfx1030`, RDNA2, Wave32, no matrix cores, PCIe 4.0 x16), AMD Ryzen 7 7800X3D (8C/16T), 64 GB DDR5-5200 (2 × 32 GB). Ubuntu 26.10, Linux `7.3.0-11-generic`, AMD TheRock ROCm 10.0.0 (HIP `7.15.26333`) for `gfx103X`.
- **Engine:** Strata `0.2.25` (engine `0.1.73`) at `4e4ec7e28` + `0001..0007` (`cc0fa3709`), HIP build for `gfx1030`.
- **Weights:** the GGUF's own types: `Q6_K` experts, and the `Q8_0` hyper-connection projections that `STRATA_HC_Q8=1` uses as stored. No lower-bit re-quantized pack. Some compute paths round differently from the reference (Section 3).
- **Placement:** `--expert-cache auto --vram-reserve-mib 512` gives `4,884` expert slots (`11.74 GiB`, `47.7%` of the experts) and leaves `670 MiB` free after the drafter and graphs. The adaptive tier (`--adapt-every 2 --adapt-decay 0.97 --adapt-swaps 48`, `STRATA_ADAPT_FETCH=2`) swaps routed experts into the slots.
- **Context and KV:** `--max-context 393216 --kv int8 --kv-resident 20480`: `KV streaming: 20480 of 393216 cells per QSA layer in VRAM, the K/V in 3.87 GiB of pinned RAM`. The engine warns: `--max-context 393216 is past the model's trained context of 262144 and no rope scaling is active`.
- **Drafting:** DFlash2 `selq4` drafter (`Q4_0`, `242 MiB` of VRAM), `--spec 6 --draft-conf 0.25 --lookup-chain 2 --draft-tap block-input`.
- **Benchmark:** Strata's `strata_bench` against the running server, **temperature 0 (greedy)**, one run per arm. Chat: 3 short questions × 100 new tokens (median and range). 4K / 16K: one fresh prompt each (`4,020` / `16,058` tokens), 24 new tokens. Agent: one 6-turn tool session (prompts `546 → 14,948` tokens); first-token time is the median of turns 1–5, decode the median of 5 turns. "Skip-prefill" runs leave out the 4K/16K prompts. Runs were serial; the card was back at `16.4 MiB` after each server stop.
- **Expert hits:** routed expert lookups found in VRAM, summed over the measured requests of a run (engine log).
- **Daily sampling:** temperature `0.75`, `top_p 0.95`, `min_p 0.05` (`top_k 0`). The 128K quality panel in Section 3 uses it; the speed runs do not.

---

## 1. Stage by Stage: mmap Baseline → Phase 1 → `L3_PF=0` → `cc0fa3709`

⚠ marks a cell in which at least one of the requests it summarizes carried a KFD pause (Section 4). A pause is an upper bound on the slowdown and cannot be subtracted.

| Stage | What changed | Chat decode tok/s | 4K prompt tok/s (TTFT) | 16K prompt tok/s (TTFT) | Agent decode tok/s | Agent TTFT | Expert hits |
|---|---|---:|---:|---:|---:|---:|---:|
| **`v3_res896`** (start) | Earlier build of this branch; `--mmap-experts`, `--vram-reserve-mib 896` (`4,728` slots, `1,064 MiB` free), `STRATA_Q6K_RDNA2=1`; `STRATA_ADAPT_OVERLAP=1` + `STRATA_ADAPT_OVERLAP_RESIDENT=1` set, but the engine kept overlap off (`not with STRATA_ADAPT_LAG / STRATA_ADAPT_NOWAIT`) | `73.4` (`70.3–104.4`) | `1,642.2` (`2.47 s`) | ⚠ `1,514.9` (`10.62 s`) | ⚠ `76.9` (`31.0–81.3`) | ⚠ `2.76 s` | `90.00%` |
| **`q6k2_r512`** (Phase 1) | Experts in a pinned RAM arena (no `--mmap-experts`), reserve `512` (`4,884` slots, `670 MiB` free), overlap switches removed; `STRATA_ADAPT_FETCH=2`, `STRATA_Q6K_RDNA2=2`, `STRATA_ROW_PF=8192`, `STRATA_SIDE_MIXER=2` + `STRATA_L3_PF=1`, `STRATA_PLE_COMPACT=1`, `STRATA_PLE_COPY_STREAM=1`, `GPU_PINNED_MIN_XFER_SIZE=1000000` | `100.6` (`72.8–186.4`) | `2,108.2` (`1.93 s`) | `2,460.4` (`6.55 s`) | ⚠ `96.2` (`74.8–103.0`) | ⚠ `1.66 s` | `93.35%` |
| **`2_0a`** (skip-prefill X-ray) | Phase 1 + `STRATA_DECODE_TIMING=1` | `108.3` (`87.1–167.4`) | – | – | ⚠ `108.2` (`105.2–121.1`) | ⚠ `1.63 s` | `92.53%` |
| **`2_0d`** (skip-prefill X-ray) | `2_0a` with `STRATA_L3_PF=0` | **`118.6`** (`94.9–146.7`) | – | – | **`114.8`** (`106.7–133.4`) | `1.63 s` | `92.40%` |
| **`final_b0`** | `cc0fa3709`, daily config with `STRATA_ADAPT_SEED/ACROSS/SATBOOST` off | ⚠ `104.3` (`91.2–156.2`) | ⚠ `1,912.4` (`2.12 s`) | ⚠ `2,225.7` (`7.24 s`) | ⚠ `105.5` (`96.5–114.5`) | ⚠ `1.65 s` | `93.26%` |
| **`final_all_clean`** (= daily config) | `cc0fa3709`, all on | ⚠ **`103.8`** (`91.7–177.4`) | **`2,105.5`** (`1.93 s`) | **`2,457.0`** (`6.56 s`) | ⚠ **`107.9`** (`79.0–116.6`) | ⚠ **`1.67 s`** (`1.07–4.04`) | `93.32%` |

`STRATA_L3_PF` is unset in `final_*`; the engine turns it on by itself only on cards with 13 GiB of VRAM or less, so it is off on this card.

The baseline config already set the kernel switches of the earlier patches (`STRATA_MMVQ_RDNA2_IL`, `STRATA_RDNA2_HEAD`, `STRATA_ROUTE_WIN`, `STRATA_DENSE_I8*`, `STRATA_GR_RDNA_Q8_MODE=3`, `STRATA_IDX_FP16`, `STRATA_ROPE_TABLE_LAZY`, ...). This table therefore measures expert placement, the adaptive-tier and prefetch settings, `STRATA_Q6K_RDNA2` mode `2` and `0007`, not the patches against stock Strata, which was not benchmarked on this model.

- **Start → daily config:** 4K prompt **`+28.2%`** (`1,642.2 → 2,105.5`, both requests pause-free), chat decode **`+41.4%`**, agent decode **`+40.3%`**, agent first token **`-39.5%`** (`2.76 → 1.67 s`). The 16K figure reads `+62.2%`, but the baseline's 16K request carried a `5,767 ms` pause, so that number overstates the gain by an unknown amount. The baseline's agent turns 1, 3 and 4 and the daily run's agent turn 3 and chat question 2 (the chat median) also carried pauses.
- **Prefill gain is all Phase 1.** Every pause-free run since then reads `2,094.7–2,108.2 tok/s` at 4K and `2,457.0–2,463.4 tok/s` at 16K (`q6k2_r512`, `2_3a_b0` in Section 2, `final_all_clean`).
- **`STRATA_L3_PF=0`** is the largest same-build decode step: agent `+6.1%`, chat `+9.5%` (`2_0a → 2_0d`). With `STRATA_L3_PF=1` the engine logs `expert pool: static row slices on`; the last three agent turns took `20.76 / 21.06 / 22.54` against `20.33 / 20.41 / 21.51 ms` per decode window.
- Skip-prefill rows run a different request sequence with decode timing on; compare them only with each other.

---

## 2. `0007` on the Same Build: Adaptive Tier Switches Off vs On

| Run | Build | `STRATA_ADAPT_SEED/ACROSS/SATBOOST` | Chat decode tok/s | 4K prompt tok/s | 16K prompt tok/s (TTFT) | Agent decode tok/s | Agent TTFT | Expert hits |
|---|---|---|---:|---:|---:|---:|---:|---:|
| `2_3a_b0` | `0007` before the audit fixes | off | `101.6` (`97.6–200.4`) | `2,094.7` | `2,463.4` (`6.55 s`) | ⚠ `111.1` (`101.8–116.1`) | ⚠ `1.73 s` | `92.62%` |
| `2_3c_all` | same | on | `117.7` (`109.0–144.0`) | ⚠ `2,008.3` | ⚠ `1,089.9` (`14.76 s`) | ⚠ `111.3` (`104.6–115.8`) | ⚠ `1.64 s` | `93.14%` |
| `final_b0` | `cc0fa3709` | off | ⚠ `104.3` (`91.2–156.2`) | ⚠ `1,912.4` | ⚠ `2,225.7` (`7.24 s`) | ⚠ `105.5` (`96.5–114.5`) | ⚠ `1.65 s` | `93.26%` |
| `final_all_clean` | `cc0fa3709` | on | ⚠ `103.8` (`91.7–177.4`) | `2,105.5` | `2,457.0` (`6.56 s`) | ⚠ `107.9` (`79.0–116.6`) | ⚠ `1.67 s` | `93.32%` |

- On `cc0fa3709`: chat `-0.5%`, agent decode `+2.3%`, agent first token `1.65 → 1.67 s`, expert hits `+0.06` points. On the earlier build: agent `+0.2%`, chat `+15.8%` (three questions with wide ranges), hits `+0.52` points. At one run per arm this shows **no decode gain beyond run-to-run spread**.
- The off runs' prompt cells differ by build and pauses: against the pause-free `2_3a_b0`, the daily run reads `+0.5%` at 4K and `-0.3%` at 16K.
- The switches act as designed; the daily run logs `STRATA_ADAPT_SEED: 266 prompt tokens seeded the adaptive tier (32 missing experts); the round before the first window swapped 35`. They stay on in the daily config because no loss was measured, hits rose slightly in both pairs, and the residency check below found no mismatch.

---

## 3. Accuracy Gates

The 128K panel reads one `129,000`-token prompt (C++ code, Korean technical text, English prose) and scores `512` follow positions (`200 / 152 / 160`) with the daily sampler (temperature `0.75`, `top_p 0.95`, `min_p 0.05`). KL is the mean per-position KL against the reference run; PPL is over the same follow tokens, so a ratio below `1` alone is not a quality gain.

| Gate | Reference | Result |
|---|---|---|
| `STRATA_Q6K_RDNA2=2` expert kernels | mode `0` | `native_expert_parity`: `q6k_rdna2=2 vs mode0 (sizes 0..8, grid=3/9, perm dst): hq bitwise equal, down bitwise equal (max_abs 0.000e+00) -> ok` |
| `STRATA_IDX_FP16=1` + `STRATA_ROPE_TABLE_LAZY=1`, 128K | FP32 indexer, same config (PPL `6.4648`) | mean KL **`0.0274`**, top-1 agreement `93.55%`, PPL **`6.4648 → 6.4630`** (`×0.9997`); sparse-cell overlap `99.974%` |
| `--kv int8 --kv-resident 20480`, 128K | `--kv fp16` (PPL `6.5372`) | mean KL `0.0238`, top-1 agreement `94.14%`, PPL `×0.989` (`k8v4`: KL `0.0416`; `q4`: KL `0.0459`) |
| `STRATA_ADAPT_SEED/ACROSS/SATBOOST=1` + `STRATA_ADAPT_CHECKRES=1` (skip-prefill run) | the engine's slot table | `res check: 256 windows, 0 with mismatches (0 entries), 0 layer-windows with CPU experts and no activation published` |
| `STRATA_MMVQ_RDNA2_IL=1`, `STRATA_ROUTE_WIN=1` | single-column / per-token paths | `mmvq_il_parity: OK (every case, T 1-8, rows 1/2/4 and the table, bitwise)`; `route_window_parity OK` |

**Not bit-exact in the daily config** (each measured where a number is given):

- `--kv int8`: KL `0.0238` at 128K.
- `STRATA_IDX_FP16=1`: KL `0.0274` at 128K.
- `STRATA_DENSE_I8=1` (+ options): the dense prompt GEMMs as W8A8. It matches its own int8 reference; its end-to-end KL/PPL was **not measured**.
- `STRATA_GR_RDNA_Q8_MODE=3`: W8A8 on the `Q8_0` hyper-connection projections (the patched default is `0`, W8A32). End-to-end quality **not measured**.
- `STRATA_ADAPT_FETCH=2`: "not bit-exact" in Strata's settings register. It, `STRATA_ADAPT_NOWAIT=1` and the `0007` switches decide which experts sit in VRAM in a given window, and so which experts run on the GPU or the CPU.

---

## 4. KFD GPU Pauses (`paused the GPU`)

The engine reports when the amdgpu/KFD driver stopped the GPU: `the graphics driver paused the GPU for 4096 ms during this request while Linux moved memory the GPU uses; the request was slower by up to that much`. The figure is an upper bound on what the request lost, so the tables above mark the affected cells instead of correcting them.

| Run | Measured requests with a pause (ms) | Total |
|---|---|---:|
| `v3_res896` | 16K `5,767`; agent t1 `2,334`, t3 `888`, t4 `196` | `9,185 ms` |
| `q6k2_r512` | agent t2 `113` | `113 ms` |
| `2_0a` | agent t3 `1,850` | `1,850 ms` |
| `2_0d` | none (one in warm-up, `7,400`) | `0` |
| `2_3a_b0` | agent t5 `191` | `191 ms` |
| `2_3c_all` | 4K `173`; 16K `16,398`; agent t0 `620`, t1 `946`, t3 `4,027` | `22,164 ms` |
| `final_b0` | chat q3 `194`; 4K `366`; 16K `1,360`; agent t1 `576` | `2,496 ms` |
| `final_all_clean` | chat q2 `150`; agent t3 `4,338` | `4,488 ms` |
| `final_all_checkres` | agent t2 `5,280`, t3 `298`, t4 `2,336`, t5 `2,528` | `10,442 ms` |

- Pauses show up under every configuration, the baseline included, and differ between runs of the same build: the same 16K prompt cost `14.76 s` with a `16,398 ms` pause in `2_3c_all` and `6.56 s` with none in `final_all_clean`. They do not follow one switch.
- On this machine `vm.compaction_proactiveness` is `20` (the kernel default): the kernel compacts memory in the background, which moves pages. To try it off: `sudo sysctl -w vm.compaction_proactiveness=0` (until reboot). **Not measured:** whether it removes these pauses was not tested, and linking them to proactive compaction is an inference from the engine's message, not a trace.

---

## 5. Limits

- One machine, one model, one run per arm (chat: three questions; agent: five turns of one session). Differences of a few percent are within what a single run can show.
- No stock-Strata run of this model: the end-to-end gain of `0001..0006` over `4e4ec7e28` is not isolated (Section 1).
- KFD pauses touch most runs (Section 4); only cells without ⚠ are pause-free.
- Quality was measured at 128K only. `STRATA_DENSE_I8` and `STRATA_GR_RDNA_Q8_MODE=3` have no end-to-end numbers, nothing beyond 128K was scored, and positions past `262,144` are beyond the trained context. `--rope-scaling yarn --rope-scale 1.5` measured worse at 128K ([`rejected.md`](../rejected.md)), so the config uses none.
- The speed numbers are greedy; speed at the daily sampler was not part of these runs.
- `0001..0005` do not register their switches; `tools/test_settings_register.py` fails with 19 unregistered names on this tree ([`patches/qwen4/README.md`](../patches/qwen4/README.md)).
