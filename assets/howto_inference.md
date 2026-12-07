# 추론 테스트 방법 (ComfyUI 서버 + API 클라이언트)

구조: **ComfyUI 서버 1개(:8199)를 띄워 두고, 파이썬 클라이언트가 워크플로(API 포맷 JSON)를 HTTP로 보내고 결과를 받는다.**
UI(브라우저)는 확인용으로만 쓰고, 실험은 전부 스크립트로 돌린다.

```
[클라이언트 스크립트]                          [ComfyUI 서버 :8199]
runner.py / edit.py / majic.py
  설정(dict/JSON) → 워크플로 JSON 생성
  POST /prompt {"prompt": wf}  ───────────▶  큐에 넣고 순서대로 실행 (GPU)
  GET  /history/<prompt_id> 폴링  ◀───────── 끝나면 출력 파일 정보 / 에러 반환
  CSV 기록 (시간, VRAM, 상태, 파일)              output/<prefix>... 에 영상·이미지 저장
```

---

## 1. 서버 띄우기

```bash
bash /data1/jooyonglee/public/img2vid/wan/_monitor/start_comfy.sh --disable-pinned-memory --disable-cuda-malloc
# 내부: python main.py --port 8199 --use-sage-attention <추가 옵션>
#  로그: /data1/jooyonglee/public/img2vid/wan/_monitor/logs/comfy_<날짜>.log
curl -s localhost:8199/system_stats      # 떠 있는지 확인
```

| 옵션 | 이유 |
|---|---|
| `--use-sage-attention` | Wan 영상 속도 (SageAttention 1) |
| `--disable-pinned-memory --disable-cuda-malloc` | GPU 끊김 대응으로 넣은 옵션 (효과는 없었음, 유지 중) |

주의
- **Qwen-Image 계열은 SageAttention에서 검은 이미지(NaN)** → 워크플로에 `ModelAttentionBackend(pytorch attention)` 노드 추가 (edit.py 참고)
- 서버 재시작 없이 모델 파일을 `models/<종류>/`에 링크하면 바로 인식됨

### 사전 조건: GPU 전력 제한 (호스트에서, 재부팅마다)
```bash
sudo nvidia-smi -pm 1 && sudo nvidia-smi -pl 350 && sudo nvidia-smi -lgc 210,2400
```
이유·영향은 `/data1/jooyonglee/public/img2vid/wan/docs.md`.
GPU 상태 기록(선택): `nohup bash /data1/jooyonglee/public/img2vid/wan/_monitor/gpu_monitor.sh &`

---

## 2. 클라이언트 (요청 보내기)

### 2.1 최소 예제
```python
import json, time, urllib.request
U = "http://127.0.0.1:8199"
def post(p, d):
    r = urllib.request.Request(U + p, json.dumps(d).encode(), {"Content-Type": "application/json"})
    return json.load(urllib.request.urlopen(r))

wf = json.load(open("my_workflow_api.json"))           # API 포맷 워크플로
wf["6"]["inputs"]["text"] = "A person smiles..."        # 노드 id로 값 변경
pid = post("/prompt", {"prompt": wf})["prompt_id"]
while True:
    h = json.load(urllib.request.urlopen(f"{U}/history/{pid}"))
    if pid in h: break
    time.sleep(2)
print(h[pid]["status"], h[pid]["outputs"])              # 에러: status.messages 의 "execution_error"
```

- **API 포맷 JSON 얻기**: UI에서 워크플로 열기 → 메뉴 *Export (API)*. (UI 저장 포맷 `nodes/links`와 다름)
- 입력 이미지는 `ComfyUI/input/` 아래에 복사하고 `LoadImage`의 `image`에 상대 경로를 넣는다
- 노드 입력 이름 확인: `curl -s localhost:8199/object_info/<노드이름>`
- 큐 확인: `curl -s localhost:8199/queue` (running / pending)

### 2.2 실험 하네스 (실제 사용)
위치: `/data1/jooyonglee/public/img2vid/wan/exp/`

