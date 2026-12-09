# AGENTS.md — Strata on RDNA 2: the one default path for coding agents

For coding agents asked to install and verify a local MoE LLM from this repository on a user's PC. Host pre-flight, hard stops, isolation rules and the completion contract are shared by all RDNA 2 repositories and live in the hub: <https://github.com/unixyo/rdna2-gfx1030-ai-handbook/blob/main/AGENTS.md>. Read it first. There is **no individual environment support**: if a gate fails, report the exact output to the user.

## 0. Default path (decide nothing else until you have read this)

This repository holds several recipes from different dates. Unless the user explicitly names another model or engine version, use exactly this one:

| Item | Default |
|---|---|
| Model | Qwen4-35B-A3B, a public `Q6_K` GGUF used as is (no lower-bit re-pack). The single-file layout is the reference that was run end to end; the two-shard layout is contract-checked only (Section 4); anything else is not supported. |
| Engine source | [`unixyo/Strata`](https://github.com/unixyo/Strata/tree/research/qwen4-rdna2-20261204) branch `research/qwen4-rdna2-20261204` (head `ae1efb162` when this file was written; record the commit you build) |
| Build | HIP, `-DSTRATA_GEOMETRY=q4_lite`, your exact `gfx103x`, explicit ROCm compiler and prefix (Section 2) |
| Config | generated from [`config/engine.qwen4-384k-q6k.example.json`](config/engine.qwen4-384k-q6k.example.json) and reduced to the public core (Section 6) |

The README's historical Qwen3.8-Flash-Next quick starts (`2af30ccaa`, `v0.1.42`) are not the default for agents.

### Three refs, three purposes

| Ref | What it is | Use it for |
|---|---|---|
| `ae1efb162` | Head of `research/qwen4-rdna2-20261204` when this file was written: `cc0fa3709` plus 12 later opt-in commits (arena cache drop, `SuffixDrafter v5`, the `STRATA_WITH_LOOP` loop-adapter port, the `qwen4-ko-filter`, per-slot QSA `idx_top_k`, `--draft-conf-think`) | The default build of this file (the public core). Not benchmarked as a whole. |
| `cc0fa3709` | Exactly `4e4ec7e28` + [`patches/qwen4/0001..0007`](patches/qwen4/README.md); an ancestor of the branch head | Reproducing [`results/qwen4-35b-a3b-384k-q6k-rdna2.md`](results/qwen4-35b-a3b-384k-q6k-rdna2.md). Those numbers were measured on this tree **with** the DFlash2 drafter (an optional asset). |
| `4e4ec7e28` | Merge of upstream PR `#7774` (head `ac85058ca`) with PRs `#7786`, `#7782`, `#7784`, `#7797`. The merge commit exists only on the fork branch. | Applying `patches/qwen4/000[1-7]` yourself. Fetch it from the fork first: |

```bash
git clone https://github.com/Niko1221/Strata.git && cd Strata
git fetch https://github.com/unixyo/Strata.git research/qwen4-rdna2-20261204
git checkout -b qwen4-rdna2 4e4ec7e28
git am /path/to/strata-rdna2-gfx1030-recipe/patches/qwen4/000[1-7]-*.patch
```

Do not apply `patches/qwen4/` on top of the fork branch: it already contains them.

### Other recipes in this repository: only on explicit request

| Files | Model | Engine base | Notes |
|---|---|---|---|
| `patches/engine/`, `patches/serve/`, `config/engine.example.json`, `hardware.md` build | Qwen3.8-Flash-Next (`IQ3_XXS`) | Strata `v0.1.42` | historical baseline |
| `patches/v2/0001..0007`, `config/engine.v2-*.example.json`, `engine.v3-exact.example.json`, `engine.v4-*.example.json` | Qwen3.8-Flash-Next | Strata `2af30ccaa` (upstream tag `v0.2.21.1`, which is the Terminal version; the engine packages of that release stayed `0.1.67`) | historical `v2`–`v4` stack |
| `patches/inkling2/0000..0004` | Inkling-2-Mini | Strata `v0.2.24` (`70ac2f246`); `0000` bundles upstream PR `#7335` | build target `strata-inkling`; see [`patches/inkling2/README.md`](patches/inkling2/README.md) |

Do not mix patch series from different directories.

## 1. Public core vs optional assets

The **public core** is enough for a complete install and verification:

- public code: the fork branch above, including its tools `terminal/tools/qwen4_split_gguf.py`, `terminal/tools/iq_pack.py`, `terminal/tools/make_profile.py` and the server `terminal/serve/server.py`;
- a public Qwen4-35B-A3B `Q6_K` GGUF chosen and approved by the user;
- the example config with the drafter removed (Section 6).

Everything below is **optional**. If the user has not supplied it, leave its flags off. Do not search for these files, ask third parties for them, or build them yourself unless the user asks.

| Optional asset | Flags and switches that need it | Without it |
|---|---|---|
| DFlash2 `selq4` drafter pack (`dflash2-selq4.pack`) | `--draft dflash2`, `--draft-model`, `--draft-tap`, `--draft-conf`, `--draft-conf-think`, `--lookup-chain`, `--spec 6`; env `STRATA_DF2_HEAD`, `STRATA_DF2_GEMM4` | Remove all of them and use `--spec 2` (prompt-lookup drafting without a drafter model, as in Strata's own `docs/QWEN4_35B.md`) |
| `Sol62-v1` / `alesha_v3` loop adapters | `--loop-adapter`, `--loop-passes`, `--loop-coda` | Do not pass them |
| `qwen4-ko-filter` table (KOFT v1) | `--ko-filter-table`, `--ko-filter` (default `off`) | Do not pass them |
| The private companion experiment repository mentioned in the README | nothing on the public path | Ignore it |

**Not measured:** the public core (no DFlash2, branch head `ae1efb162`) was not benchmarked on any machine. Do not quote the results file's numbers as the expected result.

## 2. Build

Requirements: a ROCm development tree with the `hip`, `hipblas` and `rocblas` CMake packages (the measured build used AMD TheRock `gfx103X-all` 10.0.0 unpacked in a user directory, HIP `7.15.26333`), CMake `>= 3.24`, Ninja, a C++20 host compiler, Git, Python `>= 3.10`.

```bash
export ROCM_PATH=/absolute/path/to/rocm   # the tree that holds bin/hipcc and lib/llvm/bin/clang++
export PATH="$ROCM_PATH/bin:$PATH"
for d in "$ROCM_PATH/lib64" "$ROCM_PATH/lib"; do [ -d "$d" ] && export LD_LIBRARY_PATH="$d${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"; done
ls -d "$ROCM_PATH"/lib "$ROCM_PATH"/lib64 2>/dev/null    # at least one must exist; if nothing is listed, stop
GFX=gfx1030                               # exactly what rocminfo reports for the discrete card: gfx1030, gfx1031 or gfx1032

git clone --branch research/qwen4-rdna2-20261204 https://github.com/unixyo/Strata.git strata-qwen4
cd strata-qwen4
export STRATA_SRC="$PWD"
git rev-parse HEAD

cmake -S engine -B build-hip-qwen4 -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DSTRATA_ENABLE_HIP=ON -DSTRATA_ENABLE_CUDA=OFF \
  -DCMAKE_PREFIX_PATH="$ROCM_PATH" \
  -DCMAKE_HIP_COMPILER="$ROCM_PATH/lib/llvm/bin/clang++" \
  -DCMAKE_HIP_ARCHITECTURES="$GFX" \
  -DSTRATA_GEOMETRY=q4_lite \
  -DSTRATA_BUILD_TESTS=ON
grep -E '^(CMAKE_HIP_COMPILER|CMAKE_HIP_ARCHITECTURES|hip_DIR|STRATA_GEOMETRY):' build-hip-qwen4/CMakeCache.txt
cmake --build build-hip-qwen4 -j2
```

- **Check the cache lines.** The grep prints exactly these four keys (with the trailing `:`; without it, helper entries such as `CMAKE_HIP_COMPILER_CLANG_SCAN_DEPS`, which may point to a system tool, are printed too and are not part of this check). `CMAKE_HIP_COMPILER` and `hip_DIR` must point under `$ROCM_PATH`, `CMAKE_HIP_ARCHITECTURES` must be your `gfx103x`, `STRATA_GEOMETRY` must be `q4_lite`. If not, delete the build directory and configure again. `engine/cmake/hip_backend.cmake` falls back to `gfx1100` when no architecture is given, and a system `/usr/bin/hipcc` or clang found first can be mixed in; that binary refuses to start on an RDNA 2 card.
- `$ROCM_PATH/lib/llvm/bin/clang++` is the TheRock layout used for the measured build. Another ROCm may keep it at `$ROCM_PATH/llvm/bin/clang++`; use the one that exists and belongs to the same ROCm as `CMAKE_PREFIX_PATH` (Strata's `docs/AMD_HIP.md`: use the compiler and libraries from the same ROCm installation).
- The configure step warns `Strata HIP: gfx1030 builds, but it is not validated on a real card yet` (likewise for `gfx1031` / `gfx1032`). That is upstream's classification and expected.
- `-j2` follows Strata's `docs/AMD_HIP.md`; raise it only if the machine has RAM to spare.
- Keep the exported `LD_LIBRARY_PATH` in every shell that runs the test binaries or the engine.

CMake options used here, all present in this branch's `engine/CMakeLists.txt`, `engine/cmake/hip_backend.cmake` and `engine/cmake/strata_geometry.cmake`:

| Option | Value | Meaning |
|---|---|---|
| `STRATA_ENABLE_HIP` / `STRATA_ENABLE_CUDA` | `ON` / `OFF` | HIP backend only; never both |
| `CMAKE_HIP_ARCHITECTURES` | `gfx1030`, `gfx1031` or `gfx1032` | defaults to `gfx1100` when unset |
| `CMAKE_HIP_COMPILER`, `CMAKE_PREFIX_PATH` | from `$ROCM_PATH` | one ROCm for compiler and packages |
| `STRATA_GEOMETRY` | `q4_lite` | the Qwen4-35B-A3B shape; also enables the loop-adapter code (`STRATA_WITH_LOOP`) |
| `STRATA_BUILD_TESTS` | `ON` (default on x86 source checkouts) | registers the `ctest` suite |
| `STRATA_BUILD_CONVERSATION_TESTS` | optional `ON` | adds host-only conversation tests and, with `q4_lite`, `loop_adapter_test` |
| `STRATA_NATIVE_EXPERTS` | leave default `ON` | native expert support |

The engine executable is `build-hip-qwen4/strata`; the test binaries sit next to it.

## 3. Required gates (GPU; run before any model download)

Both gates are required on every card. A failed **or skipped** required test fails the gate.

### 3a. CTest: 15 required tests

```bash
ctest --test-dir build-hip-qwen4 --output-on-failure --no-tests=error \
  -R '^(mmvq_il_parity|mmvq_il_parity_rdna2|gr_parity|gdn_parity|qsa_parity|route_window_parity|kv_stream_parity|kv_window_parity|native_dense_types_parity|native_i8_parity|dense_i8_parity|tap_plan_test|adapt_rank_test|ko_filter_test|suffix_drafter_test)$'
```

**Pass:** `100% tests passed, 0 tests failed out of 15`, and no test reported as skipped. If the count is not 15, the build is not the one this file describes; stop. `--no-tests=error` makes an empty selection a failure instead of a silent pass. `dense_i8_parity` takes any `gfx103*` device (it prefers a discrete card, then `gfx1030`), so on an RDNA 2 card it must run, not skip.

### 3b. Q6_K expert parity (not in the CTest list)

The registered `native_expert_parity_*` CTest pairs do not include `q6_K/q6_K`, and the RDNA 2 Q6_K comparison only runs at the q4_lite shape (`H = 2048`, `FF = 512`; `engine/src/kernels/native_expert_parity.cpp`). Run it explicitly:

```bash
Q4KQ_PARITY_EMBD=2048 Q4KQ_PARITY_FF=512 build-hip-qwen4/native_expert_parity --synthetic q6_K/q6_K
```

**Pass:** exit status `0`; a line `synthetic q6_K /q6_K ... ok`; the two lines `q6k_rdna2=1 vs mode0 ... -> ok` and `q6k_rdna2=2 vs mode0 ... -> ok`; and a final `native_expert_parity: 0 failures`. On the maintainer's `gfx1030` both mode lines read `hq bitwise equal, down bitwise equal (max_abs 0.000e+00)`.

Maintainer run (2026-12-09, RX 6900 XT `gfx1030`, a fresh clone of `ae1efb162` configured with the Section 2 commands and the TheRock 10.0.0 tree, the 16 targets these gates and the server need built with `cmake --build build-hip-qwen4 --target ...`): gate 3a `100% tests passed, 0 tests failed out of 15`, no test skipped; gate 3b `0 failures` with both mode lines `bitwise equal (max_abs 0.000e+00) -> ok`.

### `gfx1031` / `gfx1032`

Run the same required gates. Several RDNA 2 fast paths on this branch are gated at run time to exactly `gfx1030`: `verify_is_gfx1030()` in `engine/src/core/verify.cpp` (the `exact256` router and gated combine), the interleaved path's device check in `engine/src/kernels/cuda/native_mmvq.cu`, and `q6k_rdna2_mode()` in `engine/src/kernels/cuda/iq_kernels.cu` (the `STRATA_Q6K_RDNA2` kernels). On `gfx1031` / `gfx1032` those paths are not selected, so the required tests exercise the generic Wave32 kernels, and the two `q6k_rdna2` lines of gate 3b compare mode 0 with itself: they can print `ok` without testing the RDNA 2 Q6_K kernel. Report that in the final report. `STRATA_Q6K_RDNA2` has no effect on those cards; the other RDNA 2 switches in the example config were measured on `gfx1030` only. Neither gate has been run on `gfx1031` / `gfx1032` hardware.

### Optional full suite

As in Strata's `docs/AMD_HIP.md` (`ple_parity` needs an external model fixture, `platform_memory_test` a raised memlock limit):

```bash
ctest --test-dir build-hip-qwen4 --output-on-failure --timeout 60 -E '^(ple_parity|platform_memory_test)$'
```

## 4. Choose and check the model files

1. **Before downloading**, ask the user which public Qwen4-35B-A3B `Q6_K` GGUF to use and look at its file list.
   - **One file** (`*.gguf`) that holds the trunk and `per_layer_token_embd.weight`. This is the reference layout: on the maintainer's `gfx1030` a single-file `Q6_K` release was converted with these tools and served for the 2026-12-06 measurements, and it passes the check below. The Section 7 smoke test of the public core has not been run on it yet.
   - **Two shards** of one release (`<name>-00001-of-00002.gguf`, `<name>-00002-of-00002.gguf`) where shard 2 holds only `per_layer_token_embd.weight` and shard 1 holds every other tensor (the "alone in its shard" table that `PleTable::open` in `engine/src/kernels/ngram.cpp` accepts). The splitter reads shard 1 only, and the engine opens `--ple-gguf` as one file. **The split Q6_K layout is contract-checked only, not end-to-end tested on a live split file:** the check below enforces what `qwen4_split_gguf.py`, `iq_pack.py` and `ngram.cpp` require of it, but no real two-shard `Q6_K` release has been converted or served with this recipe. Tell the user so before choosing such a release.

   Any other layout (three or more shards, a two-shard release with more than the PLE table in shard 2, or anything the check rejects) is not supported: stop and tell the user.
2. Disk: on the maintainer's machine the single-file GGUF was 51.0 GB, the trunk view 29.2 GB and the pack 0.8 GB, about 81 GB in total on a fast SSD. Run `df -h` on the target, show the user the numbers and wait for approval. After the download, record `sha256sum` of every file.
3. Set absolute paths and create the work directory `$M` (block below). For one file, `TRUNK_GGUF` and `PLE_GGUF` are that same file. For two shards, `TRUNK_GGUF` is shard 1 and `PLE_GGUF` is shard 2.
4. Create the Python environment for the tools and the server inside the Strata checkout (same block).
5. Check the files before converting (block below). It reads GGUF headers only, never the weights. It first runs Strata's own intake `terminal/tools/qwen4_intake.py`, which compares every tensor with the engine's layout tables, and then checks what the three tools need: the metadata keys `qwen4_split_gguf.py` reads, a router and three `Q6_K` expert tensors of the q4_lite shape in every one of the 40 layers (`expert_layout()` in `iq_pack.py`), a PLE table of a type both `PleTable::open` and the intake accept, with at least as many rows as the model's PLE hash constants reach (`generate.cpp`), and the six `blk.1.ple_*` weights `wire_ple()` in `generate.cpp` needs. It writes only a new, uniquely named intake report into `$M`. It must print `OK: ...`; on `STOP:` do not convert.

```bash
export M=/absolute/path/to/qwen4-35b-a3b-q6k      # model work directory on a fast SSD
export TRUNK_GGUF=/absolute/path/to/model.gguf     # single file, or shard 1
export PLE_GGUF=/absolute/path/to/model.gguf       # same single file, or shard 2
mkdir -p "$M"
python3 -m venv .venv
.venv/bin/pip install -r terminal/requirements.txt
```

```bash
.venv/bin/python -B - <<'EOF'
import json, os, re, subprocess, sys, tempfile
import numpy as np
sys.path.insert(0, os.path.join(os.getcwd(), "terminal", "tools"))
from _paths import gguf_lib
gguf = gguf_lib()

def fail(msg):
    print("STOP:", msg)
    sys.exit(1)

trunk_path, ple_path, m = (os.environ.get(k, "") for k in ("TRUNK_GGUF", "PLE_GGUF", "M"))
for name, p in (("TRUNK_GGUF", trunk_path), ("PLE_GGUF", ple_path)):
    if not os.path.isabs(p) or not os.path.isfile(p):
        fail(f"{name} must be an absolute path to an existing file (got {p!r})")
if not os.path.isabs(m) or not os.path.isdir(m):
    fail(f"M must be an existing absolute directory (got {m!r})")
single = os.path.realpath(trunk_path) == os.path.realpath(ple_path)

# 1. Strata's header-only intake: every tensor against the engine's layout tables, quant support, model shape.
fd, report = tempfile.mkstemp(dir=m, prefix="qwen4-intake.", suffix=".json")    # a new file, never an existing one
os.close(fd)
files = [trunk_path] if single else [trunk_path, ple_path]
intake = subprocess.run([sys.executable, "-B", os.path.join("terminal", "tools", "qwen4_intake.py"), *files,
                         "--no-tokenizer-build", "--quiet", "--out", report])
if intake.returncode != 0 or not os.path.isfile(report):
    fail("terminal/tools/qwen4_intake.py did not finish")
sets = json.load(open(report))["sets"]
if len(sets) != 1:
    fail(f"the intake sees {len(sets)} separate models, not one release")
verdict, layout, split = sets[0]["verdict"], sets[0]["layout"], sets[0]["split"]
if verdict.get("shape") != "q4_lite" or verdict.get("blockers"):
    fail(f"intake verdict: shape {verdict.get('shape')!r}, blockers {verdict.get('blockers')}")
if not layout.get("ok") or layout.get("missing") or layout.get("reshaped"):
    fail(f"intake layout: missing {layout.get('missing', [])[:5]}, reshaped {layout.get('reshaped', [])[:5]}")
if not split.get("complete") or split.get("problems"):
    fail(f"intake split set: {split}")

def read(path):
    r = gguf.GGUFReader(path)                         # refuses a tensor that runs past the end of its file
    meta = {k: f.contents() for k, f in r.fields.items() if not k.startswith("GGUF.")}
    return r, meta, {t.name: t for t in r.tensors}

# 2. qwen4_split_gguf.py reads these keys from TRUNK_GGUF, and only that file.
r1, meta, t1 = read(trunk_path)
P = "qwen4exp."
keys = ["block_count", "embedding_length", "embedding_length_per_layer_input", "ssm.state_size", "ssm.group_count",
        "ssm.inner_size", "hyper_connection.count", "hyper_connection.low_rank"]
absent = [P + k for k in keys if P + k not in meta]
if meta.get("general.architecture") != "qwen4exp" or absent:
    fail(f"TRUNK_GGUF: architecture {meta.get('general.architecture')!r}, missing keys {absent}")
layers = int(meta[P + "block_count"]) - int(meta.get(P + "nextn_predict_layers", 0) or 0)
if layers != 40 or int(meta[P + "embedding_length"]) != 2048:
    fail(f"TRUNK_GGUF: {layers} trunk layers, embedding_length {meta[P + 'embedding_length']}; q4_lite needs 40 and 2048")

# 3. iq_pack.py expert_layout(): every layer has a router and three 3-D expert tensors; here Q6_K at the q4_lite shape.
want = {"gate": [2048, 512, 256], "up": [2048, 512, 256], "down": [512, 2048, 256]}
for l in range(layers):
    router = t1.get(f"blk.{l}.ffn_gate_inp.weight")
    if router is None or [int(d) for d in router.shape] != [2048, 256]:
        fail(f"layer {l}: blk.{l}.ffn_gate_inp.weight is missing from TRUNK_GGUF or not [2048, 256]")
    for role, shape in want.items():
        t = t1.get(f"blk.{l}.ffn_{role}_exps.weight")
        if t is None:
            fail(f"layer {l}: blk.{l}.ffn_{role}_exps.weight is not in TRUNK_GGUF (the splitter reads that file only)")
        if t.tensor_type.name != "Q6_K" or [int(d) for d in t.shape] != shape:
            fail(f"layer {l}: ffn_{role}_exps is {t.tensor_type.name} {[int(d) for d in t.shape]}, not Q6_K {shape}")

# 4. The PLE table: a type both ngram.cpp PleTable::open and qwen4_intake.py accept, 2-D, each row holding
#    embedding_length_per_layer_input values (128 for q4_lite: 2048 / 16 heads).
r2, meta2, t2 = (r1, meta, t1) if single else read(ple_path)
ple = t2.get("per_layer_token_embd.weight")
if ple is None:
    fail("PLE_GGUF holds no per_layer_token_embd.weight")
dim = int(meta[P + "embedding_length_per_layer_input"])
if dim != 2048 // 16:
    fail(f"embedding_length_per_layer_input is {dim}; the q4_lite engine reads rows of 128 values")
kind = ple.tensor_type.name
if kind not in ("IQ4_NL", "Q5_0", "Q5_1", "Q8_0", "Q4_0", "BF16"):
    fail(f"per_layer_token_embd.weight is {kind}; supported: IQ4_NL, Q5_0, Q5_1, Q8_0, Q4_0, BF16")
if len(ple.shape) != 2 or int(ple.shape[0]) != dim:
    fail(f"per_layer_token_embd.weight is {[int(d) for d in ple.shape]}; the engine needs 2 dimensions with ne0 = {dim}")

# 5. generate.cpp: every PLE hash head must stay inside the table (offset + size <= rows). The constants come from the
#    model's three qwen4exp.ple.* arrays, or from the engine's built-in ones (ple_artifact_consts() in ngram.cpp) when
#    the file has none of them; a file with only some of them is refused by the engine.
#    The engine reads every element as an unsigned integer (MetaValue.u in gguf_reader.hpp): a float element reads as 0
#    and a negative signed one as a huge number, so the arrays must hold integer elements that are not negative.
arrays = {k: r1.fields.get(P + "ple." + k) for k in ("layer_multipliers", "head_vocab_sizes", "head_offsets")}
given = [k for k, f in arrays.items() if f is not None]
if given and len(given) != 3:
    fail(f"the model has only {given} of the three PLE hash arrays")
for k in given:
    kinds = [t.name for t in arrays[k].types]
    if kinds[0] != "ARRAY" or len(kinds) < 2 or kinds[1] not in ("UINT8", "INT8", "UINT16", "INT16", "UINT32", "INT32", "UINT64", "INT64"):
        fail(f"{P}ple.{k} is {'/'.join(kinds)}; the engine needs an array of integers")
    if any(x < 0 for x in arrays[k].contents()):
        fail(f"{P}ple.{k} holds a negative value")
if given:
    mult, sizes, offsets = (list(f.contents()) for f in arrays.values())
    if len(mult) != 3 or len(sizes) != 16 or len(offsets) != 16 or 0 in sizes:
        fail("the PLE hash arrays need 3 multipliers and 16 head sizes (none 0) and 16 head offsets")
    need = max(o + v for o, v in zip(offsets, sizes))
else:
    need = 300001275 + 20000171
rows = int(ple.shape[1])
if rows < need:
    fail(f"per_layer_token_embd.weight has {rows} rows, but the model's PLE hash reaches row {need}")

# 6. generate.cpp wire_ple(): the six layer-1 PLE weights in TRUNK_GGUF at the q4_lite shape, each in a type that
#    iq_pack.py --compat-bf16 can convert (a float type, or one tools/strata_quants.py can dequantize).
ple_weights = {"ple_key": [2048, 8192], "ple_value": [2048, 2048], "ple_norm_key": [8192], "ple_norm_query": [8192],
               "ple_norm_conv": [8192], "ple_conv1d": [4, 8192]}
for short, shape in ple_weights.items():
    t = t1.get(f"blk.1.{short}.weight")
    if t is None:
        fail(f"blk.1.{short}.weight is not in TRUNK_GGUF; the engine needs all six blk.1.ple_* weights")
    if [int(d) for d in t.shape] != shape:
        fail(f"blk.1.{short}.weight is {[int(d) for d in t.shape]}, not {shape}")
    if t.tensor_type.name not in ("F32", "F16", "BF16"):
        try:
            gguf.quants.dequantize(np.zeros((1, gguf.GGML_QUANT_SIZES[t.tensor_type][1]), dtype=np.uint8), t.tensor_type)
        except NotImplementedError:
            fail(f"blk.1.{short}.weight is {t.tensor_type.name}, which iq_pack.py cannot convert")

# 7. Layout.
if single:
    if int(meta.get("split.count", 1) or 1) != 1:
        fail("TRUNK_GGUF is one shard of a split release: set TRUNK_GGUF to shard 1 and PLE_GGUF to shard 2")
    layout_name = "single file (the layout run end to end)"
else:
    pattern = re.compile(r"(.+)-0000([12])-of-00002\.gguf")
    n1, n2 = pattern.fullmatch(os.path.basename(trunk_path)), pattern.fullmatch(os.path.basename(ple_path))
    same_dir = os.path.dirname(os.path.realpath(trunk_path)) == os.path.dirname(os.path.realpath(ple_path))
    if not (n1 and n2 and n1.group(2) == "1" and n2.group(2) == "2" and n1.group(1) == n2.group(1) and same_dir):
        fail("TRUNK_GGUF and PLE_GGUF must be <name>-00001-of-00002.gguf and <name>-00002-of-00002.gguf in one directory")
    if [meta.get("split.no"), meta.get("split.count"), meta2.get("split.no"), meta2.get("split.count")] != [0, 2, 1, 2]:
        fail("split.no / split.count do not mark the files as shard 1 and shard 2 of 2")
    total = meta.get("split.tensors.count")
    if total is None or total != meta2.get("split.tensors.count") or int(total) != len(t1) + len(t2):
        fail("split.tensors.count does not match the two files: they are not shards of one release")
    if list(t2) != ["per_layer_token_embd.weight"]:
        fail(f"shard 2 must hold only per_layer_token_embd.weight (it holds {len(t2)} tensors)")
    if ple.data_offset != r2.data_offset or ple.data_offset + ple.n_bytes != os.path.getsize(ple_path):
        fail("the PLE table does not fill shard 2 exactly, which ngram.cpp requires of a table alone in its file")
    layout_name = "2 shards (contract-checked only, not end-to-end tested on a live split file)"
print(f"OK: {layout_name}; trunk layers {layers}; experts Q6_K x {3 * layers}; "
      f"PLE {kind} {[int(d) for d in ple.shape]}; intake layout {layout['found']}/{layout['wanted']} tensors")
EOF
```

## 5. Convert

The writers open their outputs for writing from the start (`strata_gguf.py` uses `open(path, "wb")`), so an output path that is the input GGUF, or a link to it, would cut the input to nothing. Save this as `$M/convert.sh` and run `bash "$M/convert.sh"` from the Strata checkout with `M`, `TRUNK_GGUF` and `PLE_GGUF` exported. It refuses to start when any of its three output paths already exists, including as a symbolic link: a path that does not exist can be neither an input nor a link to one. Convert into a new `M` each time.

```bash
#!/usr/bin/env bash
# Convert into new paths only. Any existing output path (file, directory or link) stops the script before anything is written.
set -euo pipefail
: "${M:?}" "${TRUNK_GGUF:?}" "${PLE_GGUF:?}"
case "$M" in /*) ;; *) echo "STOP: M must be an absolute path" >&2; exit 1 ;; esac
[ -d "$M" ] || { echo "STOP: $M is not a directory (Section 4 creates it)" >&2; exit 1; }
TRUNK_OUT="$M/qwen4-35b-a3b-trunk40.gguf" PACK_OUT="$M/pack-trunk40" PROFILE_OUT="$M/expert-profile.bin"
for out in "$TRUNK_OUT" "$PACK_OUT" "$PROFILE_OUT"; do
  if [ -e "$out" ] || [ -L "$out" ]; then echo "STOP: $out already exists; convert into a new M" >&2; exit 1; fi
done
.venv/bin/python terminal/tools/qwen4_split_gguf.py --gguf "$TRUNK_GGUF" --out "$TRUNK_OUT"
.venv/bin/python terminal/tools/iq_pack.py --gguf "$TRUNK_OUT" --out "$PACK_OUT" --compat-bf16
.venv/bin/python terminal/tools/make_profile.py --no-base --n-layer 40 --n-expert 256 --out "$PROFILE_OUT"
ls "$PACK_OUT/tokenizer/vocab.json"
echo "CONVERSION DONE"
```

- `qwen4_split_gguf.py` writes the 40-block trunk view as byte-exact slices (no re-quantization) and leaves out `per_layer_token_embd.weight`, which the engine reads from `$PLE_GGUF` (`--ple-gguf`). For a release without an in-file MTP block (the reference file has `block_count` 40) it first prints `the file has no in-file MTP block (block_count 40); nothing to cut` and still writes the trunk view; that is expected. Its docstring says `--ple-gguf` may keep pointing at shard 1; the engine's `PleTable::open` (`engine/src/kernels/ngram.cpp`) opens exactly the file it is given, so pass the file that holds the table.
- `--compat-bf16` turns small non-native projections into BF16 and leaves the experts and the PLE table unchanged; the measured pack was made with it. The profile is the uniform 40 × 256 ranking from Strata's `docs/QWEN4_35B.md`. The pack's `tokenizer/` directory is what the server needs.

## 6. Config: public core

Generate the config from the recipe's example. Every input must be an absolute path: the engine runs with `cwd` = `terminal/`, so a relative path that worked for the conversion would point elsewhere at run time. `RECIPE` is a clone of this repository; `WORK` is a new directory for the config and the logs. Run from the Strata checkout:

```bash
export RECIPE=/absolute/path/to/strata-rdna2-gfx1030-recipe
export WORK=/absolute/path/to/strata-smoke && mkdir -p "$WORK"
.venv/bin/python - <<'EOF'
import json, os, sys

def absolute(name):
    value = os.environ.get(name, "")
    if not value or not os.path.isabs(value):
        sys.exit(f"STOP: {name} must be set to an absolute path (got {value!r})")
    return os.path.normpath(value)

src = os.getcwd()
rocm, recipe, m, ple, work = (absolute(k) for k in ("ROCM_PATH", "RECIPE", "M", "PLE_GGUF", "WORK"))
cfg = json.load(open(os.path.join(recipe, "config", "engine.qwen4-384k-q6k.example.json")))
# Public core: the DFlash2 selq4 drafter is an optional asset, so drop it and its switches.
drop = {"--draft", "--draft-model", "--draft-tap", "--draft-conf", "--lookup-chain", "--spec"}
paths = {"--pack": os.path.join(m, "pack-trunk40"),
         "--native": os.path.join(m, "qwen4-35b-a3b-trunk40.gguf"),
         "--native-dense-gguf": os.path.join(m, "qwen4-35b-a3b-trunk40.gguf"),
         "--ple-gguf": ple,
         "--expert-profile": os.path.join(m, "expert-profile.bin")}
args, it = [], iter(cfg["args"])
for flag in it:
    value = next(it)
    if flag in drop:
        continue
    args += [flag, paths.get(flag, value)]
cfg["args"] = args + ["--spec", "2"]
for key in ("STRATA_DF2_HEAD", "STRATA_DF2_GEMM4"):
    cfg["env"].pop(key)
cfg["exe"] = os.path.join(src, "build-hip-qwen4", "strata")
cfg["cwd"] = os.path.join(src, "terminal")
cfg["tokenizer"] = os.path.join(m, "pack-trunk40", "tokenizer")
cfg["log"] = os.path.join(work, "strata-engine.log")
libs = [d for d in (os.path.join(rocm, "lib"), os.path.join(rocm, "lib64")) if os.path.isdir(d)]
if not libs:
    sys.exit(f"STOP: {rocm} has neither lib nor lib64")
inherited = [d for d in os.environ.get("LD_LIBRARY_PATH", "").split(":") if d and d not in libs]
cfg["env"]["LD_LIBRARY_PATH"] = ":".join(libs + inherited)
cfg["env"]["STRATA_ROCBLAS_TUNING"] = os.path.join(src, "terminal", "tools", "hip")
must_exist = {"cwd": cfg["cwd"], "rocBLAS table dir": cfg["env"]["STRATA_ROCBLAS_TUNING"], **paths}
missing = [f"{k}: {v}" for k, v in must_exist.items() if not os.path.exists(v)]
if not os.path.isdir(cfg["tokenizer"]):
    missing.append(f"tokenizer directory: {cfg['tokenizer']}")
# server.py reads these three tokenizer files at start; a directory in their place does not count
missing += [f"tokenizer file: {os.path.join(cfg['tokenizer'], f)}" for f in ("vocab.json", "merges.txt", "token_type.json")
            if not os.path.isfile(os.path.join(cfg["tokenizer"], f))]
if not (os.path.isfile(cfg["exe"]) and os.access(cfg["exe"], os.X_OK)):
    missing.append(f"executable engine: {cfg['exe']}")
if missing:
    sys.exit("STOP: missing " + "; ".join(missing))
if "<" in json.dumps({k: v for k, v in cfg.items() if k != "_comment"}):
    sys.exit("STOP: unfilled placeholder")
out = os.path.join(work, "strata-qwen4-public-core.json")
json.dump(cfg, open(out, "w"), indent=2)
print("wrote", out)
EOF
```

The generated config keeps the measured `args` and `env` except the drafter, sets `--spec 2`, the absolute paths, the `tokenizer` directory, a separate engine `log` (without `"log"` the server sends the engine's output to `/dev/null`), and an `LD_LIBRARY_PATH` that starts with whichever of the chosen ROCm's `lib` and `lib64` exist and keeps the entries already in your environment (the config's `env` replaces the inherited value for the engine). Before writing, it stops if the engine is not an executable file, if the `tokenizer` path is not a directory, or if any of the three tokenizer files the server reads (`vocab.json`, `merges.txt`, `token_type.json`) is not a regular file. Every remaining switch is public code from this branch. Several round differently from the reference (`--kv int8`, `STRATA_IDX_FP16=1`, `STRATA_DENSE_I8=1`, `STRATA_GR_RDNA_Q8_MODE=3`, `STRATA_ADAPT_FETCH=2`; see the example's `_comment`). `--max-context 393216` is past the model's trained 262,144 with no rope scaling; the engine warns about it.

### VRAM and RAM starting points

None of these rows is a measurement of the generated public core. The 16 GB / 64 GB numbers in the results file were measured on `cc0fa3709` **with** DFlash2 and the example config. The other rows are derived from measured sizes (one `Q6_K` expert = 2.46 MiB, 10,240 experts = 24.6 GiB; 4,884 expert slots in VRAM on the 16 GB card; pinned K/V 3.87 GiB at 393,216 cells with `--kv int8`) and must be checked on the user's machine.

| VRAM / RAM | Status | Start with | Why |
|---|---|---|---|
| 16 GB (`gfx1030`) / 64 GB | not measured (the measured run used DFlash2 on `cc0fa3709`) | the generated config; for long multi-session 384K serving change `--kv-resident` to `40960` and add `--conversation-cache-slots 0` | The maintainer used `--kv-resident 40960` to reduce KFD stalls seen with PCIe KV streaming beyond 20K, and `--conversation-cache-slots 0` because host RAM pressure from the conversation cache had led to swap-thrash watchdog aborts |
| 16 GB / 32 GB | not measured | change `--max-context` to `262144`, keep `--kv-resident 20480`, add `--conversation-cache-slots 0` | Experts outside VRAM take about 13 GiB of pinned RAM at 4,884 slots; pinned K/V scales with `--max-context`; the conversation cache is sized from free RAM (up to 8 GiB by default). If the expert arena does not fit, the engine falls back to mmap by itself (`experts via mmap (not enough RAM for the expert arena ...)` in the engine log); `--mmap-experts` requests that directly |
| 12 GB (e.g. `gfx1031`) | not measured | the 16 GB settings for your RAM size, `--kv-resident 20480` | About 4 GiB less VRAM is roughly 1,600 fewer expert slots, so more experts run on the CPU. Do not raise `--kv-resident`: its VRAM would otherwise hold experts. The engine turns `STRATA_L3_PF` on by itself on cards with 13 GiB of VRAM or less |
| 8 GB (e.g. `gfx1032`) | not measured | a smoke start with `--max-context` changed to `32768` first | Most experts stay on the CPU; decide on larger contexts only after the smoke test |

- `--kv-resident N` keeps `N` cells of each QSA layer in VRAM and the whole K/V in pinned RAM. Its minimum is `20480`; `0` (the engine default) keeps all K/V in VRAM. A context of `N` cells or fewer is not streamed.
- `--conversation-cache-slots 0` parks no conversations (default `4`).
- If the card also drives the desktop, raise `--vram-reserve-mib` (Strata's `docs/AMD_HIP.md` gives `3072` as an example).

## 7. Start and smoke test

Save this as `$WORK/smoke.sh` and run it with `GFX=<your gfx103x> bash "$WORK/smoke.sh"` from the Strata checkout (`GFX` is the target card's architecture from the hub's Step 0). Each run gets a new directory `$WORK/run.XXXXXX` with its own copy of the config whose `"log"` points to a new, empty engine log there. The server binds a port the OS picks (`--port 0`) and writes a ready file (`--ready-file`, `serve/ready.py`: it refuses a path that already exists) with its `pid`, `bound_port` and `instance_id`. The script accepts only a ready file whose `pid` is the process it started, compares the `instance.id` that `/v1/telemetry` reports with it before and after the chat request, checks in this run's log that the engine's GPU `0` is exactly `$GFX` and that it reports its expert slots, and stops only that process. One 20-minute budget covers everything: waiting for the ready file and for `"loaded": true`, both telemetry calls and the chat request use what is left of it (each `curl --max-time` is capped by the remainder), and stopping gets the last part: `SIGTERM`, up to 60 seconds for a clean stop, then `SIGKILL` for the server and its engine process, and waiting for them to end only until the 20 minutes are over. Anything of this run still running then is printed with its PID and the script fails. The server is started with `STRATA_KEEP_LEFTOVERS=1`, because without it `end_leftover_engines()` in `server.py` ends engines an earlier run left behind before it starts its own; this script touches only the processes it started. If an earlier engine still holds the GPU or the RAM, the start may fail or run short of memory: report that instead of ending processes you did not start.

```bash
#!/usr/bin/env bash
# Start one new Strata server, prove that the answers come from it, then stop only that process. 20 minutes in all.
set -euo pipefail
: "${WORK:?set WORK to the directory that holds strata-qwen4-public-core.json}"
: "${GFX:?set GFX to the target card from the hub Step 0: gfx1030, gfx1031 or gfx1032}"
case "$WORK" in /*) ;; *) echo "STOP: WORK must be an absolute path"; exit 1 ;; esac
case "$GFX" in gfx1030|gfx1031|gfx1032) ;; *) echo "STOP: GFX must be gfx1030, gfx1031 or gfx1032"; exit 1 ;; esac
PY=.venv/bin/python
ENGINE=$(readlink -f build-hip-qwen4/strata || true)
{ [ -x "$PY" ] && [ -f terminal/serve/server.py ] && [ -x "$ENGINE" ]; } || { echo "STOP: run this from the Strata checkout"; exit 1; }
end=$((SECONDS + 1200))        # the whole run, stopping included, ends within 20 minutes
deadline=$((end - 70))         # start, load, checks and chat; the last 70 s are kept for stopping
left() {                       # print the seconds left, at most $1; end the run when none are left
  local r=$((deadline - SECONDS))
  [ "$r" -gt 0 ] || { echo "FAIL: the 20-minute limit is used up" >&2; exit 1; }
  echo $((r < $1 ? r : $1))
}
RUN=$(mktemp -d "$WORK/run.XXXXXX")
"$PY" - "$WORK/strata-qwen4-public-core.json" "$RUN" <<'PY'
import json, sys
cfg = json.load(open(sys.argv[1]))
cfg["log"] = sys.argv[2] + "/strata-engine.log"
json.dump(cfg, open(sys.argv[2] + "/config.json", "w"), indent=2)
PY
# STRATA_KEEP_LEFTOVERS=1: the server must not end engines from outside this run (end_leftover_engines() in server.py)
env -u STRATA_API_KEY STRATA_KEEP_LEFTOVERS=1 "$PY" terminal/serve/server.py --engine strata --config "$RUN/config.json" \
  --host 127.0.0.1 --port 0 --ready-file "$RUN/ready.json" > "$RUN/server.log" 2>&1 &
PID=$!
engines() {                    # the server's child processes that run this checkout's engine binary
  for k in $(pgrep -P "$PID" 2>/dev/null || true); do
    if [ "$(readlink -f "/proc/$k/exe" 2>/dev/null)" = "$ENGINE" ]; then echo "$k"; fi
  done
}
running() {                    # the process exists and is not a zombie
  local st; st=$(sed -n 's/^.*) \(.\).*/\1/p' "/proc/$1/stat" 2>/dev/null || true)
  [ -n "$st" ] && [ "$st" != Z ]
}
ours() { [ "$1" = "$PID" ] || [ "$(readlink -f "/proc/$1/exe" 2>/dev/null)" = "$ENGINE" ]; }
stop() {                       # SIGTERM, up to 60 s for a clean stop, then SIGKILL; never waits past the 20-minute end
  local kids k soft rest; kids=$(engines)
  kill "$PID" 2>/dev/null || true
  soft=$((SECONDS + 60)); [ "$soft" -le "$end" ] || soft=$end
  while running "$PID" && [ "$SECONDS" -lt "$soft" ]; do sleep 1; done
  for k in $PID $kids; do
    if running "$k" && ours "$k"; then kill -KILL "$k" 2>/dev/null || true; fi
  done
  while :; do
    rest=""
    for k in $PID $kids; do if running "$k" && ours "$k"; then rest="$rest $k"; fi; done
    { [ -n "$rest" ] && [ "$SECONDS" -lt "$end" ]; } || break
    sleep 1
  done
  if [ -n "$rest" ]; then echo "FAIL: still running when the 20-minute limit ran out:$rest" >&2; return 1; fi
  wait "$PID" 2>/dev/null || true   # the server has ended: this only collects its exit status
  if [ "$SECONDS" -ge "$end" ]; then echo "FAIL: stop did not finish within the 20-minute limit" >&2; return 1; fi
}
trap 'stop || exit 1' EXIT
echo "server pid $PID, run directory $RUN"
alive() { kill -0 "$PID" 2>/dev/null || { echo "FAIL: server exited"; tail -n 40 "$RUN/server.log"; exit 1; }; }
until "$PY" - "$RUN/ready.json" "$PID" > "$RUN/ready.check" 2>/dev/null <<'PY'
import json, sys
r = json.load(open(sys.argv[1]))
assert r["pid"] == int(sys.argv[2]) and r["bound_host"] == "127.0.0.1" and r["bound_port"] > 0 and r["instance_id"]
print(r["bound_port"], r["instance_id"])
PY
do alive; left 2 > /dev/null; sleep 2; done
read -r PORT IID < "$RUN/ready.check"
cp "$RUN/ready.json" "$RUN/ready.snapshot.json"   # the server deletes ready.json when it stops cleanly
URL="http://127.0.0.1:$PORT"
echo "ready file: pid $PID, port $PORT, instance $IID"
while :; do
  alive; t=$(left 10)
  if curl -fsS --max-time "$t" "$URL/health" -o "$RUN/health.json" 2>/dev/null &&
     "$PY" -c 'import json, sys; sys.exit(0 if json.load(open(sys.argv[1])).get("loaded") is True else 1)' "$RUN/health.json"; then
    break
  fi
  left 5 > /dev/null; sleep 5
done
same_instance() {
  local t; t=$(left 10)
  curl -fsS --max-time "$t" "$URL/v1/telemetry" -o "$RUN/telemetry.json" || { echo "FAIL: /v1/telemetry did not answer"; exit 1; }
  "$PY" -c 'import json, sys; sys.exit(0 if json.load(open(sys.argv[1]))["instance"]["id"] == sys.argv[2] else 1)' "$RUN/telemetry.json" "$IID" ||
    { echo "FAIL: the server on port $PORT is not instance $IID"; exit 1; }
}
same_instance
cat "$RUN/health.json"; echo
t=$(left 300)
curl -fsS --max-time "$t" "$URL/v1/chat/completions" -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"What is the capital of France? Answer with one word."}],"max_tokens":32,"temperature":0,"reasoning_effort":"none","chat_template_kwargs":{"enable_thinking":false}}' \
  -o "$RUN/chat.json"
same_instance
"$PY" - "$RUN/chat.json" <<'PY'
import json, sys
content = json.load(open(sys.argv[1]))["choices"][0]["message"]["content"]
print("answer:", repr(content))
sys.exit(0 if "paris" in content.lower() else 1)
PY
grep -m1 -E "^strata generate: GPU 0: .*\\(${GFX}(:[^)]*)?\\)" "$RUN/strata-engine.log" ||
  { echo "FAIL: this run's engine log does not show $GFX as GPU 0"; grep -m1 '^strata generate: GPU' "$RUN/strata-engine.log"; exit 1; }
grep -m1 -E '^strata generate: expert cache auto: .* -> [0-9]+ slots' "$RUN/strata-engine.log" || { echo "FAIL: no expert-slot line in this run's engine log"; exit 1; }
trap - EXIT
stop
echo "SMOKE PASSED (pid $PID, port $PORT, instance $IID, files in $RUN)"
```

**Pass:** the script ends with `SMOKE PASSED`. Keep the run directory (`ready.snapshot.json`, `server.log`, `strata-engine.log`, `health.json`, `telemetry.json`, `chat.json`) for the report. `ready.snapshot.json` is the copy the script makes of the ready file right after checking it; the server deletes `ready.json` itself when it stops cleanly (`ready.remove_if_owned()`). If the GPU line names another device, set `HIP_VISIBLE_DEVICES` as described in the hub's "Choosing the GPU" and run the script again. The request turns thinking off the same way Strata's `strata_bench.py` does. After the script, the GPU's memory use should be back where it was before the start (`/sys/class/drm/card*/device/mem_info_vram_used`); a remaining `build-hip-qwen4/strata` process is a failure to report. Optional: `.venv/bin/python terminal/tools/strata_bench.py --url http://127.0.0.1:<port>` against a server you started the same way, for the user's own numbers.

## 8. Do not

- Run [`config/engine.qwen4-384k-q6k.example.json`](config/engine.qwen4-384k-q6k.example.json) as is without the DFlash2 pack: it is the measured snapshot and needs that pack.
- Treat host-wide settings mentioned in the results files as install or recovery steps. For example, `sudo sysctl -w vm.compaction_proactiveness=0` in `results/qwen4-35b-a3b-384k-q6k-rdna2.md` was not tested as a fix; do not run it, and do not change other `sysctl` values, without the user's explicit request.

## 9. Report

Follow the hub's completion contract. Include: the Strata commit, the CMake cache lines from Section 2, the gate 3a summary (`out of 15`) and the gate 3b lines, the GGUF source, layout check output and SHA-256, the final config's `args` (paths may be shortened), which optional assets were used or skipped, the smoke run's `ready.snapshot.json` (`pid`, `bound_port`, `instance_id`), `health.json` and answer, the GPU and expert-slot lines from that run's engine log, and the VRAM / RAM row you started from.
