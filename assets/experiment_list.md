# 실험 목록 요약 (~2026-12-04)

경로 약어: `OUT` = `/workspace/repo/ComfyUI/output`, `EXP` = `/data1/jooyonglee/public/img2vid/wan/exp`, 모델 = `/data1/jooyonglee/public/...`

---

## 1. img2vid (이미지 → 영상)

| 모델 | 라이선스 | 요약 | 결과물 |
|---|---|---|---|
| **Wan2.2 Remix I2V 14B fp8** (HIGH/LOW) | 불명확 (Civitai) | **현재 최종.** HIGH euler cfg1 2step → LOW lcm 4step, shift 12, NAG 15, 첫·끝 프레임 동일(FLF), RIFE ×4. 512 28s / **640 46s** / 768 74s (5s 영상). id 0.92~0.96, 입 벌림·치아 변형 최소 | `OUT/wan22_exp/s1~s8` (s8_640_final = 최종 샘플) |
| Wan2.2 Remix GGUF Q3 | 불명확 | 초기 Civitai 웹 워크플로 재현. ~210s, 카툰 치아·입 벌림 심함 → fp8로 교체 | `OUT/wan22_remix_gguf` |
| Remix fp8 초기 튜닝 (teethfast, 업스케일 2x/4x) | | 41f + RIFE ×4로 시간 단축, 업스케일 비교. 방법 정리 `assets/fast_motion_interpolation.md` | `OUT/wan22_remix_fp8` |
| Remix fp8 10s + Nomos ×1.5 | | 81f, 960×1440, ~200s/영상. 표정·자세 9종 | `OUT/wan22_exp/s10_pose_expr` |
| Remix fp8 + **Qwen 편집 효과** | | 미백/교정/할리우드/누렇게/젊게/많이 젊게/늙게/화장 × 6명. `X_`=원본→편집 변화, `R_`=편집본 동작 (96개) | `OUT/wan22_exp/s11_effects` |
| **공식 Wan2.2 14B + lightx2v LoRA** (fatberg 레시피) | **Apache-2.0** | turn 동작 실사용 가능, Remix보다 id·치아 보존 약간 낮음. FB_nag15가 최선 → **상업용 대안** | `OUT/wan22_exp/s12_fatberg`, 기록 `assets/workflow/i2v_first_last_frame/implement.md` |
| 공식 Wan2.2 14B fp8 (lightx2v 4step LoRA) | Apache-2.0 | nod 동작이 거의 안 움직임, turn은 OK | `OUT/wan22_exp/s5_final` (F4), `s7_res` (H2), `OUT/wan22_i2v_a14b_core` |
| **Wan2.2 TI2V-5B + Turbo LoRA** (Wan Damme 재현) | Apache-2.0 (원본 Damme는 RentCivit) | 704×1280 5s **42s**, 해상도↑ but id·치아 보존 14B보다 낮음, FLF 미지원. NAG 유효 | `OUT/wan22_exp/s13_damme5b`, 기록 `assets/safetensors/wan_damme/implementation.md` |
| FastWan 2.2 TI2V-5B | Apache-2.0 | 클로즈업 붕괴·치아 변색 → 사용 불가 | `OUT/fastwan_*`, `OUT/fwid_*`, `s13_damme5b/D5_fast_*` |
| Wan2.2 enhanced fp8 | Civitai | step/cfg/sampler/LoRA 비교 (이전 세션) | `OUT/wan22_enhanced` |
| Wan2.1 I2V/T2V 14B | Apache-2.0 | 초기 기준선 (이전 세션) | `OUT/i2v`, `OUT/wan21_long_*` |
| LivePortrait, LTX-Video-2B | | 모델만 보유, 결과 미정리 | 모델 `img2vid/liveportrait`, `img2vid/ltx` |

공통 도구/문서
- 실험 하네스: `EXP/runner.py`(설정→워크플로), `metrics.py`(ArcFace·입 SSIM·ΔE), `cmp.py`/`strip.py`/`tile.py`(비교 영상·이미지), 결과 CSV `EXP/results/`
- 파라미터 비교 타일: `OUT/wan22_exp/tiles/` (cfg·sampler·shift·FLF·NAG·steps·해상도·모델·동작)
- GPU 끊김/전력 제한: `img2vid/wan/docs.md` / 다음 실험: `img2vid/wan/next_experiments.md`

