# MapleKMS OCR

Overlay đọc captcha gõ 5-click của MapleStory KMS, cộng với model OCR rất nhỏ
và mấy script train để tự dựng lại. Chỉ đọc pixel trên màn hình.

![pipeline](assets/pipeline.png)

---

## Tiếng Việt

### Overlay

```bat
cd maplekmstextsolver-captcha
python challenge_app13.py --port 8777
:: mo http://127.0.0.1:8777
python v1.py
```

- Quét full screen, không cần chọn vùng. `Chọn vùng` chỉ dùng khi muốn khoanh tay.
- Tìm panel bằng nút vàng `확인`, cắt đúng caption 320×82 (app) hoặc 918×236 (quiz).
- Đọc trong **2 giây**, vote các dạng chữ hợp lệ, hiện top-5 kèm %.
- Vẽ box + chữ Hàn + phím Dubeolsik. `F4` / `Esc` ẩn menu và lớp vẽ.
- Menu: `Chọn vùng · OCR lại · Quét · Vẽ` / `Auto · Tắt (F4)`.

![overlay](assets/overlay_menu.png)

Kết quả đo trên máy CPU:

| Việc | Thời gian |
|---|---|
| Detect box | **32 ms** |
| OCR 1 frame | **8.3 ms** |
| Model | 278,277 params · 1.13 MB |

### Model đã train (tạm)

Tất cả dùng chung kiến trúc `FactorCTC`: CNN nhỏ + GRU 2 chiều + 4 head CTC
(blank + 19 initial + 21 medial + 28 final), input 224×48.

| Checkpoint | Vai trò | Kết quả |
|---|---|---|
| `checkpoints/quiz_screen.pt` | **đang dùng trong overlay** | 99/99 quiz, top-1 99/99 |
| `checkpoints/model.pt` | base GIF | 99/99 GIF, 5899/5899 frame |
| `checkpoints/quiz_allframes.pt` | thử all-frame | 7/10 trên mẫu app 3 s |
| `checkpoints/quiz_all99.pt` | train trên 99 GIF | first-shot 95/99 |
| `checkpoints/quiz_hard.pt` | hard curriculum | yếu khi chạy live, không dùng |
| `checkpoints/quiz_mask_*.pt` | masked-frame | frame0 92.9%, mid 0% — đã đóng |
| `checkpoints/typing_gen_stage1.pt` | panel xanh | 97.25% trên 400 mẫu gen |

Đây là các checkpoint thử nghiệm; bản ổn định nhất là `quiz_screen.pt`.

### Train

5 file rút gọn nằm trong `mapleocr/train/`, không comment, global đổi thành
`R`/`G`, tự thêm root vào `sys.path` nên chạy được từ đâu cũng được:

| File | Việc |
|---|---|
| `v14.py` | train gốc real + synthetic |
| `v15.py` | fine-tune trên render 918×236 |
| `v16.py` | hard-frame curriculum |
| `v17.py` | masked-frame (đã đóng) |
| `v18.py` | hard trainer ổn định, không eval in-process |

```bat
python mapleocr\train\v14.py --mode mix
python mapleocr\train\v15.py --minutes 180
python mapleocr\train\v16.py
python mapleocr\train\v17.py
python mapleocr\train\v18.py
```

Dữ liệu: 99 GIF thật (5,899 frame) + synthetic renderer. Augment gồm blur,
noise, affine, đổi màu, occlusion. Bản `quiz_screen.pt` fine-tune trên frame
render qua quiz 918×236.

Corpus `captcha_lab/generated_1000` (1000 GIF) là bài stress test, **không phải
bản sao game**. Làm giống game gần như không thể: renderer, hiệu ứng kỹ năng,
timing và nén ảnh của game khác hoàn toàn; corpus chỉ bám hình dạng, màu và nhịp.

![training](assets/training.png)

### Kết quả

![accuracy](assets/accuracy.png)

