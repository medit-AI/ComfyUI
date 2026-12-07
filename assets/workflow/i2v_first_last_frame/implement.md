# fatberg_slim I2V/FLF/Loop v4.1 (Civitai) — 로컬 테스트 정리

원본: `fatberg_slim_I2V_V_4.1_KSampler.json` (출처 info.txt)

## 1. 워크플로 분석

### 그대로 실행 가능 여부: 불가 (커스텀 노드 12종 미설치)
| 미설치 노드 | 패키지 | 용도 | 대체 |
|---|---|---|---|
| SetNode / GetNode | KJNodes(일부만 설치됨) | 배선 정리 | 불필요 |
| rgthree Fast Groups Bypasser/Muter, Label | rgthree | 모드 스위치 UI | 불필요 |
| mxSlider, easy *, MathExpression, ImageFromBatch+, JWImageExtractFromBatch, DF_DynamicPrompts_Text_Box | 각종 유틸 | 프레임 계산·UI | 불필요 |
| RIFE VFI (rife47) | comfyui-frame-interpolation | 보간 | 코어 `FrameInterpolate` (RIFE v4.25) |
| GIMMVFI_interpolate | ComfyUI-GIMM-VFI | 보간(옵션) | 미적용 |
| RTXVideoSuperResolution ×1.5 | comfyui_nvidia_rtx_nodes | 업스케일 | 4xNomosWebPhoto ×1.5 |

→ 샘플링 핵심은 모두 코어 노드라, **레시피만 추출해 실험 하네스(`runner.py`)로 재현**.

### 추출한 레시피 (FLF 모드)
| 항목 | 값 |
|---|---|
| 모델 | 공식 Wan2.2 I2V A14B fp8_scaled (HIGH/LOW) — 로컬 Comfy-Org 버전 사용 (원본은 KJ 버전) |
| LoRA HIGH | `Wan_2_2_I2V_A14B_HIGH_lightx2v_MoE_distill_lora_rank_64_bf16` **strength 1.5** |
| LoRA LOW | `lightx2v_I2V_14B_480p_cfg_step_distill_rank128_bf16` **strength 1.5** |
| 샘플러 | KSamplerAdvanced, **euler_ancestral / simple**, steps 6, split 3 (HIGH 0-3, LOW 3-6), cfg 1 |
| shift | 8 (ModelSamplingSD3) |
| NAG | 없음 |
| 길이 | 81 frames (16fps, 5s) |
| 후처리 | **ColorMatch (mkl, 원본 기준)** → RTX VSR ×1.5 → RIFE ×3 (48fps) |
| 해상도 | 832×480 / 480×720 (기본값) |
| 텍스트 인코더 | `nsfw_wan_umt5-xxl_fp8_scaled` (로컬은 일반 umt5 fp8 사용) |

라이선스: 공식 Wan2.2(Apache-2.0) + lightx2v LoRA(Apache-2.0) → **상업 사용 경로로 유력** (Remix 모델 대체 후보)

## 2. 추가 작업

### 다운로드
- `/data1/jooyonglee/public/models/wan_loras/Wan_2_2_I2V_A14B_HIGH_lightx2v_MoE_distill_lora_rank_64_bf16.safetensors` (631MB, Kijai/WanVideo_comfy) → `models/loras/` 심볼릭 링크

### 실험 하네스 수정 (`/data1/jooyonglee/public/img2vid/wan/exp/runner.py`)
- `MODELS["fatberg"]`: 공식 HIGH/LOW + 위 LoRA 2종 (`lora_str` 1.5)
- `colormatch` 옵션: VAEDecode 직후 `ColorMatch(mkl)`, raw 저장도 ColorMatch 적용본

