<p align="center">
  <a href="README.md">English</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.ko.md">한국어</a> · <b>中文</b>
</p>

<h1 align="center">MapleKMS OCR</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white">
  <img src="https://img.shields.io/badge/model-278k%20params-1d7a4a">
  <img src="https://img.shields.io/badge/OCR-99%2F99-brightgreen">
</p>

<video src="assets/demo.mp4" controls width="100%"></video>

[▶ 观看演示视频](assets/demo.mp4)

**完整包：** [mapleocr.7z](mapleocr.7z) — 包含代码、文档、检查点和 99 个 GIF 的加密压缩包。

用于 MapleStory KMS 5 次点击输入验证码的超小 OCR，包含全屏叠加层和挑战应用。
只读取屏幕像素。

![pipeline](assets/pipeline.png)

## 叠加层

```bat
cd maplekmstextsolver-captcha
python challenge_app\v13.py --port 8777
:: 打开 http://127.0.0.1:8777
python v1.py
```

- 全屏扫描，无需选择区域。`Chọn vùng` 仅用于手动选择。
- 通过黄色 `확인` 按钮定位面板，裁剪验证码（应用 320×82，测验 918×236）。
- 检测后 **3 秒**锁定，对有效验证码（超过 3 个字符）投票，显示前 5 名及百分比。
- 绘制框 + 韩文 + 两벌式按键。`F4` / `Esc` 隐藏菜单和绘制层。
- 菜单：`Chọn vùng · OCR lại · Quét · Vẽ` / `Auto · Tắt (F4)`。

![overlay](assets/overlay_menu.png)

CPU 实测：

| 步骤 | 时间 |
|---|---|
| 检测框 | **32 ms** |
| 每帧 OCR | **8.3 ms** |
| 模型 | 278,277 参数 · 1.13 MB |

## 已训练模型（临时）

全部使用 `FactorCTC`：小型 CNN + 双向 GRU + 4 个 CTC 头
（blank + 19 初声 + 21 中声 + 28 终声），输入 224×48。

| 检查点 | 作用 | 结果 |
|---|---|---|
| `checkpoints/quiz_screen.pt` | **叠加层使用** | 99/99 测验，top-1 99/99 |
| `checkpoints/model.pt` | 基础 GIF | 99/99 GIF，5899/5899 帧 |
| `checkpoints/quiz_allframes.pt` | all-frame 实验 | 应用 3 秒样本 7/10 |
| `checkpoints/quiz_all99.pt` | 99 GIF 训练 | first-shot 95/99 |
| `checkpoints/quiz_hard.pt` | hard curriculum | 实机较弱，未使用 |
| `checkpoints/quiz_mask_*.pt` | masked frame | frame0 92.9%，mid 0% — 已关闭 |
| `checkpoints/typing_gen_stage1.pt` | 绿色面板 | 400 个生成样本 97.25% |

这些是实验性检查点，稳定版是 `quiz_screen.pt`。

## 训练

`mapleocr/train/` 中有 5 个精简脚本，无注释，全局变量改为 `R`/`G`，自动把根目录
加入 `sys.path`：

| 文件 | 任务 |
|---|---|
| `v14.py` | real + synthetic 基础训练 |
| `v15.py` | 用 918×236 渲染图 fine-tune |
| `v16.py` | hard-frame curriculum |
| `v17.py` | masked frame（已关闭） |
| `v18.py` | 稳定 hard trainer，无 in-process eval |

```bat
python mapleocr\train\v14.py --mode mix
python mapleocr\train\v15.py --minutes 180
python mapleocr\train\v16.py
python mapleocr\train\v17.py
python mapleocr\train\v18.py
```

数据：99 个真实 GIF（5,899 帧）+ synthetic renderer。增强：blur、noise、
affine、颜色变化、occlusion。`quiz_screen.pt` 是用 918×236 测验元素渲染的帧
fine-tune 的。

`captcha_lab/generated_1000`（1000 GIF）是压力测试，**不是游戏复制品**。
完全复刻游戏几乎不可能：渲染器、技能特效、时序和压缩都不同；语料只匹配形状、
颜色和节奏。

![training](assets/training.png)

## 结果

![accuracy](assets/accuracy.png)

| 测试 | 结果 |
|---|---|
| 99 个原始测验 GIF | **99/99** |
| 应用，2 秒窗口 | **30/30** |
| 应用，旧 10 帧 burst | 85/99 |
| 正确框（99 帧应用） | **99/99** |

![latency](assets/latency.png)

## 目录结构

```
v1.py                    叠加层入口
v2.py                    旧测试兼容 shim
v3.py                    检测 + OCR + sequence
v4.py                    验证码 snap，fragment merge
mksolver/                模型、数据、原始训练
challenge_app/           99 GIF 测试应用（v13.py）
mapleocr/train/          5 个精简训练脚本
mapleocr/assetgif/       99 个原始 GIF + labels.json + SOURCE.md
mapleocr/assets/         图表 + 截图 + 演示视频
checkpoints/             已训练模型
code/（zip 内）          v1..v5, mksolver/, challenge_app/, checkpoints/
```

## 图片

**99 个 GIF 来源：** `mapleocr.7z → mapleocr/assetgif/1.gif … 99.gif` + `labels.json`，来自 KMS 测验页面
<https://tqlinks.github.io/kms/indext.html>，下载于 2026-12-14。详情：
[`assets/SOURCE.md`](assets/SOURCE.md)。

| | |
|---|---|
| ![real gifs](assets/real_gifs.png) **99 个真实 GIF** | ![quiz caption](assets/quiz_caption.png) **真实测验验证码** |
| ![hard caption](assets/hard_caption.png) **困难涂鸦案例** | ![app](assets/challenge_app.png) **挑战应用** |
| ![overlay](assets/overlay_menu.png) **叠加层菜单 + top-5 %** | ![generated](assets/generated_sample.png) **生成 GIF** |
| ![sim fidelity](assets/sim_fidelity.png) **模拟保真度** | ![sim difficulty](assets/sim_difficulty.png) **语料难度** |
| ![app distances](assets/app_distances.png) **snap 距离分布** | ![accuracy](assets/accuracy.png) **准确率** |
| ![latency](assets/latency.png) **延迟** | ![pipeline](assets/pipeline.png) **流水线** |

![training](assets/training.png)
**训练 + fine-tune**