| Bài test | Kết quả |
|---|---|
| 99 GIF quiz gốc | **99/99** |
| App, cửa sổ 2 giây | **30/30** |
| App, burst 10 frame cũ | 85/99 |
| Detect đúng box (99 frame app) | **99/99** |

![latency](assets/latency.png)

### Cấu trúc ngắn

```
v1.py                    overlay entry
v2.py                    shim cho test cũ
v3.py                    detect + OCR + sequence
v4.py                    snap caption, fragment-merge
mksolver/                model, data, train gốc
challenge_app/           app test 99 GIF (v13.py)
mapleocr/train/          5 script train rút gọn
mapleocr/assetgif/       99 GIF gốc + labels.json + SOURCE.md
mapleocr/assets/         chart + screenshot
checkpoints/             model đã train
code/ (trong zip)        v1..v5, mksolver/, challenge_app/, checkpoints/
```

---

## English

### Overlay

```bat
cd maplekmstextsolver-captcha
python challenge_app13.py --port 8777
:: mo http://127.0.0.1:8777
python v1.py
```

- Full-screen scan, no region needed. `Chọn vùng` is only for manual selection.
- Finds the panel via the yellow `확인` button, crops the caption (320×82 app,
  918×236 quiz).
- Reads for **2 seconds**, votes valid captions, shows the top five with
  percentages.
- Draws the box + Hangul + Dubeolsik keys. `F4` / `Esc` hides the menu and
  drawing layer.
- Menu: `Chọn vùng · OCR lại · Quét · Vẽ` / `Auto · Tắt (F4)`.

CPU measurements:

| Step | Time |
|---|---|
| Detect box | **32 ms** |
| OCR per frame | **8.3 ms** |
| Model | 278,277 params · 1.13 MB |

### Trained models (experimental)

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

### Training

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

### Results

| Test | Result |
|---|---|
| 99 original quiz GIFs | **99/99** |
| App, 2-second window | **30/30** |
| App, old 10-frame burst | 85/99 |
| Correct box (99 app frames) | **99/99** |

### Short layout

```
v1.py                    overlay entry
v2.py                    compatibility shim
v3.py                    detection + OCR + sequence
v4.py                    caption snapping, fragment merge
mksolver/                model, data, original training
challenge_app/           99-GIF test app (v13.py)
mapleocr/train/          five compact training scripts
mapleocr/assetgif/       99 original GIFs + labels.json + SOURCE.md
mapleocr/assets/         charts + screenshots
checkpoints/             trained models
code/ (in zip)           v1..v5, mksolver/, challenge_app/, checkpoints/
```

---

## Ảnh / Images

**Nguồn 99 GIF / Source of the 99 GIFs:** `assetgif/1.gif … 99.gif` + `labels.json`
— lấy từ trang quiz KMS <https://tqlinks.github.io/kms/indext.html>, tải ngày
2026-12-14. Chi tiết: [`assetgif/SOURCE.md`](assetgif/SOURCE.md).

| | |
|---|---|
| ![real gifs](assets/real_gifs.png) **99 GIF thật / real GIFs** | ![quiz caption](assets/quiz_caption.png) **Caption trên quiz thật / real quiz caption** |
| ![hard caption](assets/hard_caption.png) **Ca khó: scribble che chữ / hard scribble case** | ![app](assets/challenge_app.png) **App thử thách / challenge app** |
| ![overlay](assets/overlay_menu.png) **Menu overlay + top-5 %** | ![generated](assets/generated_sample.png) **GIF mô phỏng / generated GIF** |
| ![sim fidelity](assets/sim_fidelity.png) **Fidelity mô phỏng / simulation fidelity** | ![sim difficulty](assets/sim_difficulty.png) **Độ khó corpus / corpus difficulty** |
| ![app distances](assets/app_distances.png) **Phân bố khoảng cách sửa / snap distances** | ![accuracy](assets/accuracy.png) **Độ chính xác / accuracy** |
| ![latency](assets/latency.png) **Độ trễ / latency** | ![pipeline](assets/pipeline.png) **Pipeline** |

![training](assets/training.png)
**Train + fine-tune**
