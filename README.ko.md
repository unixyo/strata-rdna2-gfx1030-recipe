# RDNA2(gfx1030)에서 Strata 돌리기: RX 6900 XT 한 장 + 램 64GB 레시피

[English](README.md)

> **에이전트 우선 설치:** 코딩 에이전트는 [`AGENTS.md`](AGENTS.md)에서 시작한다. 기본 경로 하나(`unixyo/Strata` `research/qwen4-rdna2-20261204` 위의 Qwen4-35B-A3B `Q6_K`), 공개 코어와 선택 자산의 구분, 검증 게이트가 있다. 개별 환경 지원은 하지 않는다.

이 저장소는 [Strata](https://github.com/Niko1221/Strata)로 Qwen3.8-Flash-Next를 **AMD Radeon RX 6900 XT 16GB 한 장**과 **램 64GB** 리눅스(ROCm) 기계에서 돌리면서 맞춘 설정, 패치, 측정값을 모은 것이다. Strata 문서는 RX 6000 패키지를 "실제 카드로 시험하지 않음"으로 적고 RX 6000 사용자의 보고를 요청하고 있다. 이 저장소는 그 보고 중 하나다.

**이 기계의 결과:** 처음 읽는 9.7K~119K 프롬프트의 프리필 약 1,200~1,300 tok/s, 짧은 후속 요청의 디코드 50~64 tok/s, 컨텍스트 256K, 이미지 입력 켬. 같은 기계의 시작점은 프리필 382~414 tok/s(9.7K), 디코드 26~37 tok/s였다.

> **2026-12-09 Qwen4-35B-A3B 업스트림 반영 현황 & 후속 업데이트 (`unixyo/Strata` [`research/qwen4-rdna2-20261204`](https://github.com/unixyo/Strata/tree/research/qwen4-rdna2-20261204) 및 비공개 동반 실험 리포):** 이 RX 6900 XT 스택에서 올린 Strata 업스트림 PR 2건의 변경분이 별도 커밋으로 릴리스에 반영됐고, 원본 PR 자체는 머지되지 않은 채 닫혔다(`merged: false`): **PR `#8318`**(`fused_gr` `Q8_0` `q8_inject` 수정 + `gr_parity` 테스트 변경분 — `#8211`에 통합되어 `v0.2.28` / 엔진 `0.1.76`에 반영, 추가한 테스트가 업스트림 CUDA `ptxas` 코드젠 버그까지 포착) 및 **PR `#8315`**(`384K` 설정 컨텍스트 기준 RX 6900 XT Q6_K 벤치마크 문서·결과 — 커밋 `559c5cb952`로 `v0.2.29`에 반영). 나머지 엔진 PR 5건은 `main` `3c18849d1`(`v0.2.29`+) 위로 리베이스하면서 `v0.2.29` 신규 `block_scores_multi_tiled_kernel`에 `STRATA_IDX_FP16` 지원을 추가했고, 새 draft carry PR로 올렸다(`#8316`→`#8984`, `#8407`→`#8985`, `#8323`→`#8986`, `#8322`→`#8987`, `#8319`→`#8988`). 리베이스 이후 각 PR에서 RX 6900 XT 타깃 HIP 빌드와 단위·패리티 검사를 수행했고(정확한 검증 커밋은 각 PR 본문 참조), 128K KL/PPL 검사와 전체 e2e serve 벤치는 리베이스 이후 다시 돌리지 않았다. 포크 브랜치 `research/qwen4-rdna2-20261204`에는 RDNA2 HIP `STRATA_WITH_LOOP` 이식(`Sol62-v1`/`alesha_v3` `THINK_ONLY`), `Eke-Hive` 2단계 한국어 혼입 필터(`qwen4-ko-filter`), `SuffixDrafter v5`, `--draft-conf-think`도 포함되어 있다. 이 64 GB RAM 기계의 장시간 다중 세션 `384K` 운용에서는 `20K` 초과 PCIe KV 스트리밍에서 관측한 KFD 스톨을 줄이려고 `--kv-resident 40960`을, 대화 캐시 메모리 압박을 피하려고 `--conversation-cache-slots 0`을 썼다(이 워크로드에서는 호스트 RAM 압박으로 스왑 스래싱 워치독 중단이 발생했었다).
>
> **2026-12-06 Qwen4-35B-A3B (`Q6_K`, 384K) 업데이트 ([`patches/qwen4/`](patches/qwen4/README.md), [`results/qwen4-35b-a3b-384k-q6k-rdna2.md`](results/qwen4-35b-a3b-384k-q6k-rdna2.md), [`config/engine.qwen4-384k-q6k.example.json`](config/engine.qwen4-384k-q6k.example.json)):** Qwen4-35B-A3B를 `Q6_K` GGUF 그대로(저비트 재양자화 팩 없음) **`384K` 설정 컨텍스트**(`--max-context 393216 --kv int8 --kv-resident 20480`; 속도는 최대 `16,058` 토큰 프롬프트까지, 품질은 약 `128K`에서 측정)와 DFlash2로 **RX 6900 XT 16 GiB** + Ryzen 7 7800X3D + 램 64GB 한 대에서 돌린다. 전문가 `10,240`개 중 `4,884`개(`47.7%`)가 VRAM에 있고 나머지는 고정(pinned) 램에 있다. Strata `0.2.25` 개발 커밋 `4e4ec7e28`(`PR #7774` + `#7786/#7782/#7784/#7797`) 위의 패치 7개는 `gfx1030` 디코드 커널, 비트 일치 무재배열 `Q6_K` 전문가 커널, W8A8 `dense_i8` 프롬프트 GEMM, `kv_stream` 짧은 세션 빠른 경로, opt-in FP16 QSA 인덱서 키, 적응 계층 시드다. 이미 패치가 들어간 빌드에서 전문가를 mmap에서 고정 램 아레나로 옮기고 적응 계층 설정, `STRATA_Q6K_RDNA2=2`, `STRATA_L3_PF` 끄기를 더해 greedy `strata_bench`(칸마다 1회 실행) 기준 **4K 프리필 `2,105.5 tok/s`(`+28.2%`)**, **16K `2,457.0 tok/s`**, **채팅 `103.8 tok/s`(`+41.4%`)**, **에이전트 디코드 `107.9 tok/s`(`+40.3%`)**, 에이전트 첫 토큰 `2.76 → 1.67초`를 기록했다. 게이트: `STRATA_Q6K_RDNA2=2` 비트 일치(`max_abs 0.000e+00`), `STRATA_IDX_FP16=1` 128K KL `0.0274`(PPL `6.4648 → 6.4630`), `STRATA_ADAPT_CHECKRES=1` `256 windows, 0 with mismatches`. KFD GPU 멈춤(16K 요청 하나에서 최대 `16.4초`)이 낀 칸은 따로 표시했고, 기준선 16K 요청에도 멈춤이 끼어 있어 16K `+62.2%`는 과대 추정이다. `STRATA_DENSE_I8`와 `STRATA_GR_RDNA_Q8_MODE=3`은 W8A8 경로이며 끝단 품질은 측정하지 않았다.
>
> **2026-12-04 Inkling-2-Mini (`strata-inkling`, `v0.2.24` + `PR #7335`) 업데이트 ([`patches/inkling2/`](patches/inkling2/README.md), [`results/inkling2-rdna2-pareto.md`](results/inkling2-rdna2-pareto.md)):** 루프 MoE 모델 `Inkling-2-Mini`(원본 체크포인트 `18.19 GiB`, `24 → 48` 방문/토큰)와 `DFlash2`를 단일 **RX 6900 XT 16 GiB** 안에 **`24/24` 100% 풀-VRAM 상주(`0` PCIe 스필, 여유 `612–648 MiB`)** 로 올리고 모든 신규 `gfx1030` 커널 `0 spill`을 달성했다. Wave32 `sdot4` SF4 MoE 이중 버퍼링 파이프라인(`BM64×BN128`, `196 VGPR`), `Q8_g32` + 2027번 이상치 고정 트렁크 완전 고속화, MSE 최적 `L20..23 MX8 → SF4` 트랜스코더, 4-split FP8 트리 Split-KV(2K 어텐션 `14.5 → 3.45–5.96 ms`), 온-GPU 무손실 샘플링 `DFlash2`(`temperature > 0`, 120-시드 $\chi^2$ 검증 + race 제거)를 결합해 순정 `v0.2.24`(`349.7 t/s` 2K 프리필 / `15.8–27.1 t/s` 디코드) 대비 최고 속도 티어 `t2c_sf4`로 **`2,067.7 tok/s` 2K 프리필(`0.99초`, `5.91×`)** 과 **`90.4 tok/s` 2K greedy DFlash2**, 균형 티어 `t2c_q8g32`로 **`65.7 tok/s` 일반 디코드** 와 **기준선을 이기는 `Top-1 97.66%` / `PPL 15.381` + `84.3 tok/s` 2K DFlash2**, 그리고 **실전 `temperature=0.7` 채팅 `72–90 tok/s`** 를 달성했다.
>
> **2026-11-28 P4 + P5 + v4 업데이트 (`patches/v2/0006-*.patch`, `0007-*.patch`, [`results/v4-p4-p5-and-stager-hardening.md`](results/v4-p4-p5-and-stager-hardening.md)):** 비트 일치 **P4** 디코드·CPU 최적화(`STRATA_MMVQ_RDNA2_IL=1`, 형상별 `DFlash2` `Q4_0` 자동 분기 `STRATA_DF2_RDNA2=1`, Zen 4 `Q2_0` 1-batch `STRATA_POOL_DEP_Q2=1` → **`DFlash2` Track A `86.17 → 91.16 tok/s`, `+5.79%`**), **P5** 16K 프리필 스테이징(`STRATA_I8_RDNA2_P5=1`, `STRATA_PF_P5_STAGE=1` → **16K combine `-57.85%`, `16k_r1` TTFT `12.97 → 12.61 s`**), 그리고 정상 경로에 추가 fence 없이 비동기 H2D 핀 메모리 재사용/해제 수명 경계를 닫은 **v4 `Prefill::Stager` 다중 요청 장애 복구 강화**(CPU 장애 주입 `47/47` 시나리오 통과)를 추가했다. Wave32에서 행렬 코어 없이 청크 삼각계(`WY` GDN, `0.33~0.91×`)가 `DPP8` 재귀보다 느린 원인과 미채택 후보(기본값 `0` 유지)도 함께 기록했으며, `v4` 예제 설정([`config/engine.v4-exact.example.json`](config/engine.v4-exact.example.json), [`config/engine.v4-dflash2.example.json`](config/engine.v4-dflash2.example.json))을 수록했다.
>
> **2026-11-27 v3 업데이트 (`patches/v2/0005-v3-rdna2-zen4-exact-kernels.patch`, [`results/v3-exact-kernels.md`](results/v3-exact-kernels.md)):** opt-in exact RDNA2·Zen 4 커널 6종(`STRATA_GDN_RDNA2=2`, `STRATA_QSA_RDNA2_LDS=1`, `STRATA_MMVQ_RDNA2_ROWS=1`, `STRATA_IQ512_EXACT_DOWN=1`, `STRATA_I8_RDNA2_SINGLE=1`, `STRATA_EXP_MODE=10`)을 `STRATA_IQ512_EXACT_GU=1`과 결합했다(CTest 28/28, settings 8/8, Metal `stubs_neon.cpp` strict syntax PASS). 전용 PCIe Gen4 NVMe(`--vram-reserve-mib 896`, `LM_I8` ON, 텍스트 전용) 웜 대칭 ABBA에서 무근사 **`EXACT_V3`** 는 전 구간 스텝당 시간 `-7.0%~-9.9%` 단축(`short`/`4k_r1`/`4k_r2` **`56.8~68.3 tok/s`**, 최고 **`69.19 tok/s`**), **`MTP6_V3`** 는 전 구간 스텝당 시간 `-3.5%~-4.2%` 단축(최고 **`98.76 tok/s` / `15.60 s`**)을 기록했다. `gfx1030` 최초 **DFlash2**(`selq4`, `STRATA_DF2_GEMM4=15`, `--spec 6 --draft-conf 0.5`) 2트랙 ABBA에서는 VRAM `~305 MiB` 절약(**`+155` 전문가 슬롯**)과 함께 코딩(**`101.2 tok/s`**, `+13.7%`, 최고 `105.9`)·4K 구조화(`+5.0%`)·논설(`+10.7%`)에서 `MTP6`를 앞섰고, 고엔트로피 `temp=1.0` 소설 창작·자유 수다에서는 `MTP6`가 `+4.5~5.9%` 우세했다.
>
> **2026-11-26 v2 업데이트 (Strata `2af30ccaa`, 태그 `v0.2.21.1` = Terminal 버전, 커스텀 패치 빌드):** opt-in Phase 1·2 RDNA2 패치([`patches/v2/`](patches/v2/README.md), [`results/v2-phase1-2.md`](results/v2-phase1-2.md); 비표준 텍스트 전용, `n=1~2`) 기준 웜 4K~16K 디코드는 근사 라우팅 OFF(`EXACT_P2` routing-off 기준) **50~59 tok/s**, 근사 라우팅 ON(`P1_MTP6`, 출력 변경 `STRATA_ROUTE_SMART`) **89~101 tok/s**다. 매칭 16K 직접 SSD 읽기량은 **-55.5%**(`53.97 → 23.99 GiB`, 시간 `-11.4%` / 처리량 `+12.9%`, `STRATA_LM_I8=1`) 줄였고, 드리프트 완화형 `P2_CAL`(808토큰 1세트 기준 `SMART v1` 대비 추가 NLL `-66.1%`, 8태스크 채점 + `finish_reason=="stop"` 8/8), CPU 컴포넌트 검증 완료 Zen 4 AVX-512 exact IQ Gate/Up 패치(`STRATA_IQ512_EXACT_GU=1`, E2E 표 미포함), fail-closed `O_DIRECT` 오류 처리 및 읽기 전용 NVMe 워치독([`scripts/nvme_watchdog.py`](scripts/nvme_watchdog.py))을 포함한다.

| | |
|---|---|
| [`hardware.md`](hardware.md) | 기계 사양, ROCm, 엔진 빌드 옵션 |
| [`results/qwen4-35b-a3b-384k-q6k-rdna2.md`](results/qwen4-35b-a3b-384k-q6k-rdna2.md) | **2026-12-06 Qwen4-35B-A3B `Q6_K` 384K:** mmap 기준선 → 데일리 설정(4K `2,105.5 t/s`, 채팅 `103.8 t/s`, 에이전트 디코드 `107.9 t/s`), 정확도 게이트, KFD 멈춤 표 |
| [`patches/qwen4/`](patches/qwen4/README.md) | **2026-12-06 Qwen4-35B-A3B 패치 `0001..0007`** (Strata `0.2.25` 개발 커밋 `4e4ec7e28` = `PR #7774` + `#7786/#7782/#7784/#7797` 베이스) |
| [`results/inkling2-rdna2-pareto.md`](results/inkling2-rdna2-pareto.md) | **2026-12-04 Inkling-2-Mini:** `24/24` 풀-VRAM 파레토 곡선(`2,068 t/s` 2K `0.99초`, `90.4 t/s` 2K DF2, `t2c_q8g32` `Top-1 97.66%`, `temp=0.7` 120-시드 무손실 검증) |
| [`patches/inkling2/`](patches/inkling2/README.md) | **2026-12-04 Inkling-2-Mini 패치 `0000..0004`** (Strata `v0.2.24` + `PR #7335` 베이스) |
| [`results/`](results/README.md) | 기존 v0.1.42 측정 효과, VRAM 분해, 실제 요청 분포 |
| [`results/v4-p4-p5-and-stager-hardening.md`](results/v4-p4-p5-and-stager-hardening.md) | **2026-11-28 P4+P5+v4:** `DFlash2` `91.16 tok/s` (`+5.8%`), 16K combine `-57.85%`, `Stager` `47/47` 장애 복구 강화 및 Wave32 경계 분석 |
| [`results/v3-exact-kernels.md`](results/v3-exact-kernels.md) | **2026-11-27 v3:** 신규 exact RDNA2·Zen 4 커널 6종(`0005`), 단위 검증, Gen4 NVMe 웜 ABBA(`EXACT_V3` +10~15%, `MTP6_V3`), 리눅스 NVMe/PCIe 절전 메모 |
| [`results/v2-phase1-2.md`](results/v2-phase1-2.md) | **2026-11-26 v2:** 커스텀 빌드 Phase 1·2 ABBA(`n=1~2`), 16K `LM_I8` I/O, 808토큰 드리프트·8태스크 완료 점검, CPU 전용 AVX-512 검증, 저장장치 완화 조치 |
| [`rejected.md`](rejected.md) | 이 하드웨어에서 시도했다가 손해 본 것 (2026-12-06 보강) |
| [`config/`](config/engine.v4-dflash2.example.json) | 자리표시자 서버 설정 (`engine.example.json` v0.1.42; `v2`/`v3`; **`engine.v4-exact.example.json` & `engine.v4-dflash2.example.json` v4**; **`engine.qwen4-384k-q6k.example.json` Qwen4-35B-A3B 384K**) |
| [`patches/`](patches/README.md) | v0.1.42 패치(`patches/engine/`, `patches/serve/`) 및 **`2af30ccaa`용 v2~v4 누적 opt-in 패치 `0001..0007`**([`patches/v2/`](patches/v2/README.md)) |
| [`scripts/nvme_watchdog.py`](scripts/nvme_watchdog.py) | 읽기 전용 sysfs 실시간 NVMe 상태·온도 워치독 및 단위 테스트(`test_nvme_watchdog.py`) |

관련 자료: 같은 PC에서 잰 연산 단위 측정은 [RDNA2 gfx1030 AI 최적화 핸드북](https://github.com/unixyo/rdna2-gfx1030-ai-handbook)에 있다. 핸드북 §9.18은 이 레시피 위에서 한 Strata 프리필 후속 연구(typical-J 타일, warm 병목)이고, 이 레시피의 설정을 바꾸지 않는다.

## 빠른 시작

### 기본 — Qwen4-35B-A3B 공개 코어 ([`AGENTS.md`](AGENTS.md)를 따른다)
1. [`unixyo/Strata`](https://github.com/unixyo/Strata/tree/research/qwen4-rdna2-20261204) 브랜치 `research/qwen4-rdna2-20261204`를 자기 `gfx103x`용으로 `-DSTRATA_GEOMETRY=q4_lite`와 명시적인 ROCm 컴파일러·prefix를 주고 빌드한 뒤, 필수 CTest와 Q6_K 패리티 게이트를 통과시킨다.
2. 공개 Qwen4-35B-A3B `Q6_K` GGUF가 단일 파일이거나, shard 2에 `per_layer_token_embd.weight`만 있는 2분할인지 확인한 뒤 포크 자체 도구로 변환한다. 변환부터 서빙까지 끝까지 돌린 배치는 단일 파일이다. 2분할은 헤더 계약만 확인했고, 실제 2분할 파일을 변환하거나 서빙한 적은 없다.
3. [`config/engine.qwen4-384k-q6k.example.json`](config/engine.qwen4-384k-q6k.example.json)에서 공개 코어 설정(DFlash2 드래프터 없음, 절대경로, `tokenizer`, 엔진 `log`)을 생성하고 스모크 테스트를 돌린다.

정확한 명령, 선택 자산, VRAM/RAM별 시작값은 [`AGENTS.md`](AGENTS.md)에 있다. DFlash2 없는 공개 코어는 벤치마크하지 않았다. 2026-12-06 수치는 `cc0fa3709`에서 DFlash2를 켜고 잰 것이다.

### 과거 기록 — Qwen3.8-Flash-Next 재현

#### 방법 A — `v4` 통합 스택 (Strata `2af30ccaa`, 태그 `v0.2.21.1` = Terminal 버전)
1. `gfx103x`를 지원하는 ROCm(예: AMD TheRock `gfx103X-all` 10.0.0, `HSA_OVERRIDE_GFX_VERSION` 미사용)을 준비한다.
2. Strata 커밋 `2af30ccaa`를 체크아웃한 뒤 **`patches/v2/0001-*.patch` ~ `patches/v2/0007-*.patch`** 7개를 순서대로 `git am`으로 적용하고(단독 체리픽용 `0000-*`은 이미 `0001..0007`에 포함되어 있으므로 건너뛴다; 상세 [`patches/v2/README.md`](patches/v2/README.md)), `gfx1030`용 HIP으로 빌드한다.
3. ISTA-DASLab `SC117 IQ3_XXS` 전문가 pack(및 `DFlash2` 사용 시 `selq4` pack)을 Strata 도구로 준비한다.
4. [`config/engine.v4-exact.example.json`](config/engine.v4-exact.example.json) 또는 [`config/engine.v4-dflash2.example.json`](config/engine.v4-dflash2.example.json)을 복사해 `<...>` 경로를 채우고 서버를 켠다.

#### 방법 B — `v0.1.42` 기준선
1. Strata `v0.1.42`에 `patches/engine/*.patch`(및 구형 Python 서버 사용 시 `patches/serve/*.diff`)를 적용해 `gfx1030`용 HIP로 빌드한다(`hardware.md`).
2. `config/engine.example.json`을 복사해 `<...>` 경로를 채우고 서버를 켠다.

## 효과가 컸던 순서 (과거 Qwen3.8-Flash-Next `v0.1.42` 레시피)

1. **IQ3_S 대신 IQ3_XXS.** 램 64GB에서는 40GiB인 IQ3_XXS 전문가가 페이지 캐시에 다 올라가고, 47GiB인 IQ3_S는 다 못 올라간다. 이것만으로 프리필이 1.1~3.5배 올랐고 디코드는 22~41에서 40~45 tok/s가 됐다.
2. **gfx1030 프롬프트 경로:** rocBLAS 튜닝표를 쓴 FP16 프롬프트 GEMM(`STRATA_HIP_PROMPT_F16`, `STRATA_ROCBLAS_TUNING`), SIMT QSA select. #3381 프롬프트 어텐션 백포트(패치 0005)는 int8 KV에서만 돈다. 최종 설정의 k8v4 KV에서는 split 경로로 되돌아가 아무 일도 하지 않는다(`results/` 3단계).
3. **GDN 스위치**(`STRATA_GDN_HEAD/PP/CONVL2/NOY`, `STRATA_CVEC_FUSE`): 프롬프트 길이에 따라 +5~12%.
4. **`STRATA_ROUTE_RESIDENT=1.0`:** 디코드 +8~18%. 다만 모델 출력이 달라진다. 자기 작업으로 품질을 확인할 것.
5. **램은 페이지 캐시에 양보한다.** 전문가를 램에 고정하거나 상주 KV를 늘리면 전부 느려졌다.

## 한계 (과거 Qwen3.8-Flash-Next `v0.1.42` 레시피)

- 기계 하나, 모델 하나. 칸마다 실행 횟수가 적다(대부분 2~4회).
- 엔진 기반은 v0.1.42다. 본가는 그 뒤로 많이 바뀌었다(작성 시점 v0.2.8). 일부는 이미 본가에 들어갔거나 더는 맞지 않을 수 있다.
- IQ3_XXS, k8v4, 256K 설정에서 답변 품질은 끝까지 측정하지 않았다.

## 기여

- 방향 설정, 로컬 하드웨어 운용 및 최종 검증: 리포 주인.
- 장시간 RDNA2/Zen4 커널 탐색, `v2`/`v3` 패치 작성, `v4` `Stager` DMA 장애 복구 강화 및 Wave32 경계 실험: **GPT Pro**.
- 초기 `v0.1.42` 레시피 정리, 독립 교차 감사 및 문서화: **Claude**.
- `P4`/`P5` 디코드·16K 프리필 패치(`native_mmvq_il`, `DF2_RDNA2`, Zen4 `POOL_DEP_Q2`, `PF_P5_STAGE`), 실측 ABBA 벤치마크, NVMe/PCIe PM 안정화 및 리포 패키징: **Gemini**.

## 라이선스

MIT. 패치는 Strata(MIT, Niko1221 and the Strata contributors)에서 파생됐다. 패치 0002, 0003, 0005는 @Vop3p가 올린 Strata PR #1151, #1167, #3381을 백포트한 것이고, 그 변경의 공로는 원작자에게 있다. Qwen4 시리즈의 패치 `0002`에 든 `dense_i8`은 rdna2-diffusion-sage-hip의 int8 GEMM을 @Vop3p가 Strata에 통합한 것으로, [Strata PR #7519](https://github.com/Niko1221/Strata/pull/7519)에 공개됐다(자세한 내용은 [`patches/qwen4/README.md`](patches/qwen4/README.md#credit)).
