# 빠른 동작 프롬프트 + 저프레임 생성 + 프레임 보간 (영상 생성 시간 단축)

Wan2.2 Remix I2V 14B, 5초 영상(161프레임, 32fps) 기준. 실험 기간 2026-12-01 ~ 12-02.

## 핵심 원리
- Wan은 **16fps 기준**으로 동작을 만든다. 41프레임을 생성하면 약 2.5초 분량의 동작만 담긴다.
- RIFE 보간은 프레임 사이를 채울 뿐 **동작 길이를 늘리지 않는다**.
- 따라서 세 가지가 한 세트다.
  1. **빠른 동작 프롬프트**: 41프레임 안에 5초 분량의 동작을 2배 빠르게 담는다.
  2. **41프레임 생성**: 샘플링 시간이 81프레임의 절반 이하가 된다.
  3. **RIFE ×4**: 41 + 40×3 = 161프레임을 32fps로 재생해 5초를 만든다. 실제 생성 프레임은 4장 중 1장이다.

| 조합 | 결과 |
|---|---|
| 41f + 일반 프롬프트 + ×4 | 5초, **0.5배속 슬로우** (`08_lowframe/41f_rifex4_*`) |
| 41f + 빠른 프롬프트 + ×2 | 2.5초 실제 속도 (빨리감기 느낌) |
| **41f + 빠른 프롬프트 + ×4** | **5초, 보통 속도처럼 보임** (`12_fast41_retime_5s`, `wan22_remix_fp8/13_*`) |
| 81f + 일반 프롬프트 + ×2 | 5초 기준선, 생성 시간 2배 |

## 그래프 (ComfyUI 코어 노드만)
```
... WanImageToVideo(length=41) → KSamplerAdvanced HIGH/LOW → VAEDecode
  → FrameInterpolationModelLoader(rife_v4.25.safetensors)
  → FrameInterpolate(multiplier=4)       # GPU 1~2초 (81f×2 기준 약 70 frame/s)
  → CreateVideo(fps=32) → SaveVideo
```
- 업스케일이 필요하면 **보간 전 41장에만** 적용한다. 161장 전체보다 4배 적게 처리하므로 2배 업스케일 비용이 +15초다(realesr 기준).
- RIFE v4.25는 MIT 라이선스다. 코어 `FrameInterpolate` 노드는 RIFE와 FILM만 지원한다.
- 이미 ×2 보간된 영상을 한 번 더 ×2 하는 것보다 ×4를 한 번에 하는 편이 낫다.

## 프롬프트
빠른 동작 (09_fastmotion_sage): 크게 웃는 동작이 들어가 치아가 깨짐
```
A person quickly turns the head to the side and then quickly back to face the camera, smiling widely, energetic fast motion.
... Real-time speed, lively natural motion, photorealistic, the face and identity stay exactly the same.
```
치아 유지 + 빠른 동작 (wan22_remix_fp8/13_teethfast_41f_x4_5s)
```
A person quickly turns the head slightly to the left and then back to face the camera.
The person keeps the same natural smile showing the upper teeth the whole time, the mouth does not open wider,
lips and teeth stay clearly visible and sharp. The teeth look exactly the same as in the first image:
natural enamel color, realistic individual teeth, unchanged shape and alignment.
Quick, lively, real-time speed motion, photorealistic, the face and identity stay exactly the same.
```
negative 추가: `open mouth, mouth wide open, laughing, tongue, missing teeth, fangs, sharp teeth, gaps between teeth, motion blur, cartoon teeth`

## 결과 (dule_2 샘플)
### 속도
| 구성 | 시간 (5초 영상) |
|---|---|
| 처음 웹 워크플로 (GGUF Q3, 81f, 샤픈 + UltraSharp) | 207~219s |
| GGUF, 81f + ×2 | 약 140s (Sage 적용 시 117~120s) |
| GGUF, 41f + ×4 | 63s (Sage 적용 시 57s) |
| **Remix fp8 (`fp8_e4m3fn_fast`) + Sage, 41f + ×4** | **42s** (첫 실행 52s), 최대 VRAM 약 24GB |
| 위 구성 + realesr ×2 업스케일 (41장만) | 57s, 1024×1536 |

방법별 단축 효과는 대략 다음과 같다(실험마다 조건이 조금씩 달라 근삿값이다). 41프레임 생성이 가장 크고(샘플링 절반 이하), 후처리 제거가 약 60s, fp8 연산이 약 26%, SageAttention 1.0.6이 10~15%다.

### 동작과 치아
| 영상 | 얼굴 유사도 평균 / 최소 | 비고 |
|---|---|---|
| 81f 일반 (expr / turn) | 0.92 / 0.88, 0.87 / 0.74 | 고개 이동 23~28 px/s |
| 09 빠른 동작 41f (laugh/nod/quickturn) | 0.84~0.87 / 0.71~0.74 | 이동 133~182 px/s (3~7배). **입을 크게 벌리며 치아가 송곳니처럼 변하거나 빠져 보임**. quickturn은 모션 블러 |
| 09 빠른 동작 81f | 0.81~0.86 / 0.60~0.66 | 얼굴 유지가 더 나쁨 |
| 13 치아 유지 turn (fp8) | 0.89 / 0.75 | **가장 좋음**. 미소와 치아 유지, 돌아가는 순간에 약간 흐려짐 |
| 13 tilt / lean | 0.91 / 0.82, 0.88 / 0.79 | 중간에 입을 크게 벌림 |
| 13 nod | 0.87 / 0.66 | 가장 나쁨. 입을 다물어 치아가 사라짐 |

- 저프레임 + 보간의 단점: 입이 열리고 닫히는 순간 보간 프레임에서 치아 경계가 뭉개진다. 21f + ×8은 GPU 다운으로 미실험이며 더 나쁠 것으로 예상한다.
- "입을 더 벌리지 않는다" 지시는 잘 지켜지지 않는다. 이후 **NAG 15 + 첫·끝 프레임 동일(FLF)** 로 억제했고, 이것이 최종 설정이 되었다(`experiment_list.md`: 640 46s/5s).

## 결과물 위치 (`output/`)
| 폴더 | 내용 |
|---|---|
| `wan22_remix_gguf/08_lowframe/` | 41f + ×4 슬로우 / `realtime_41f_*` (×2 상당 2.5초) |
| `wan22_remix_gguf/09_fastmotion_sage/` | 빠른 동작 3종 × 41f/81f, RIFE ×2 |
| `wan22_remix_gguf/12_fast41_retime_5s/` | 09의 41f 영상을 추가 ×2 → 5초 (CPU 재보간) |
| `wan22_remix_fp8/13_teethfast_41f_x4_5s/` | fp8 + 치아 유지 빠른 동작 4종, 41f + ×4 |
| `wan22_remix_fp8/14_*`, `16_*` | 13 + 업스케일 2x / 4x |