---

## 2. editimg (이미지 편집 / txt2img)

| 모델 | 라이선스 | 요약 | 결과물 |
|---|---|---|---|
| **FLUX.2 klein-4B** (운영 스마일 디자인) | Apache-2.0 | `mydiffusers/my/design_tune_server.py`. 입 마스크 true inpaint + 치아 템플릿, 4step ~3.7s. 영상 입력(`_template.png`)이 이 결과물 | `iSmileNet/assets/images/sw_results/`, 리포트 `mydiffusers/docs/smile_tune/` |
| FLUX.2 klein-base-4B | Apache-2.0 | 50step+CFG, 가장 자연스럽지만 ~72s | `mydiffusers/docs/smile_tune/final_report.md` |
| **Qwen-Image-Edit-2511** fp8 + Lightning 4step | Apache-2.0 | 효과 8종 편집 ~10s/장. 누렇게·늙게 매우 자연스러움, 교정·미백 약함, 아동 나이 편집 identity 붕괴. **SageAttention에서 검은 이미지 → PyTorch attention 필요** | `EXP/edits/`, 비교 `OUT/wan22_exp/s11_effects/edits_<id>.jpg` |
| Krea2 realism fp8 | | t2i / 편집 (음식·인물·거리, 치아 누렇게·뻐드렁니·결손 편집) (이전 세션) | `OUT/krea` |
| majicMIX realistic v7 / v7 inpainting (SD1.5) | 생성 이미지 상업 OK | 다운로드만 완료, 실험 예정 (ADetailer 대응 Impact Pack 설치 여부 결정 필요) | 모델 `public/models/majicmix/`, 기록 `assets/img_sd/majicMix_realistic/implementation.md` |
| PixArt-XL-2-1024 | | 모델만 보유 | 모델 `public/ltx/PixArt-XL-2-1024-MS` |

### 2.1 샘플 얼굴 치아 편집 벤치 (2026-12-04, 전부 ComfyUI 워크플로)
- 입력: `mydiffusers/my/samples/faces/samples/` 27장 × whiten / align / hollywood. 스크립트 `public/img_sd/edit_bench/bench.py`(Qwen·klein), `majicmix/majic.py inpaint_samples`, 비교·속도 `edit_bench/cmp.py`
- Qwen·klein = 마스크 없는 전체 이미지 편집(1MP), majicMIX = 입 마스크 inpaint(512 크롭)
- v1 프롬프트 → `OUT/img_edit/bench/`, **gloss 프롬프트**(법랑질 광택·하이라이트·절단연 투명감·치아별 색 차이, matte/chalky 금지) → `OUT/img_edit/bench_gloss/` (`mouth_<edit>_N.jpg` 입 확대 비교, `cmp_*` 전체)
- 속도 (이미지당, 모델 로드된 상태 중앙값 / 첫 장): **Qwen 9.1s / 16s**, **klein-4B 3.2s / 7.7s**, **majicMIX inpaint 1.7s / 2.9s** (서버 execution_start~success 기준. Qwen·majic v1은 폴링 기준이라 ±0.5~1s)
- gloss 결과: Qwen은 v1의 "평평한 흰색"이 아이보리·투명감 있는 톤으로 개선(가장 자연스러움), v1에서 입술을 하얗게 칠하던 실패(sample11)도 사라짐. klein(마스크 없음)은 광택이 입술로 번져 립글로스 느낌 + 일부 과한 청백색(sample14) → 운영처럼 마스크 inpaint 필요. majicMIX는 차이 거의 없음(립스틱 입술 그대로)

- 영상: **Remix 14B 최종 설정 (640, 46s/5s)** 이 치아·identity 최고. 상업 라이선스 필요 시 **공식 14B + lightx2v + NAG15**
- 편집: 치아는 **FLUX.2 klein inpaint(운영)**, 나이·화장 등 얼굴 전체 효과는 **Qwen-Image-Edit-2511**
- 업스케일: Nomos WebPhoto ×1.5 (realesr는 밀랍 피부, UltraSharp는 비상업)
