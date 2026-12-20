# Whisper 英文原生引擎（whisper.cpp）说明

> 0.0.31 起，英文 Whisper 已从 Python + faster-whisper 改为原生 **whisper.cpp 1.9.6**，
> 软件包内不再需要 Python 运行时。使用完整精度 `ggml-large-v3-turbo.bin`，精度优先。
>
> 0.0.32 增加 **Whisper CUDA（CUDA 12.4）** 引擎选项，并把软件 `docs/` 下的 Markdown
> 接入主界面 **帮助 → 软件文档** 阅读器。

## 一、原始 STT 文件夹分析

`!!!!!zStt-large-v3-turbo-CPU_20260502aaa` 是一个基于 faster-whisper 的本地 STT Web 应用：

- `Start.bat` → `py310b18\python start.py`；
- `start.py` 使用 Flask + gevent，调用 `faster_whisper.WhisperModel.transcribe()`；
- 模型 `mobiuslabsgmbh/faster-whisper-large-v3-turbo`（CTranslate2/`WhisperSpec`）；
- 0.0.30 曾把该 Python 引擎和裁剪后的运行时打入 RiXtSub，但仍有 442MB 便携 Python；
- 0.0.31 按“精度优先、替换引擎”的要求，改用原生 whisper.cpp，删除 Python 运行时与 CTranslate2 模型。

原 STT 文件夹的 Flask 网页、`static`、示例音视频均不进入发行包，也不再需要原始文件夹。

## 二、原生运行方式

```text
resources/asr/whisper/
  bin/whisper-cli.exe + whisper.dll + ggml.dll + ggml-base.dll + ggml-cpu-*.dll   CPU x64
  cuda/whisper-cli.exe + ggml-cuda.dll + cuBLAS / CUDA Runtime / NVRTC DLLs       CUDA 12.4
  models/ggml-large-v3-turbo.bin       完整精度 GGML 模型（1,624,555,275 字节）
  models/ggml-silero-v6.2.0.bin        Silero VAD GGML 模型
  LICENSE                              whisper.cpp MIT 许可
  THIRD_PARTY_NOTICES.txt
```

`resources/docs/` 存放帮助菜单的 Markdown 文档（构建时从仓库 `docs/` 复制）。

调用方式由 render-service / 校正核心通过 Node `spawn` 执行：

```text
whisper-cli.exe -m ggml-large-v3-turbo.bin -f 16k.wav -l en -t 8
  -bs 5 -bo 5 --vad -vm ggml-silero-v6.2.0.bin -pp -osrt -of <输出基名>
```

- CPU 版用 `bin/`，CUDA 版用 `cuda/`；都不需要 Python；
- 输出 `<输出基名>.srt`，Node 侧读取该 SRT；
- `--vad` 使用随包 Silero VAD；
- `-pp` 的进度行 `whisper_print_progress_callback: progress = N%` 用于进度显示；
- 默认参数为 `language=en`、`beam_size=5`、`best_of=5`、`temperature=0`，完整 f16 模型。

## 三、软件接入

- **默认引擎**：`asrEngine=whisper`，英文识别默认走原生 whisper.cpp。
- **主 ASR 窗口**：显示「Whisper 英文 / Whisper CUDA / FunASR 多语言」切换按钮；
  选 Whisper 英文时固定 CPU，选 Whisper CUDA 时使用 NVIDIA 显卡；两者都禁用后端按钮和
  VAD 分段滑块。进度显示「Whisper · CPU / Whisper · CUDA」，结果统计显示 CPU / CUDA 识别。
- **ASR 校正窗口**：新增「识别引擎」下拉，默认 Whisper CPU，可选 Whisper CUDA 或 FunASR；
  选 Whisper 时后端和 VAD 分段长度自动禁用；识别阶段回传原生 CLI 进度。
- **FunASR 保留**：选择 FunASR 时仍使用 SenseVoice 原生引擎和 30 秒 VAD 分段优化。
- **接口**：`/api/v1/asr` 支持 `engine=whisper|whisper-cuda|sensevoice`；`stats.engine` 标识实际引擎；
  `/api/v1/asr/config` 检查 Whisper CPU/CUDA 的 whisper-cli、GGML 模型和 VAD 模型是否齐全。
- **资源路径**：`main.mjs` 通过 `RIXT_WHISPER_EXE / RIXT_WHISPER_CUDA_EXE / RIXT_WHISPER_MODEL / RIXT_WHISPER_VAD`
  传给 render-service；校正核心通过 `resolveTools()` 自动找到同一份资源。
- **帮助 → 软件文档**：主界面帮助菜单打开 `/docs.html`，从 `resources/docs/manifest.json`
  读取 `.md` 列表，在独立文档窗口中渲染阅读；不联网，不依赖 Python。

## 四、验证记录

### 模型文件

