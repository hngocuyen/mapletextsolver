<p align="center">
  <a href="README.md">English</a> · <a href="README.vi.md">Tiếng Việt</a> · <b>한국어</b> · <a href="README.zh.md">中文</a>
</p>

<h1 align="center">MapleKMS OCR</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white">
  <img src="https://img.shields.io/badge/model-278k%20params-1d7a4a">
  <img src="https://img.shields.io/badge/OCR-99%2F99-brightgreen">
</p>

<video src="assets/demo.mp4" controls width="100%"></video>

[▶ 데모 영상 보기](assets/demo.mp4)

**전체 패키지:** [mapleocr.7z](mapleocr.7z) — 코드, 문서, 체크포인트, 99 GIF가 들어 있는 암호화 압축 파일.

MapleStory KMS 5회 클릭 타이핑 캡차용 초소형 OCR, 전체 화면 오버레이,
챌린지 앱입니다. 화면 픽셀만 읽습니다.

![pipeline](assets/pipeline.png)

## 오버레이

```bat
cd maplekmstextsolver-captcha
python challenge_app\v13.py --port 8777
:: http://127.0.0.1:8777 열기
python v1.py
```

- 전체 화면 스캔, 영역 선택 불필요. `Chọn vùng`는 수동 선택용입니다.
- 노란 `확인` 버튼으로 패널을 찾고 캡션을 크롭합니다 (앱 320×82, 퀴즈 918×236).
- 감지 후 **3초** 뒤 고정하고, 유효한 캡션(3자 초과)을 투표해 상위 5개와 %를 표시합니다.
- 박스 + 한글 + 두벌식 키를 그립니다. `F4` / `Esc`로 메뉴와 그리기 레이어를 숨깁니다.
- 메뉴: `Chọn vùng · OCR lại · Quét · Vẽ` / `Auto · Tắt (F4)`.

![overlay](assets/overlay_menu.png)

CPU 측정값:

| 단계 | 시간 |
|---|---|
| 박스 감지 | **32 ms** |
| 프레임당 OCR | **8.3 ms** |
| 모델 | 278,277 params · 1.13 MB |

## 학습된 모델 (임시)

모두 `FactorCTC` 구조입니다: 작은 CNN + 양방향 GRU + 4개 CTC head
(blank + 19 initial + 21 medial + 28 final), 입력 224×48.

| 체크포인트 | 역할 | 결과 |
|---|---|---|
| `checkpoints/quiz_screen.pt` | **오버레이에서 사용** | 99/99 퀴즈, top-1 99/99 |
| `checkpoints/model.pt` | base GIF | 99/99 GIF, 5899/5899 프레임 |
| `checkpoints/quiz_allframes.pt` | all-frame 실험 | 앱 3초 샘플 7/10 |
| `checkpoints/quiz_all99.pt` | 99 GIF 학습 | first-shot 95/99 |
| `checkpoints/quiz_hard.pt` | hard curriculum | 라이브 약함, 미사용 |
| `checkpoints/quiz_mask_*.pt` | masked frame | frame0 92.9%, mid 0% — 종료 |
| `checkpoints/typing_gen_stage1.pt` | 초록 패널 | 생성 400개 중 97.25% |

실험용 체크포인트이고, 안정적인 것은 `quiz_screen.pt`입니다.

## 학습

`mapleocr/train/`에 간결한 스크립트 5개가 있습니다. 주석 없음, 전역 변수는
`R`/`G`, 루트를 `sys.path`에 자동 추가합니다:

| 파일 | 작업 |
|---|---|
| `v14.py` | real + synthetic 기본 학습 |
| `v15.py` | 918×236 렌더로 fine-tune |
| `v16.py` | hard-frame curriculum |
| `v17.py` | masked frame (종료) |
| `v18.py` | 안정적인 hard trainer, in-process eval 없음 |

```bat
python mapleocr\train\v14.py --mode mix
python mapleocr\train\v15.py --minutes 180
python mapleocr\train\v16.py
python mapleocr\train\v17.py
python mapleocr\train\v18.py
```

데이터: 실제 GIF 99개(5,899 프레임) + synthetic renderer. Augment: blur,
noise, affine, 색 변화, occlusion. `quiz_screen.pt`는 918×236 퀴즈 요소로
렌더한 프레임으로 fine-tune했습니다.

`captcha_lab/generated_1000` (1000 GIF)은 스트레스 테스트이며 **게임 복제본이
아닙니다**. 게임과 똑같이 만드는 것은 거의 불가능합니다. 렌더러, 스킬 효과,
타이밍, 압축이 다르고, 코퍼스는 모양·색·리듬만 맞춥니다.

![training](assets/training.png)

## 결과

![accuracy](assets/accuracy.png)

| 테스트 | 결과 |
|---|---|
| 원본 퀴즈 GIF 99개 | **99/99** |
| 앱, 2초 윈도우 | **30/30** |
| 앱, 이전 10-frame burst | 85/99 |
| 올바른 박스 (앱 99 프레임) | **99/99** |

![latency](assets/latency.png)

## 구조

```
v1.py                    오버레이 진입점
v2.py                    구 테스트 호환 shim
v3.py                    감지 + OCR + sequence
v4.py                    캡션 snap, fragment merge
mksolver/                모델, 데이터, 원본 학습
challenge_app/           99-GIF 테스트 앱 (v13.py)
mapleocr/train/          간결한 학습 스크립트 5개
mapleocr/assetgif/       원본 GIF 99개 + labels.json + SOURCE.md
mapleocr/assets/         차트 + 스크린샷 + 데모 영상
checkpoints/             학습된 모델
code/ (zip 안)           v1..v5, mksolver/, challenge_app/, checkpoints/
```

## 이미지

**99 GIF 출처:** `mapleocr.7z → mapleocr/assetgif/1.gif … 99.gif` + `labels.json` — KMS 퀴즈 페이지
<https://tqlinks.github.io/kms/indext.html>에서 2026-12-14에 받았습니다.
자세한 내용: [`assets/SOURCE.md`](assets/SOURCE.md).

| | |
|---|---|
| ![real gifs](assets/real_gifs.png) **실제 GIF 99개** | ![quiz caption](assets/quiz_caption.png) **실제 퀴즈 캡션** |
| ![hard caption](assets/hard_caption.png) **어려운 scribble 케이스** | ![app](assets/challenge_app.png) **챌린지 앱** |
| ![overlay](assets/overlay_menu.png) **오버레이 메뉴 + top-5 %** | ![generated](assets/generated_sample.png) **생성 GIF** |
| ![sim fidelity](assets/sim_fidelity.png) **시뮬레이션 fidelity** | ![sim difficulty](assets/sim_difficulty.png) **코퍼스 난이도** |
| ![app distances](assets/app_distances.png) **snap 거리 분포** | ![accuracy](assets/accuracy.png) **정확도** |
| ![latency](assets/latency.png) **지연 시간** | ![pipeline](assets/pipeline.png) **파이프라인** |

![training](assets/training.png)
**학습 + fine-tune**
