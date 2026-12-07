# majicMIX realistic v7 (SD1.5) — 실험 준비

출처: `info.txt` (Civitai 43331)

## 권장 설정 (모델 제작자)
| 항목 | 값 |
|---|---|
| 샘플러 | Euler a / Euler / restart |
| 스텝 | 20~40 |
| CLIP skip | 2 (ComfyUI: `CLIPSetLastLayer` -2) |
| Hires fix | 업스케일러 ESRGAN 4x / 4x-UltraSharp / 8x_NMKD-Superscale, ×2 이상, 15 step 이상, denoise 0.05~0.5 |
| 얼굴 보정 | ADetailer (ComfyUI에서는 Impact Pack `FaceDetailer`) |
| CFG | Dynamic Thresholding 사용 시 1~20 |

라이선스(Civitai): `allowCommercialUse: Image, RentCivit, Rent` → **생성 이미지 상업 사용 가능**, 모델 판매·재배포는 불가

## 다운로드 (`/data1/jooyonglee/public/models/majicmix/` → `models/checkpoints/` 심볼릭 링크)
| 파일 | 크기 | 용도 | 상태 |
|---|---|---|---|
| majicmix7.safetensors | 2.1GB | v7 txt2img/img2img | 다운로드 중 |
| majicmix7_inpainting.safetensors | 2.1GB | v7 inpainting (입 영역 마스크 편집용) | 다운로드 중 |

체크포인트에 CLIP·VAE 포함 → 추가 파일 불필요.

## 보유 중인 업스케일러 (`models/upscale_models/`)
| 파일 | 비고 |
|---|---|
| 4x-UltraSharp.pth | 권장 업스케일러지만 **CC BY-NC-SA (비상업)** |
| 4xNomosWebPhoto_RealPLKSR | CC-BY-4.0, 영상 실험에서 가장 자연스러웠음 |
| realesr-general-x4v3 | BSD |

## 미설치 (결정 필요)
- **ADetailer 대응**: ComfyUI-Impact-Pack + Impact-Subpack(커스텀 노드 설치) + `face_yolov8m.pt` 얼굴 검출 모델
- Dynamic Thresholding: `sd-dynamic-thresholding` ComfyUI 노드
- 8x_NMKD-Superscale 업스케일러

## 실험 계획 (안)
1. 스마일 이미지(`sw_results/*_template.png`)를 img2img / 입 영역 inpaint로 편집 → FLUX.2 klein·Qwen Edit와 치아 품질·identity·속도 비교
2. Hires fix(×2, denoise 0.2~0.35)로 사진 디테일 보강 → Wan 영상 입력 화질 개선 효과 확인

---

## 실험 (2026-12-04) — 전부 ComfyUI 워크플로 (API :8199)
스크립트: `/data1/jooyonglee/public/img_sd/majicmix/majic.py` (`python majic.py t2i inpaint refine`)
- 파이썬은 입 마스크 PNG 생성(insightface 106pt 입 윤곽 + 확장/블러)만 담당, 크롭·스케일·inpaint·합성·hires는 ComfyUI 노드
- 공통: CheckpointLoaderSimple → CLIPSetLastLayer(-2, clip skip 2) → KSampler euler_ancestral / karras, cfg 7, 30 step
- Hires fix: 4xNomosWebPhoto 업스케일 → ImageScale → VAEEncode → KSampler(20 step, cfg 6, denoise) → VAEDecode
- Impact Pack(ADetailer) 미설치 — 기본 노드만 사용

| 실험 | 그래프 | 수량 | 시간 |
|---|---|---|---|
| t2i | EmptyLatent 512×768 → KSampler → hires ×2 (1024×1536, denoise 0.35) | 인물 4종 × seed 2 | ~7s/장 (hires 포함) |
| inpaint | LoadImage + LoadImageMask → ImageCrop/CropMask(입 주변 정사각) → 512 스케일 → `majicmix7_inpainting` + InpaintModelConditioning → 원래 크기 → ImageCompositeMasked | 원본(`_notemplate`) 6명 × whiten/hollywood | ~2s/장 |
| refine | klein 결과(`_template`) → hires ×1.5, denoise 0.2 / 0.3 | 6명 × 2 | ~9~11s/장 |

결과물: `output/img_sd/majicmix/{t2i,inpaint,refine}/`, 비교 `output/img_sd/majicmix/{t2i,inpaint,refine}_overview.jpg`

### 결과
- **t2i**: 사진 품질은 높음(피부·조명 자연스러움). 단 **동양인 얼굴로 강하게 편향** ("european man"도 동양인 느낌), 미소가 작아 치아 노출 적음. hires ×2는 디테일 소폭 개선
- **inpaint (치아 편집)**: **운영 klein보다 확실히 열세**
  - 입술이 빨갛고 번들거리게 바뀜(립스틱 느낌), 치아가 작아지거나 입이 닫힘 (2323·wa는 치아가 거의 사라짐)
  - 미백 효과는 있으나 치아 형태·배열 디테일 부족 (SD1.5 512 해상도 한계)
- **refine (디테일 보강)**: denoise 0.2는 피부 결 소폭 보강, **0.3은 피부를 매끈하게 지우고 identity 변화** (ver 주름 사라짐, egzon 눈 색 파랑→갈색)
  → identity가 중요한 우리 용도에는 0.2 이하만 가능, 이득 작음

### 결론
- 치아 편집: **klein inpaint(운영) 유지**, majicMIX inpaint는 대체 불가
- 활용 가능성: 데모/학습용 **가상 인물 t2i**(동양인 인물 위주) 정도
- 추가로 해볼 것(선택): Impact Pack FaceDetailer, inpaint denoise 0.5~0.7(원본 치아 구조 유지), 768 크롭

## 샘플 얼굴 벤치 + gloss 프롬프트 (2026-12-04)
- `python majic.py inpaint_samples` (27장 중 sample17 얼굴 미검출 → 78장)
- gloss: positive에 `glossy natural enamel, healthy wet shine, soft specular highlights on each tooth, slightly translucent tooth edges, clearly defined individual teeth`, negative에 `matte teeth, chalky teeth, flat white teeth, plastic teeth`
- 속도 1.7s/장 (서버 실행시간 기준, 첫 장 2.9s)
- 결과: v1과 거의 차이 없음. 치아 광택보다 입술 번들거림이 여전히 두드러짐 → SD1.5 inpaint로는 광택 제어 어려움
- 출력 `output/img_edit/bench_gloss/majic/`, 비교 `output/img_edit/bench_gloss/mouth_*.jpg`
