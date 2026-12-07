# Wan Damme (Rapid WAN 2.2 TI2V-5B 4-step) — 테스트 준비

출처: `assets/safetensors/wan_damme/info.txt` (Civitai 1995164)

| 버전 | 파일 | 구성 |
|---|---|---|
| fp8 Turbo | WAN-DAMME-2.2-TI2V-5B-fp8.safetensors (12.8GB) | TI2V-5B fp8 + `Wan22_TI2V_5B_Turbo_lora_rank_64` 병합, CLIP·VAE 포함 |
| fp8 Fast | WAN-DAMME-2.2-TI2V-5B-fp8-alt.safetensors (12.8GB) | TI2V-5B fp8 + `Wan2_2_5B_FastWanFullAttn_lora_rank_128` 병합 |

- 권장: 4 step, cfg 1, euler / sa_solver / uni_pc, simple / normal / beta, 1280×704 또는 704×1280, latent ×0.8 (과채도 방지)
- **라이선스 주의**: Civitai `allowCommercialUse: RentCivit` (Civitai 생성 서비스에서만 상업 허용) → 서비스 사용 불가 가능성. 원재료(TI2V-5B Apache-2.0, Kijai LoRA)는 HF에서 따로 받아 직접 조합 가능
- Civitai 다운로드는 **API 토큰 필요** (401)

### 다운로드 (`/data1/jooyonglee/public/models/wan_damme/`)
| 파일 | 출처 | 상태 |
|---|---|---|
| wan2.2_ti2v_5B_fp16.safetensors (~10GB) | Comfy-Org/Wan_2.2_ComfyUI_Repackaged | 다운로드 중 |
| Wan22_TI2V_5B_Turbo_lora_rank_64_fp16.safetensors (332MB) | Kijai/WanVideo_comfy | 다운로드 중 |
| (보유) fastwan2.2_ti2v_5b_bf16 = 5B + FastWan 병합본 | 로컬 | "Fast" 버전 대응 |
| (보유) wan2.2_vae, umt5 fp8 | 로컬 | |
| WAN-DAMME 체크포인트 원본 2종 | Civitai | 토큰 받으면 받기 |

### 테스트 계획
- 원본 Damme(토큰 있을 때) vs 직접 조합(5B + Turbo LoRA / FastWan) vs 현재 14B 최종 설정
- 같은 얼굴(dule, egzon, ver)·같은 동작, 704×1280 4-step, 속도/치아/identity 비교

### 다운로드 완료 (2026-12-04)
- `wan2.2_ti2v_5B_fp16.safetensors` (9.4GB), `Wan22_TI2V_5B_Turbo_lora_rank_64_fp16.safetensors` (317MB) → `models/diffusion_models`, `models/loras` 심볼릭 링크
- Civitai 원본 체크포인트: 미다운로드 (토큰 필요)

### 하네스 수정 (`exp/runner.py`)
- `build5b()`: TI2V-5B 전용 그래프 — UNETLoader → (Turbo LoRA) → (NAG) → ModelSamplingSD3 → KSampler → (LatentMultiply) → VAEDecode(wan2.2_vae) → RIFE
  - 이미지 조건: `Wan22ImageToVideoLatent(start_image)` (14B의 FLF와 달리 첫 프레임만 지원)
- 모델 키: `5b_turbo` (base fp16 + Turbo LoRA = Damme "fp8 Turbo" 재현), `5b_fast` (로컬 FastWan 병합본 = Damme "fp8 Fast" 대응)
- `latmul` 옵션 (권장 latent ×0.8)

### 테스트 s13_damme5b (`cfg/s13.json`)
공통: 704×1280, 121 frames(24fps, 5s) → RIFE ×2 → 48fps, 4 step, cfg 1, euler / simple, shift 8, 동작 turn + 치아 고정 프롬프트, 업스케일 없음
| 변형 | 내용 |
|---|---|
| D5_turbo | Turbo LoRA + latent ×0.8 (Damme 권장) |
| D5_turbo_lat1 | latent ×0.8 없음 |
| D5_turbo_nag15 | + NAG 15 |
| D5_fast | FastWan 병합본 + latent ×0.8 |

