<p align="center">
  <b>English</b> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.ko.md">한국어</a> · <a href="README.zh.md">中文</a>
</p>

<h1 align="center">MapleKMS OCR</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white">
  <img src="https://img.shields.io/badge/model-278k%20params-1d7a4a">
  <img src="https://img.shields.io/badge/OCR-99%2F99-brightgreen">
</p>

<video src="assets/demo.mp4" controls width="100%"></video>

[▶ Watch the demo](assets/demo.mp4)

**Full package:** [mapleocr.7z](mapleocr.7z) — encrypted archive with code, docs, checkpoints and the 99 GIFs.

Tiny OCR for the MapleStory KMS 5-click typing captcha, plus a full-screen
overlay and a challenge app. Reads pixels on the screen only.

![pipeline](assets/pipeline.png)

## Overlay

```bat
cd maplekmstextsolver-captcha
python challenge_app\v13.py --port 8777
:: open http://127.0.0.1:8777
python v1.py
```

- Full-screen scan, no region needed. `Chọn vùng` is only for manual selection.
- Finds the panel via the yellow `확인` button, crops the caption (320×82 app,
  918×236 quiz).
- Locks after **3 seconds** from detection, votes valid captions (> 3 chars),
  shows the top five with percentages.
- Draws the box + Hangul + Dubeolsik keys. `F4` / `Esc` hides the menu and
  drawing layer.
- Menu: `Chọn vùng · OCR lại · Quét · Vẽ` / `Auto · Tắt (F4)`.

![overlay](assets/overlay_menu.png)

CPU measurements:

| Step | Time |
|---|---|
| Detect box | **32 ms** |
| OCR per frame | **8.3 ms** |
| Model | 278,277 params · 1.13 MB |

## Trained models (experimental)

All use `FactorCTC`: small CNN + bi-GRU + 4 CTC heads (blank + 19 initial +
21 medial + 28 final), 224×48 input.

| Checkpoint | Role | Result |
|---|---|---|
| `checkpoints/quiz_screen.pt` | **used by the overlay** | 99/99 quiz, top-1 99/99 |
| `checkpoints/model.pt` | base GIF | 99/99 GIF, 5899/5899 frames |
| `checkpoints/quiz_allframes.pt` | all-frame experiment | 7/10 on a 3 s app sample |
| `checkpoints/quiz_all99.pt` | 99-GIF training | first-shot 95/99 |
| `checkpoints/quiz_hard.pt` | hard curriculum | weak live, unused |
| `checkpoints/quiz_mask_*.pt` | masked frames | frame0 92.9%, mid 0% — closed |
| `checkpoints/typing_gen_stage1.pt` | green panel | 97.25% on 400 generated |

These are experimental checkpoints; `quiz_screen.pt` is the stable one.

## Training

Five compact scripts in `mapleocr/train/`, no comments, globals renamed to
`R`/`G`, root added to `sys.path` automatically:

| File | Job |
|---|---|
| `v14.py` | base real + synthetic training |
| `v15.py` | fine-tune on 918×236 renders |
| `v16.py` | hard-frame curriculum |
| `v17.py` | masked frames (closed) |
| `v18.py` | stable hard trainer, no in-process eval |

```bat
python mapleocr\train\v14.py --mode mix
python mapleocr\train\v15.py --minutes 180
python mapleocr\train\v16.py
python mapleocr\train\v17.py
python mapleocr\train\v18.py
```

Data: 99 real GIFs (5,899 frames) plus a synthetic renderer. Augmentation:
blur, noise, affine, colour shifts, occlusion. `quiz_screen.pt` was fine-tuned
on frames rendered through the 918×236 quiz element.

`captcha_lab/generated_1000` (1000 GIFs) is a stress test, **not a game clone**.
Matching the game exactly is not realistic: its renderer, skill effects, timing
and compression are different; the corpus only matches shape, colour and rhythm.

![training](assets/training.png)

## Results

![accuracy](assets/accuracy.png)

| Test | Result |
|---|---|
| 99 original quiz GIFs | **99/99** |
| App, 2-second window | **30/30** |
| App, old 10-frame burst | 85/99 |
| Correct box (99 app frames) | **99/99** |

![latency](assets/latency.png)

## Short layout

```
v1.py                    overlay entry
v2.py                    compatibility shim
v3.py                    detection + OCR + sequence
v4.py                    caption snapping, fragment merge
mksolver/                model, data, original training
challenge_app/           99-GIF test app (v13.py)
mapleocr/train/          five compact training scripts
mapleocr/assetgif/       99 original GIFs + labels.json + SOURCE.md
mapleocr/assets/         charts + screenshots + demo video
checkpoints/             trained models
code/ (in zip)           v1..v5, mksolver/, challenge_app/, checkpoints/
```

## Images

**Source of the 99 GIFs:** `mapleocr.7z → mapleocr/assetgif/1.gif … 99.gif` + `labels.json`, from the
KMS quiz page <https://tqlinks.github.io/kms/indext.html>, downloaded
2026-12-14. Details: [`assets/SOURCE.md`](assets/SOURCE.md).

| | |
|---|---|
| ![real gifs](assets/real_gifs.png) **99 real GIFs** | ![quiz caption](assets/quiz_caption.png) **Real quiz caption** |
| ![hard caption](assets/hard_caption.png) **Hard scribble case** | ![app](assets/challenge_app.png) **Challenge app** |
| ![overlay](assets/overlay_menu.png) **Overlay menu + top-5 %** | ![generated](assets/generated_sample.png) **Generated GIF** |
| ![sim fidelity](assets/sim_fidelity.png) **Simulation fidelity** | ![sim difficulty](assets/sim_difficulty.png) **Corpus difficulty** |
| ![app distances](assets/app_distances.png) **Snap distances** | ![accuracy](assets/accuracy.png) **Accuracy** |
| ![latency](assets/latency.png) **Latency** | ![pipeline](assets/pipeline.png) **Pipeline** |

![training](assets/training.png)
**Train + fine-tune**
