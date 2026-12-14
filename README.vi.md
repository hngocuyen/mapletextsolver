<p align="center">
  <a href="README.md">English</a> · <b>Tiếng Việt</b> · <a href="README.ko.md">한국어</a> · <a href="README.zh.md">中文</a>
</p>

<h1 align="center">MapleKMS OCR</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white">
  <img src="https://img.shields.io/badge/model-278k%20params-1d7a4a">
  <img src="https://img.shields.io/badge/OCR-99%2F99-brightgreen">
</p>

<video src="assets/demo.mp4" controls width="100%"></video>

[▶ Xem video demo](assets/demo.mp4)

**Bản đầy đủ:** [mapleocr.7z](mapleocr.7z) — file nén mã hóa gồm code, tài liệu, checkpoint và 99 GIF.

Overlay đọc captcha gõ 5-click của MapleStory KMS, cộng với model OCR rất nhỏ
và mấy script train để tự dựng lại. Chỉ đọc pixel trên màn hình.

![pipeline](assets/pipeline.png)

## Overlay

```bat
cd maplekmstextsolver-captcha
python challenge_app\v13.py --port 8777
:: mở http://127.0.0.1:8777
python v1.py
```

- Quét full screen, không cần chọn vùng. `Chọn vùng` chỉ dùng khi muốn khoanh tay.
- Tìm panel bằng nút vàng `확인`, cắt đúng caption 320×82 (app) hoặc 918×236 (quiz).
- Chốt sau **3 giây** từ lúc detect, vote các caption hợp lệ (> 3 ký tự), hiện
  top-5 kèm %.
- Vẽ box + chữ Hàn + phím Dubeolsik. `F4` / `Esc` ẩn menu và lớp vẽ.
- Menu: `Chọn vùng · OCR lại · Quét · Vẽ` / `Auto · Tắt (F4)`.

![overlay](assets/overlay_menu.png)

Kết quả đo trên máy CPU:

| Việc | Thời gian |
|---|---|
| Detect box | **32 ms** |
| OCR 1 frame | **8.3 ms** |
| Model | 278,277 params · 1.13 MB |

## Model đã train (tạm)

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

## Train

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

## Kết quả

![accuracy](assets/accuracy.png)

| Bài test | Kết quả |
|---|---|
| 99 GIF quiz gốc | **99/99** |
| App, cửa sổ 2 giây | **30/30** |
| App, burst 10 frame cũ | 85/99 |
| Detect đúng box (99 frame app) | **99/99** |

![latency](assets/latency.png)

## Cấu trúc ngắn

```
v1.py                    overlay entry
v2.py                    shim cho test cũ
v3.py                    detect + OCR + sequence
v4.py                    snap caption, fragment-merge
mksolver/                model, data, train gốc
challenge_app/           app test 99 GIF (v13.py)
mapleocr/train/          5 script train rút gọn
mapleocr/assetgif/       99 GIF gốc + labels.json + SOURCE.md
mapleocr/assets/         chart + screenshot + video demo
checkpoints/             model đã train
code/ (trong zip)        v1..v5, mksolver/, challenge_app/, checkpoints/
```

## Ảnh

**Nguồn 99 GIF:** `mapleocr.7z → mapleocr/assetgif/1.gif … 99.gif` + `labels.json` — lấy từ trang quiz
KMS <https://tqlinks.github.io/kms/indext.html>, tải ngày 2026-12-14. Chi tiết:
[`assets/SOURCE.md`](assets/SOURCE.md).

| | |
|---|---|
| ![real gifs](assets/real_gifs.png) **99 GIF thật** | ![quiz caption](assets/quiz_caption.png) **Caption trên quiz thật** |
| ![hard caption](assets/hard_caption.png) **Ca khó: scribble che chữ** | ![app](assets/challenge_app.png) **App thử thách** |
| ![overlay](assets/overlay_menu.png) **Menu overlay + top-5 %** | ![generated](assets/generated_sample.png) **GIF mô phỏng** |
| ![sim fidelity](assets/sim_fidelity.png) **Fidelity mô phỏng** | ![sim difficulty](assets/sim_difficulty.png) **Độ khó corpus** |
| ![app distances](assets/app_distances.png) **Phân bố khoảng cách sửa** | ![accuracy](assets/accuracy.png) **Độ chính xác** |
| ![latency](assets/latency.png) **Độ trễ** | ![pipeline](assets/pipeline.png) **Pipeline** |

![training](assets/training.png)
**Train + fine-tune**