얼굴: dule, egzon, ver / 비교 기준: s8 `I_640_turn_*` (14B 최종 설정, 640, 5s, 46s)
출력: `output/wan22_exp/s13_damme5b/`

### 결과 (2026-12-04, 12개 모두 정상)
시간: **42~44s/영상** (704×1280, 5s, 첫 실행만 68s 로딩 포함) — 14B 640×960 5s(46s)와 비슷한 시간에 해상도 ↑
| 얼굴 | 설정 | id 평균 | id 최소 | 입 벌림 최대 | 입 SSIM | 치아 ΔE | 움직임 최대 |
|---|---|---|---|---|---|---|---|
| dule | **14B 최종 (I_640_turn)** | **0.906** | **0.756** | **1.79** | **0.57** | 9.6 | 0.39 |
| dule | D5_turbo | 0.852 | 0.645 | 2.30 | 0.39 | 12.9 | 0.31 |
| dule | D5_turbo_lat1 | 0.854 | 0.624 | 2.33 | 0.36 | 14.6 | 0.30 |
| dule | D5_turbo_nag15 | 0.838 | 0.647 | 1.97 | 0.40 | **9.2** | 0.31 |
| dule | D5_fast | 0.642 | 0.271 | 2.69 | 0.36 | 14.3 | 0.44 |
| egzon | **14B 최종** | **0.865** | **0.580** | **1.49** | **0.64** | **10.0** | 0.48 |
| egzon | D5_turbo | 0.719 | 0.403 | 1.86 | 0.41 | 16.3 | 0.58 |
| egzon | D5_turbo_lat1 | 0.731 | 0.408 | 1.86 | 0.37 | 16.4 | 0.58 |
| egzon | D5_turbo_nag15 | 0.741 | 0.343 | 1.98 | 0.48 | 10.3 | 0.49 |
| egzon | D5_fast | 0.381 | 0.183 | 2.96 | 0.38 | 15.7 | 0.55 |
| ver | 14B 최종 | 0.901 | 0.697 | 1.30 | **0.75** | 4.0 | 0.33 |
| ver | D5_turbo | 0.911 | 0.812 | 1.11 | 0.69 | 3.0 | **0.11** |
| ver | D5_turbo_lat1 | 0.910 | 0.793 | 1.10 | 0.66 | 1.9 | 0.11 |
| ver | D5_turbo_nag15 | 0.882 | 0.685 | 1.33 | 0.68 | 4.6 | 0.21 |
| ver | D5_fast | 0.716 | 0.514 | 1.09 | 0.56 | 15.6 | 0.04 |

### 결론
- **5B Turbo는 같은 시간에 더 높은 해상도(704×1280)**를 내지만 identity·치아 보존은 14B 최종 설정보다 낮음 (id −0.05~0.15, 입 SSIM −0.1~0.2)
- ver는 id가 높지만 움직임이 거의 없음(0.11) → 고개를 거의 안 돌린 결과라 비교 의미 낮음
- 5B는 **첫 프레임만 조건**(FLF 미지원) → 끝 프레임이 원본으로 돌아오지 않고 미소가 커진 채 끝남
- latent ×0.8: 치아 ΔE 소폭 개선(dule 14.6→12.9), 나머지 차이 미미
- NAG 15: 치아 색(ΔE)·입 SSIM 개선 → 5B에서도 유효
- **FastWan 병합본은 사용 불가**: egzon에서 얼굴이 화면을 채우는 클로즈업으로 붕괴, 치아 누렇게 변함 (id 0.38)
- **판단**: 치아/identity 보존이 핵심이라 **14B 최종 설정 유지**. 5B Turbo + NAG는 "빠른 고해상도 미리보기" 용도 정도
- Civitai 원본(Turbo/Fast 병합 fp8)은 같은 구성이라 결과 차이는 크지 않을 것으로 예상 → 토큰 받으면 확인용으로만 테스트