- 大小：1,624,555,275 字节；
- 官方 LFS SHA-256：`1fc70f774d38eb169993ac391eea357ef47c88757ef72ee5943879b7e8e2bc69`；
- 实际 SHA-256 一致，文件头为 GGML；
- `ggml-large-v3-turbo.bin` 为完整精度模型，不是 for-tests 小模型，也不是 CTranslate2 `model.bin`。

### 功能与精度

- 11 秒 JFK 样本：CPU x64 `whisper-cli.exe` 正确识别，耗时约 24.7 秒（加载模型约 3.5 秒）；
  CUDA 12.4 版也能识别，耗时约 23.9 秒。
- 57 秒 002 Politics 样本（完整模型 + VAD + CPU）：
  - 8 个 SRT 段；
  - `correctSrt(EPUB)` 统计 `asr_accuracy = 98.39%`；
  - 总耗时约 51.3 秒（含约 3.5 秒模型加载）。
- 0.0.30 Python faster-whisper 对同一 002 样本为 37.5 秒、98.39%；原生版保持相同准确率，
  但纯 CPU 速度更慢。按当前“精度优先”的要求，速度慢是可接受的代价。
- 原生完整模型在 003 Business / 090 Obituary 上的实测：

| 样本 | 0.0.30 Python faster-whisper | 0.0.31 原生 whisper.cpp | 原生段数 | 原生耗时 |
|---|---:|---:|---:|---:|
| 002 Politics | 98.39% | 98.39% | 8 | 约 51.3s |
| 003 Business | 99.43% | 98.33% | 12 | 约 72.9s |
| 090 Obituary | 92.31% | 92.31% | 10 | 约 69.7s |

  - 原生版在 002/090 与 Python 版持平，003 低约 1.1 个百分点；这是 whisper.cpp 与
    faster-whisper 解码/实现差异导致，需要知悉这一差异。
  - 0.0.31 包内不保留 Python 回退；如后续需要 003 的 Python 准确率，需要另行提供兼容的原生实现
    或重新评估是否保留 Python 引擎。

### 0.0.32 打包版 CUDA 实测

- 57 秒 002 Politics 样本，主 ASR 窗口选择 **Whisper CUDA**：
  - 8 个 SRT 段、68 条字幕；
  - `CUDA 识别` 耗时约 **11.1 秒**（本机 GTX 1050 Ti）；
  - 同一包、同一模型改用 CPU 通过渲染服务识别同一音频，耗时约 **47.1 秒**；CUDA 约快 4 倍。
- 校正窗口选择 **Whisper CUDA**：
  - raw SRT 8 段；
  - `asr_accuracy = 98.39%`；
  - 约 **11 秒**完成。
- FunASR 回退仍正常：`engine=sensevoice`、Vulkan、3 个 VAD 段、约 3 秒。
- 帮助 → 软件文档：独立文档窗口列出 `resources/docs` 下的 7 个 Markdown 文档，
  表格、代码块、标题均可渲染；文档窗口可正常打开和关闭。

## 五、打包与独立性

- 0.0.31 发行包不再包含 `resources/asr/whisper/python`、`run_whisper.py`、
  `faster-whisper`、CTranslate2 和 CTranslate2 模型。
- 0.0.32 保留原生 whisper.cpp CPU 引擎，并增加 `cuda/` 下的 CUDA 12.4 引擎（完整 CUDA 运行时 DLL）；
  两个引擎共用完整 GGML 模型和 Silero VAD 模型。CUDA 引擎需要 NVIDIA 驱动。
- `resources/docs/` 下放置帮助菜单可阅读的 Markdown 文档；主界面 **帮助 → 软件文档** 打开阅读器。
- 已在原始 STT 文件夹不存在、包内也没有 Python 的状态下用 0.0.32 发行包复测：
  - 主 ASR 窗口可选 Whisper CPU / Whisper CUDA；002 在 CUDA 下 8 段、68 条字幕、`CUDA 识别` 11.1s；
  - 主 ASR 同一音频的 CPU 路径也能识别（渲染服务 8 段、47.1s）；
  - 校正窗口可选择 Whisper CUDA；002 校正完成，raw SRT 8 段、`asr_accuracy 98.39%`、约 11s；
  - 帮助 → 软件文档 可打开文档窗口并读取全部 Markdown；
  - 确认主界面、校正窗口、文档窗口均不依赖原始 STT 文件夹或 Python。
- whisper.cpp 为 MIT；Whisper 模型由 OpenAI 以 MIT 发布；VAD 模型来自 `ggml-org/whisper-vad`。
  许可与来源见 `resources/asr/whisper/LICENSE` 和 `THIRD_PARTY_NOTICES.txt`。
  `cuda/` 中的 NVIDIA CUDA 运行时组件受 NVIDIA CUDA Toolkit 许可条款约束。