### 테스트 s12_fatberg (`cfg/s12.json`, 10s 영상, 640×960 기준, Nomos ×1.5)
| 변형 | 내용 |
|---|---|
| `FB_pure_*` | 레시피 그대로 (shift 8, NAG 없음, ColorMatch, RIFE ×3 48fps) |
| `FB_nag15_*` | + NAG 15 (치아 negative 반영) |
| `FB_ourpost_*` | + NAG 15 + shift 12 + RIFE ×4 32fps (우리 최종 설정 쪽으로) |
| `OURS_ver` | 기준: 현재 최종 설정 (Remix, lcm, shift 12, NAG 15) |

얼굴: dule, egzon, ver / 동작: 좌우 고개 돌리기 (치아 고정 프롬프트)
기준 비교 영상: `s10_pose_expr/P_turn2_dule`, `P_turn2_egzon` (동일 프롬프트, 현재 최종 설정)

출력: `output/wan22_exp/s12_fatberg/`, 결과 CSV: `exp/results/s12_fatberg*.csv`

## 3. 결과 (2026-12-04, s12_fatberg, 10개 모두 정상)

시간: 172~203s/영상 (10s, Nomos ×1.5 포함) — 현재 최종 설정(172~210s)과 동일 수준.
지표: raw 16fps 기준, 첫 프레임 대비 (metrics.py). id = ArcFace, 입 SSIM/ΔE = 치아 보존, open = 입 벌림 배수.

| 얼굴 | 설정 | id 평균 | id 최소 | 입 벌림 최대 | 입 SSIM | 치아 ΔE | 움직임 최대 |
|---|---|---|---|---|---|---|---|
| dule | **현재 최종 (P_turn2)** | **0.863** | **0.734** | 2.08 | **0.47** | **8.8** | 0.41 |
| dule | FB_pure | 0.801 | 0.665 | 2.27 | 0.33 | 14.9 | 0.47 |
| dule | FB_nag15 | 0.799 | 0.682 | 2.15 | 0.34 | 11.1 | 0.50 |
| dule | FB_ourpost | 0.780 | 0.620 | 2.39 | 0.34 | 13.1 | 0.51 |
| egzon | **현재 최종 (P_turn2)** | **0.790** | 0.473 | 1.83 | **0.52** | **8.9** | 0.57 |
| egzon | FB_pure | 0.700 | 0.473 | 1.36 | 0.37 | 9.8 | 0.48 |
| egzon | FB_nag15 | 0.750 | **0.531** | 1.52 | 0.36 | 10.7 | 0.43 |
| egzon | FB_ourpost | 0.699 | 0.413 | 1.76 | 0.38 | 10.5 | 0.48 |
| ver | **현재 최종 (OURS_ver)** | **0.868** | 0.672 | 1.36 | **0.69** | **5.9** | 0.29 |
| ver | FB_pure | 0.809 | 0.625 | 1.20 | 0.57 | 8.1 | 0.28 |
| ver | FB_nag15 | 0.836 | **0.732** | **1.10** | 0.57 | 6.7 | 0.23 |
| ver | FB_ourpost | 0.827 | 0.703 | 1.20 | 0.56 | 7.8 | 0.26 |

### 결론
- **identity·치아 보존은 현재 최종 설정(Remix + lcm + shift12 + NAG15)이 3명 모두 우세** (id +0.03~0.09, 입 SSIM +0.1, ΔE 낮음)
- fatberg는 움직임이 더 크고(dule) 색 대비가 강함 → ColorMatch(mkl)·euler_ancestral 영향으로 치아 색 ΔE 상승
- fatberg 변형 중에서는 **FB_nag15가 가장 안정** (NAG가 공식 모델에서도 입 벌림·치아 변형 억제)
- shift 12로 올린 FB_ourpost는 오히려 악화 → 공식+lightx2v 조합에는 shift 8 유지
- **의미**: 공식 Wan2.2 + lightx2v(Apache-2.0)로도 nod가 아닌 turn 동작은 실사용 가능한 품질 → Remix 라이선스 문제 시 **FB_nag15가 상업용 대안**. 다음: ColorMatch 끄기 / sampler lcm / LoRA 강도 1.0~1.5로 격차 축소 시도