| 파일 | 역할 |
|---|---|
| `runner.py` | **영상(Wan)**. 설정 dict → 워크플로 생성(`build`, 5B는 `build5b`) → 실행 → `results/<stage>.csv`. 이미 `ok`인 run은 건너뜀(재개 가능). `PAUSE` 파일이 있으면 다음 run 전에 대기 |
| `cfg/*.json` | 실험 설정 `{"stage": "...", "runs": [{name, img, motion/prompt, w, h, length, shift, nag, ...}]}` — `runner.py`의 `DEF`가 기본값 |
| `queue.sh` | 서버·모니터 자동 기동 후 여러 cfg를 순서대로 실행 + 끝나면 `metrics.py` |
| `edit.py` | **이미지 편집(Qwen-Image-Edit-2511)** 6명 × 효과 8종 → `exp/edits/` |
| `metrics.py` | 영상 지표 (ArcFace identity, 입 벌림, 입 SSIM/ΔE, 선명도, 움직임) → `results/<stage>_metrics.csv` |
| `strip.py` / `cmp.py` / `tile.py` / `grid.py` | 프레임 스트립, 정렬 비교 영상, 파라미터 타일, 편집 그리드 |

이미지(SD1.5): `/data1/jooyonglee/public/img_sd/majicmix/majic.py` (`python majic.py t2i inpaint refine`)

### 2.3 실행 예
```bash
cd /data1/jooyonglee/public/img2vid/wan/exp
nohup bash queue.sh cfg/s12.json > /dev/null 2>&1 &     # 백그라운드 실행
tail -f results/s12.log                                  # 진행 (이름, 초, 피크 VRAM, 상태)
cat results/s12_metrics.txt                              # 끝난 뒤 지표
touch PAUSE / rm PAUSE                                   # run 사이 일시정지 / 재개
```
새 실험: `cfg/mk_s*.py`처럼 runs 리스트를 만들어 `cfg/sNN.json`으로 저장 → `queue.sh cfg/sNN.json`

---

## 3. 측정 규칙 (공정 비교용)
- **시간** = `/prompt` 요청 ~ `/history` 완료 (모델 로딩·인코딩 포함, 큐 대기 없음)
- ComfyUI는 **직전 프롬프트 결과를 캐시** → 같은 입력이면 재계산 안 함
  - 이미지 노드: runner가 run마다 입력 이미지를 고유 파일명(`input/exp/<img>_<name>.png`)으로 복사해 캐시 무효화
  - 텍스트 인코딩: 프롬프트가 직전과 같으면 캐시 사용(서비스와 동일 조건), 바뀌면 CPU 인코딩 ~14s 추가
- 지표는 보간 전 raw 영상(`<stage>/raw/`) 기준, 첫 프레임 = 기준
- 지표 계산(insightface)은 생성과 동시에 돌리지 않는다 (시간 왜곡)
- 영상당 피크 VRAM은 runner가 nvidia-smi로 0.5s 폴링

## 4. 결과 위치
- 영상/이미지: `ComfyUI/output/wan22_exp/<stage>/` (raw 16/24fps는 `raw/`), 이미지 실험 `output/img_sd/...`
- CSV·로그: `exp/results/`
- 실험 목록·요약: `assets/experiment_list.md`, 모델별 상세: 각 `assets/**/implementation.md`

## 5. 문제 해결
| 증상 | 조치 |
|---|---|
| `CUDA error: unspecified launch failure`, nvidia-smi `No devices` | GPU 버스 이탈 → PC 전원 껐다 켜기 → 전력 제한 재적용 → `queue.sh` 재실행(완료분 건너뜀) |
| 결과가 검은 이미지 | SageAttention + Qwen-Image → `ModelAttentionBackend` pytorch |
| 근접 얼굴에서 지표 0 / 검출 실패 | 검출 전 이미지 패딩 (metrics.py, majic.py 반영됨) |
| `pkill -f`가 자기 셸까지 종료 | 패턴을 `"python runner[.]py"`처럼 정규식으로 |
