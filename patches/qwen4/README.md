# Qwen4-35B-A3B RDNA2 (`gfx1030`) Patches (Base: Strata `0.2.25` development commit `4e4ec7e28`)

Apply in order on top of commit `4e4ec7e28` (Strata `0.2.25`, engine `0.1.73`). That commit is upstream [PR #7774](https://github.com/Niko1221/Strata/pull/7774) at head `ac85058ca` with the heads of four more upstream pull requests merged into it, in this order:

| Order | Pull request | Head merged | Subject of that head |
|---:|---|---|---|
| 1 | [#7786](https://github.com/Niko1221/Strata/pull/7786) | `0eed9de89` | `tools: add qwen4_mtp_rt.py for Qwen4-35B-A3B GGUF MTP packing (IQ4_NL / native)` |
| 2 | [#7782](https://github.com/Niko1221/Strata/pull/7782) | `411887d78` | `serve: scope Qwen4 thinking_enabled and coerce non-dict tool args` |
| 3 | [#7784](https://github.com/Niko1221/Strata/pull/7784) | `d42ff55e7` | `qwen4_intake: sync MTP indexer layout and serve test_tool_format` |
| 4 | [#7797](https://github.com/Niko1221/Strata/pull/7797) | `e57ee194e` | `dflash2: generalize isomorphic CUDA drafter and serve gating for q4_lite` |

The merge commits exist only on the fork branch [`unixyo/Strata` `research/qwen4-rdna2-20261204`](https://github.com/unixyo/Strata/tree/research/qwen4-rdna2-20261204). Its commit `cc0fa3709` is exactly `4e4ec7e28` + `0001..0007` and is the tree measured in the results; the branch head has since moved on with later opt-in commits (`ae1efb162` at the time of the 2026-12-09 update), and `cc0fa3709` remains its ancestor. Each patch here was made with `git format-patch 4e4ec7e28..cc0fa3709`, and its `git patch-id --stable` matches its commit (7/7). `0002`'s commit message has one credit paragraph added after export (see [Credit](#credit)); its diff is unchanged. For a fresh install, follow the repository's [`AGENTS.md`](../../AGENTS.md).

| Patch | Scope | Quality / Exactness | Key Switches |
|---|---|---|---|
| `0001-perf-q4_lite-gfx1030-Round-1-decode-kernels-rdna_gr-.patch` | Round 1 decode kernels: `rdna_gr` lite path, `gr_down_q8` (`RPW=2`, `0` spill), batched 256-expert router (`exact256`, on top of `STRATA_ROUTE_WIN`) with the gated `LFUSE` combine, GDN/QSA decode, interleaved `Q6_K` HIP `native_mmvq` (`IlQ6K`), `RDNA2_HEAD` LM head | `mmvq_il_parity` bitwise (`T 1-8`, rows `1/2/4`); `route_window_parity`, `gr_parity` pass | `STRATA_ROUTE_WIN=1`, `STRATA_MMVQ_RDNA2_IL=1`, `STRATA_RDNA2_HEAD=1`, `STRATA_GR_Q8_R2` |
| `0002-perf-gfx1030-Round-2-A1-Q6_K-Q6_K-zero-repack-Wave32.patch` | Round 2: zero-repack Wave32 `Q6_K` gate/up + down expert kernels; `dense_i8` (@Vop3p's Strata integration, published in [PR #7519](https://github.com/Niko1221/Strata/pull/7519); see [Credit](#credit)): the dense prompt GEMMs as W8A8 (`int8` weights per row, `int8` activations per token) with Hadamard rotation, `QV2`, `XREUSE`, `F32O` and the `UPMIX` epilogue | `STRATA_Q6K_RDNA2=1/2` bitwise vs mode `0` (`max_abs 0.000e+00`, `native_expert_parity`). `dense_i8` matches its own int8 reference (`dense_i8_parity: all ok`) but is **not** exact against the FP16 prompt GEMM; its end-to-end KL/PPL was not measured | `STRATA_Q6K_RDNA2=2`, `STRATA_DENSE_I8=1` (+ `_ROT`, `_ROT64`, `_QV2`, `_F32O`, `_UPMIX`, `_XREUSE`) |
| `0003-perf-gfx1030-Round-3-rdna_gr-raw-Q8_0-sdot4-safe-q8_.patch` | Round 3: `rdna_gr` on the GGUF's raw `Q8_0` hyper-connection projections with `sdot4`, a safe `q8_tail`, the `q4_lite` `IlQ6K` table | Mode `0` = W8A32; mode `3` = W8A8 (activations rounded to int8, end-to-end quality not measured) | `STRATA_GR_RDNA_Q8_MODE` |
| `0004-fix-gfx1030-address-Sol-Fable-audit-P0-P1-findings-a.patch` | External audit fixes: `__threadfence()` restored in `q8_tail`, default `STRATA_GR_RDNA_Q8_MODE` back to `0` (W8A32), `gfx1030`-only guard on the `exact256` router and the gated combine, one `q8_cnt` guard for both `rdna_gr` paths, and an upstream bug where five `gr_up_q8*` kernels skipped `q8_inject`-only calls | `gr_parity` extended (accuracy bounds vs a BF16 single-token reference, captured-graph double replay, null `q8_cnt`) and passing | — |
| `0005-perf-kv_stream-identity-resident-short-session-fast-.patch` | `kv_stream`: a fast path while every K/V block a session can name sits in its slot (no streaming bookkeeping), an overflow (out-of-bounds) guard, OOM eviction across graph variants; an opt-in register top-k for short sessions | `kv_stream_parity` (streamed vs resident K/V, bitwise) and `kv_window_parity` pass, including a new overflow case (`1027` distinct blocks for `1024` slots, `0 failures`). **On by default** (`STRATA_KV_SHORT_FAST=0` turns it off). `STRATA_SELECT_SHORT=1` stays off: on `gfx1030` its kernel spills `76 B` and decoded `58.76` against `62.83 tok/s` | `STRATA_KV_SHORT_FAST`, `STRATA_SELECT_SHORT` |
| `0006-perf-qsa-rope-add-opt-in-STRATA_IDX_FP16-and-STRATA_.patch` | `STRATA_IDX_FP16=1` (HIP only): the QSA indexer's pooled keys in FP16 with FP32 accumulation (`-240 MiB` at 384K); `STRATA_ROPE_TABLE_LAZY=1`: no RoPE cos/sin table when native rope and the native QSA indexer are on and no MTP layer is loaded (`-96 MiB` at 384K); both registered in `settings-register.json` | `IDX_FP16` at 128K: mean KL `0.0274`, PPL `6.4648 → 6.4630`, `99.974%` sparse-cell overlap; the default FP32 kernels' ISA is unchanged. `ROPE_TABLE_LAZY` only skips a table nothing reads | `STRATA_IDX_FP16=1`, `STRATA_ROPE_TABLE_LAZY=1` |
| `0007-perf-adapt-add-opt-in-STRATA_ADAPT_SEED-ACROSS-and-S.patch` | Serve adaptive tier (ports of basalt's rules): `STRATA_ADAPT_SEED` (the prompt's routing seeds the counts, one round before the first window), `STRATA_ADAPT_ACROSS` (one ranking over all layers; only where every layer's blob has the same size, and never a layer's last slot), `STRATA_ADAPT_SATBOOST` (a `4x` round after a saturated one, within the resident RAM mode's exchange buffers); strict value parsing, all three off under `--adapt-async` | Off (default): `69/69` `.cu.o` byte-identical, `adapt_rank_test` OK. All on: `STRATA_ADAPT_CHECKRES=1` `256 windows, 0 with mismatches`. They change which experts sit in VRAM, so which experts run on the GPU or the CPU | `STRATA_ADAPT_SEED=1`, `STRATA_ADAPT_ACROSS=1`, `STRATA_ADAPT_SATBOOST=1` (+ `STRATA_ADAPT_SEED_TOKENS`, `_KEEP`, `_TOP`) |

Patches `0001..0005` do not add their switches to `terminal/data/settings-register.json`: on this tree `tools/test_settings_register.py` reports 19 unregistered names (`STRATA_DENSE_I8*`, `STRATA_GR_Q8_R2`, `STRATA_GR_RDNA_Q8_MODE`, `STRATA_KV_SHORT_FAST`, `STRATA_MMVQ_RDNA2_IL`, `STRATA_Q6K_RDNA2`, `STRATA_RDNA2_HEAD`, `STRATA_SELECT_SHORT`). `0006` and `0007` register theirs.

## Verification (RX 6900 XT, `gfx1030`)

- `verify_gate parity`, 10 GPU tests on `0001..0003`: `tap_plan_test`, `native_dense_types_parity`, `native_i8_parity`, `native_expert_parity`, `gdn_parity`, `qsa_parity`, `dflash2_q4_parity`, `mmvq_il_parity` (`OK (every case, T 1-8, rows 1/2/4 and the table, bitwise)`), `route_window_parity`, `dense_i8_parity`: all pass.
- After `0004`/`0005`: `gr_parity`, `kv_stream_parity` and `kv_window_parity` pass (`RCs: kv_stream=0 kv_window=0 gr=0`).
- `0006`: the 128K quality run in the table above (`IDX_FP16` against the FP32 indexer).
- `0007`: `adapt_rank_test` OK; with the three switches off, `69/69` `.cu.o` are byte-identical to the tree without them; all on, `STRATA_ADAPT_CHECKRES=1` reports `256 windows, 0 with mismatches (0 entries)`.
- Full serve benchmarks of the whole stack: [`results/qwen4-35b-a3b-384k-q6k-rdna2.md`](../../results/qwen4-35b-a3b-384k-q6k-rdna2.md).

## Apply & Build

The exact base is easiest to get from the fork branch:

```bash
git clone https://github.com/Niko1221/Strata.git && cd Strata
git fetch https://github.com/unixyo/Strata.git research/qwen4-rdna2-20261204
git checkout -b qwen4-rdna2 4e4ec7e28
git am /path/to/strata-rdna2-gfx1030-recipe/patches/qwen4/000[1-7]-*.patch

# Configure and build for gfx1030 (example using an AMD TheRock ROCm 10 tree)
export ROCM_PATH=/absolute/path/to/rocm
export PATH="$ROCM_PATH/bin:$PATH"
export LD_LIBRARY_PATH="$ROCM_PATH/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
cmake -S engine -B build-hip-qwen4 -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DSTRATA_ENABLE_HIP=ON -DSTRATA_ENABLE_CUDA=OFF \
  -DCMAKE_PREFIX_PATH="$ROCM_PATH" \
  -DCMAKE_HIP_COMPILER="$ROCM_PATH/lib/llvm/bin/clang++" \
  -DCMAKE_HIP_ARCHITECTURES=gfx1030 -DSTRATA_GEOMETRY=q4_lite
cmake --build build-hip-qwen4 --target strata -j
```

Without `CMAKE_HIP_ARCHITECTURES`, `engine/cmake/hip_backend.cmake` builds for `gfx1100`; with the compiler and prefix left to discovery, a system `/usr/bin/hipcc` or clang can be mixed in. The repository's [`AGENTS.md`](../../AGENTS.md) has the full procedure, including the required parity gates.

To rebuild the base from upstream instead, check out `ac85058ca` and merge `0eed9de89`, `411887d78`, `d42ff55e7` and `e57ee194e` in that order (fetch `pull/<n>/head` first). If a pull request has moved on since, its head is no longer that commit; use the fork branch then.

## Launch

[`config/engine.qwen4-384k-q6k.example.json`](../../config/engine.qwen4-384k-q6k.example.json) is the measured daily config (a snapshot): `--max-context 393216 --kv int8 --kv-resident 20480 --vram-reserve-mib 512`, DFlash2 `selq4` drafts (`--spec 6 --draft-conf 0.25 --lookup-chain 2`) and every switch above that the results use. Running it as is needs the DFlash2 `selq4` pack. To run it, fill in every `<...>` path with an absolute path (the engine runs with `cwd` set to `terminal/`), including `"tokenizer"`: `terminal/serve/server.py` reads the tokenizer from that key (or `--tokenizer`), and without it the server looks in its default `pack/full/tokenizer` and stops with `the model's tokenizer is missing`. `iq_pack.py` writes the tokenizer to `<pack-dir>/tokenizer`. Then start the server with the config. Without the DFlash2 pack, generate the public-core config from [`AGENTS.md`](../../AGENTS.md) instead. The measurements, the accuracy gates and what is not bit-exact are in [`results/qwen4-35b-a3b-384k-q6k-rdna2.md`](../../results/qwen4-35b-a3b-384k-q6k-rdna2.md).

## Credit

`dense_i8` in `0002` (`engine/src/prefill/dense_i8.cu`, `dense_i8.h` and its hooks in `gemm.cu`, `gemm.hpp` and `prefill.cpp`; the switches `STRATA_DENSE_I8` with `_ROT`, `_ROT64`, `_QV2`, `_F32O`, `_UPMIX`, `_CLIP`, `_CHECK`) is @Vop3p's Strata integration of the int8 GEMM `rdna2_sdot4_128x128_prod` from [unixyo/rdna2-diffusion-sage-hip](https://github.com/unixyo/rdna2-diffusion-sage-hip), published in [Strata PR #7519](https://github.com/Niko1221/Strata/pull/7519): the kernel cut down to the forms Strata needs and given row strides, the in-place weight quantization, the Hadamard rotation of both operands, the one-wave-per-row quantizer (`_QV2`) and the `F32O` / `UPMIX` epilogues. @Vop3p gives that repository's `convrot256` as the idea for rotating both operands ([issue #1](https://github.com/unixyo/strata-rdna2-gfx1030-recipe/issues/1)); `convrot256` is a HIP version of the ConvRot method, and the normalized Walsh-Hadamard rotation in `dense_i8` is @Vop3p's implementation. The line "Measured 63-80 TOPS on Flash-Next's dense shapes, 1.79x the tuned FP16 rocBLAS table" in the file's header is a measurement @Vop3p made on their dual RX 6900 XT machine, not a measurement made for this repository. This series adds a gfx103x device check, a portable `sdot4` fallback for multi-arch builds, `STRATA_DENSE_I8_XREUSE` (with its `XShare` scopes in `prefill.cpp`) and its own test `engine/src/prefill/dense_i8_parity.cu`, which is not in #7519. The `Q6_K` expert kernels in `0002` and the other patches are not part of #7519.

All patches carry Strata's MIT license. `0002` adds `engine/src/prefill/LICENSE.unixyo-int8-gemm` (MIT) for the int8 GEMM it ports.
