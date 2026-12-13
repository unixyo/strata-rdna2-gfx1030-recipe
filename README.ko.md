# RDNA2(gfx1030)에서 Strata 돌리기: RX 6900 XT 한 장 + RAM 64 GB 레시피

[English](README.md)

이 저장소는 [Strata](https://github.com/Niko1221/Strata)를 패치하고 조정해서, 큰 MoE 모델을 **AMD Radeon RX 6900 XT 16 GB**(`gfx1030`, RDNA2) 한 장과 **RAM 64 GB**로 Linux에서 돌린 기록이다. RX 6900 XT는 AMD의 Linux용 ROCm 지원 목록에 없다. 이 저장소의 측정은 모두 이 카드 한 장에서 했다.

**시작하는 곳:** [`AGENTS.md`](AGENTS.md)(코딩 에이전트와 함께) 또는 [빠른 시작](#빠른-시작)(직접). 둘 다 기본은 벤치마크하지 않은 공개 코어이고, 무엇을 쟀는지는 다음 절에 있다.

## 현재 결과: Qwen4-35B-A3B 파생 모델, `Q6_K`, 2026-12-06

**무엇을 쟀고, 따라 하면 무엇을 돌리게 되나.** 아래 수치는 포크 `unixyo/Strata`의 빌드 `cc0fa3709`(그 포크의 병합 커밋 `4e4ec7e28` + [`patches/qwen4/0001..0007`](patches/qwen4/README.md))에서, 로컬에서 준비했고 공개하지 않은 DFlash2 초안 모델 등의 파일과 함께, 아래 조건에 적은 파생 모델의 `Q6_K` GGUF로 잰 것이다. [`AGENTS.md`](AGENTS.md)의 기본 설치는 공개 코어(브랜치 head `ae1efb162`, DFlash2 없음)에 사용자가 고른 공개 Qwen4-35B-A3B `Q6_K` GGUF를 쓰며, 어느 기계에서도 벤치마크하지 않았다. 그 설치에서 이 수치를 기대하면 안 된다.

| | 일상 설정 | 같은 브랜치의 이전 빌드 | 변화 |
|---|---:|---:|---:|
| 4K 프롬프트(4,020토큰): 프리필 속도 | **2,106 tok/s** | 1,642 tok/s | +28% |
| 4K 프롬프트: 첫 토큰까지 시간 | 1.93초 | 2.47초 | |
| 16K 프롬프트(16,058토큰): 프리필 속도 | **2,457 tok/s** | ⚠ 1,515 tok/s | 적지 않음: 기준 쪽 요청에 5.8초 정지가 있었다 |
| 채팅 디코딩, 질문 3개의 중앙값 | ⚠ **104 tok/s** | 73.4 tok/s | +41% |
| 에이전트 디코딩, 5턴의 중앙값 | ⚠ **108 tok/s** | ⚠ 76.9 tok/s | +40% |
| 에이전트 첫 토큰까지 시간, 1-5턴의 중앙값 | ⚠ **1.67초** | ⚠ 2.76초 | −40% |

⚠ 그 칸의 요청 중 하나 이상에 KFD 드라이버 정지가 있었다. 정지 시간은 잃은 시간의 상한이고, [결과 문서](results/qwen4-35b-a3b-384k-q6k-rdna2.md)에 하나하나 적혀 있다. 프리필 속도는 엔진이 잰 프롬프트 읽기 수치(4,020토큰을 1,909 ms)이고, 첫 토큰까지 시간(TTFT)은 벤치마크가 요청을 보낸 시점부터 첫 토큰을 받을 때까지 잰 시간이다. 에이전트 첫 턴만 보면 첫 토큰까지 0.889초와 1.532초였고, 둘 다 정지가 없었다. 이전 빌드의 2.3초 정지는 그다음 턴(3.08초)에 있었고, 이 턴은 중앙값에 들어간다.

**두 열 사이에 바뀐 것.** 여러 변경을 묶은 전후 비교다. 이전 빌드에도 앞선 패치들의 커널 스위치와 DFlash2가 이미 켜져 있었다. 변경 항목: 전문가 배치(mmap에서 고정 RAM 아레나로, VRAM 예약 896에서 512 MiB로), 프리페치·적응형 계층 및 기타 실행 스위치(각 실행의 업스트림 `config.json`에 나열), `Q6_K` 커널 모드 1에서 2로, 그리고 더 나중 빌드(`0007`이 들어간 `cc0fa3709`. 이전 빌드의 커밋은 기록되지 않았다). 한 빌드 안에서 `0007`을 껐다 켜 본 결과는 두 빌드 모두 "no decode gain beyond run-to-run spread"(실행 간 편차를 넘는 디코딩 향상 없음)였다. 이 모델로 순정 Strata는 측정하지 않았다.

**조건.** 가중치는 Qwen4-35B-A3B 파생 모델의 `Q6_K` GGUF이고, 공식 Qwen 가중치가 아니다. 업스트림 보고서는 그 저장소와 파일 해시를 밝히지 않았다. 파일은 받은 그대로 썼고, 더 낮은 비트로 다시 양자화한 팩은 없다. `--max-context 393216`으로 설정했고, 이는 모델의 학습 컨텍스트 262,144를 넘는다. 속도는 16,058토큰까지의 프롬프트로 쟀고, 품질은 약 128K에서만 평가했다. 전문가 10,240개 중 4,884개가 VRAM에, 나머지는 고정 RAM에 있다. greedy `strata_bench`, 조건마다 1회 실행.

**출력이 바뀌는 부분.** `native_expert_parity`에서 `Q6_K` 커널 모드 2는 시험한 경우(크기 0-8, grid 3과 9)에 모드 0과 비트 단위로 같았다. 128K에서 두 설정을 각자의 기준과 비교했다: int8 KV 캐시는 FP16 KV 대비 평균 KL 0.0238, FP16 인덱서 키와 지연 RoPE 테이블 조합은 FP32 인덱서 대비 평균 KL 0.0274. 둘 다 일상 설정 전체의 종단 간 품질 결과는 아니다. W8A8 경로 두 개가 두 열 모두에서 켜져 있었고 종단 간 품질 수치가 없다. 하나는 `STRATA_DENSE_I8`로, `patches/qwen4/0002`의 `dense_i8`을 켠다. `dense_i8`은 rdna2-diffusion-sage-hip의 int8 GEMM을 @Vop3p가 Strata에 통합한 것으로, [Strata PR #7519](https://github.com/Niko1221/Strata/pull/7519)에 공개됐다([Credit](patches/qwen4/README.md#credit) 참고). 다른 하나는 `STRATA_GR_RDNA_Q8_MODE=3`이다. 배치 설정은 어떤 전문가가 GPU에서 돌고 어떤 것이 CPU에서 도는지를 정한다. 배치 검사(256개 창, 불일치 0)는 상주 상태를 확인한 것이지 출력을 확인한 것이 아니다.

**원본 데이터.** 업스트림 Strata가 이 벤치마크를 커뮤니티 보고서로 커밋했다(커밋 [`559c5cb`](https://github.com/Niko1221/Strata/commit/559c5cb9524257aa52a1c284f9cd3f6870465075)). 실행 9개 중 5개의 요청별 JSON, 엔진 로그, 설정이 [`data/`](https://github.com/Niko1221/Strata/tree/main/docs/bench-results/2026-12-06-community-rx-6900-xt-qwen4-35b-a3b-q6k-384k/data)에 있고, 위 두 열의 실행이 그 안에 있다. 나머지 4개는 요약만 있다.

## 다른 사람들이 확인한 것

- **RX 6800, Qwen4 패치**([#3](https://github.com/unixyo/strata-rdna2-gfx1030-recipe/issues/3)): 일곱 개가 모두 `git am`으로 적용됐고 동등성 검사 열 개를 모두 통과했다. 비교 대상은 보고자 자신의 포크에 단순 이식한 #7774이고, Unsloth `UD-IQ4_XS` 팩에서 DFlash2, `STRATA_DENSE_I8`(레시피가 exact가 아니라고 표시해 꺼 둠), 품질 벤치마크 없이 측정했다. [기준 빌드](https://github.com/0xra0/Strata/blob/3806a8ea8a1553c204c252cd2f580c1baffdf17d/docs/bench-results/2026-12-05-community-rx6800-qwen4-35b-a3b/README.md#L78-L106) 대비 [패치 빌드](https://github.com/0xra0/Strata/blob/3806a8ea8a1553c204c252cd2f580c1baffdf17d/docs/bench-results/2026-12-06-community-rx6800-qwen4-35b-a3b-qwen4rdna2/README.md#L58-L81)에서 채팅 디코딩은 8.9%(각 9건), 에이전트 디코딩은 10.1%(각 3세션, 후속 15턴) 빨라졌다. 프리필은 4K에서 1.3%(각 3건), 16K에서 1.4%(기준 3건 중 2건 완료·1건 `SIGABRT`, 패치 3건 모두 완료) 느려졌다. MTP 사이드카 디코딩(`--spec 4`)은 12.9% 빨라졌고, 이 수치는 빌드마다 요청 1건씩만 따로 측정한 결과다. 보고자는 `Q6_K` 커널이 그 팩에 해당하지 않으며 위의 대표 수치는 다른 하드웨어에서 나온 것이라고 적었다("not reproduced here", 여기서 재현하지 않음).
- **RX 6900 XT 두 장, INT8 프롬프트 커널**([#1](https://github.com/unixyo/strata-rdna2-gfx1030-recipe/issues/1)): Vop3p가 [rdna2-diffusion-sage-hip](https://github.com/unixyo/rdna2-diffusion-sage-hip)의 INT8 행렬 커널을 Strata 프롬프트 경로에 넣었고, 정규화 블록 Walsh-Hadamard 회전도 그쪽이 구현했다. 그쪽은 그 저장소의 `convrot256`에서 착안했다고 적었다. `convrot256`은 ConvRot 방법을 그 저장소에서 HIP로 옮긴 것이고, 그 방법 자체는 그 저장소에서 나온 것이 아니다. 이 레시피의 `patches/qwen4/0002`에 그 통합이 들어 있다([Credit](patches/qwen4/README.md#credit) 참고). Qwen3.8-Flash-Next `IQ3_S`, 같은 프로덕션 바이너리에서 회전 W8A8 대 FP16, 교차 2쌍: 프롬프트 읽기 4K +7.3%에서 128K +18.0%, Strata 정상성 검사 12/12. 그쪽의 열린 업스트림 PR [Niko1221/Strata#7519](https://github.com/Niko1221/Strata/pull/7519)는 리베이스한 업스트림 `main`에서 따로 잰 A/B를 보고한다.
- **RX 6900 XT, Strata v0.2.27의 `.strata` 팩**([#2](https://github.com/unixyo/strata-rdna2-gfx1030-recipe/issues/2)): 이 팩은 `strata-q4-lite` 엔진에서 돈다. 보고자는 이 저장소의 예전 패치, 즉 Flash-Next GGUF 묶음(v3·v4 패치를 포함한 `patches/v2/`와 `patches/engine/`)과 Inkling-2 패치를 하나씩 살펴보고, 거의 모두 그 엔진에 해당하지 않는다고 확인했다([그쪽의 패치 표](https://github.com/aiordanescu/Strata/blob/3d17150cdb/docs/RDNA2_GFX1030.md)). 위의 Qwen4 패치 일곱 개에 관한 이슈는 아니다. 그 패치들은 `-DSTRATA_GEOMETRY=q4_lite`로 빌드한 GGUF `strata` 엔진에서 돌고 `strata-q4-lite`에서는 돌지 않지만, `strata-q4-lite`도 컴파일하는 커널 소스 여덟 개를 바꾼다(v0.2.27의 [`q4_mixer_sources.cmake`](https://github.com/Niko1221/Strata/blob/117c554a8/engine/src/q4lite/q4_mixer_sources.cmake#L5-L10)). 그 엔진에서는 시험하지 않았다. 예전 패치 중 `patches/engine/0005`(Vop3p의 Strata PR #3381 백포트) 하나는 보고자가 Qwen4에 맞게 고쳐 프롬프트 속도 +2~+3%를 쟀고, 비트 일치가 아니라 선택 사항으로 두었다. 2026-12-13에 보고자는 이 링크에 동의했고, 자기 기계가 이제 업스트림 v0.2.30에서 GGUF 경로(ISTA-DASLab의 GSQ-RCO `IQ3_XXS` Qwen4와 Qwen의 MTP 헤드, 루프 끔)로 돈다며 `patches/qwen4` 묶음이 "now applies to my setup, we'll report if we try it"(이제 내 설정에 적용되니, 시도하면 알려 주겠다)라고 적었다. 실행 결과는 아직 보고하지 않았다.

## 이전 결과

- **Inkling-2-Mini, 2026-12-04**([결과](results/inkling2-rdna2-pareto.md)): 16 GB 카드에 다 들어가도록 가중치를 다시 인코딩하는 최고 속도 계층에서 2K 프롬프트 읽기가 2,062.9-2,067.7 tok/s였고, 순정 Strata v0.2.24는 349.7 tok/s였다(5.91배). 이 범위가 몇 번의 속도 측정에서 나왔는지는 보고서에 없다. FP32 CPU 기준 대비 top-1 일치 95.3%는 별도의 `kld-eval` 패널(n = 128)에서 나온 값이다.
- **Qwen3.8-Flash-Next, 2026년 10월**([results/README.md](results/README.md)): 하루 동안의 변경으로 9.7K 프롬프트가 382-414에서 약 1,200-1,300 tok/s로, 짧은 답변 디코딩이 26-37에서 50-64 tok/s로 올랐다. 대부분은 더 작은 양자화(IQ3_S에서 IQ3_XXS)와 설정에서 왔고, 디코딩 수치에는 출력을 바꾸는 스위치(`STRATA_ROUTE_RESIDENT`, 예시 설정에서 켜짐)가 포함돼 있다.

## 어디에 무엇이 있나

2026-11-26부터 2026-12-09까지의 날짜별 업데이트(v2, v3, P4/P5/v4, Inkling-2-Mini, Qwen4, 업스트림 현황)는 [`CHANGELOG.ko.md`](CHANGELOG.ko.md)에 최신순으로 있다. 각 항목에 패치와 결과 문서 링크가 있다.

| | |
|---|---|
| [`AGENTS.md`](AGENTS.md) | 코딩 에이전트로 시작하는 곳: 기본 경로 하나(`unixyo/Strata` `research/qwen4-rdna2-20261204` 위의 공개 코어)와 검증 관문. 개별 환경 지원은 하지 않는다. |
| [`hardware.md`](hardware.md) | 기계, ROCm 빌드, 엔진 빌드 플래그 |
| [`results/`](results/) | 측정마다 파일 하나. `results/README.md`는 2026년 10월 Qwen3.8(v0.1.42) 보고서다 |
| [`patches/`](patches/README.md) | 모든 패치 묶음과 각각의 기준 커밋 |
| [`config/`](config/) | 경로를 지운 예시 설정 |
| [`rejected.md`](rejected.md) | 이 하드웨어에서 시도했다가 진 것 |
| [`CHANGELOG.ko.md`](CHANGELOG.ko.md) | 날짜별 업데이트, NVMe 워치독, 핸드북 §9.18 안내 |

관련 자료: 같은 PC에서 잰 연산 단위 측정은 [RDNA2 gfx1030 AI 최적화 핸드북](https://github.com/unixyo/rdna2-gfx1030-ai-handbook)에 있다. 패치는 AI 모델과 함께 썼다. [기여](#기여)에는 v4와 P4/P5까지의 작업에 대해 모델 이름이 있고, Qwen4(`0001..0007`)와 Inkling-2 패치는 아직 없다.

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
