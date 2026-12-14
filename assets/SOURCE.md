# Nguồn 99 GIF / Source of the 99 GIFs

## Tiếng Việt

- **File**: `1.gif` … `99.gif` (đủ 99 ảnh), kèm `labels.json` là caption tiếng Hàn
  tương ứng của từng ảnh.
- **Nguồn gốc**: bộ 99 GIF của captcha gõ 5-click (lie detector) trên trang quiz
  KMS: <https://tqlinks.github.io/kms/indext.html>. Đã tải về ngày 2026-12-14
  và lưu trong `assets/gifs/` của project; thư mục `assetgif/` là bản sao để
  đóng gói tài liệu.
- **Mục đích**: ground truth cho OCR, đánh giá model và test app thử thách.
  Không dùng để phát tán lại.
- **Bản quyền**: hình ảnh/captcha thuộc MapleStory (Nexon). Các file này chỉ
  được giữ cục bộ cho mục đích nghiên cứu/kiểm thử.

## English

- **Files**: `1.gif` … `99.gif` (all 99), plus `labels.json` with the Korean
  caption for each image.
- **Source**: the 99-GIF set of the KMS 5-click typing captcha (lie detector)
  from the quiz page <https://tqlinks.github.io/kms/indext.html>. Downloaded on
  2026-12-14 and stored in the project's `assets/gifs/`; `assetgif/` is the
  documentation copy.
- **Purpose**: ground truth for OCR training/evaluation and for the challenge
  app. Not for redistribution.
- **Copyright**: the captcha images belong to MapleStory (Nexon). These files
  are kept locally for research and testing only.

## Bản trong file nén / Archive copy

Các GIF trong `mapleocr.zip` được nén nhẹ (160 px, 5 fps, 64 màu) để file nén
dưới 25 MB. Bản gốc đầy đủ nằm ở `assets/gifs/` của project.

The GIFs inside `mapleocr.zip` are re-encoded lighter (160 px, 5 fps, 64
colours) to keep the archive under 25 MB. The full-quality originals live in
the project's `assets/gifs/`.
