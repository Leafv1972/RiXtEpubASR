# ASR 英文识别优化说明

> **0.0.31 更新**：英文默认引擎已改为原生 **whisper.cpp 1.9.6 + 完整精度 GGML large-v3-turbo**（无 Python 运行时）。
> **0.0.32 更新**：增加 **Whisper CUDA** 引擎选项；主界面帮助菜单增加软件文档阅读器。本文保留 0.0.29 对 FunASR/SenseVoice 的 VAD 分段优化记录，Whisper 迁移细节见 [Whisper英文引擎](Whisper英文引擎.md)。

本次分析对象是 `Fun-ASR-runtime-llamacpp-v0.1.10`（Fun-ASR-Nano 的 llama.cpp/GGUF 运行时代码），
并据此改进 RiXtSub 当前使用的 SenseVoiceSmall ASR 管线。

## 一、对 Fun-ASR-runtime 的分析结论

- Fun-ASR-Nano 的架构是 **SenseVoice SAN-M 编码器 + adaptor + Qwen3-0.6B LLM 解码器**；
  与本软件当前使用的 SenseVoiceSmall（SAN-M 编码器 + CTC）共享 SenseVoice 音频前处理/编码思路。
- 项目 `runtime/llama.cpp/README.md` 与 `BENCHMARKS.md` 明确指出：
  - 长音频必须先过 **FSMN-VAD** 分段，再逐段识别；没有 VAD 时整段解码属于 OOD，错误率明显升高；
  - VAD 默认/基准使用 **`--vad-maxseg 30000`**（30 秒），能保留更完整的英文句子上下文
    （`funasr-cli/funasr-cli.cpp` 中 `vad_maxseg` 的默认值也是 `30000`）；
  - 60 秒以上的连续语音整段解码可能超出训练分布，不适合作为默认；
  - 16 kHz 单声道、Q8 量化、ITN/标点后的文本是推荐路径；
  - 其语言提示 `--lang` 只存在于 Fun-ASR-Nano（Qwen3 LLM）CLI，本项目当前 SenseVoice 二进制只有
    `--vad`、`--vad-maxseg`、`--backend`、`--srt`、`--ids`、`--keep-tags`，不能直接加语言提示。
- `BENCHMARKS.md` 的准确率表主要针对中文；文档本身也提示英文/其他语言 Whisper 往往更强。
  项目目录中没有 Fun-ASR-Nano 的 1.3GB 级 GGUF 模型文件，若引入会显著增加发行包体积，且无法保证英文优于现有
  SenseVoiceSmall，因此本次**不更换模型/引擎**，而是采用其最重要且可落地的结论：**把 VAD 分段改为足够长的 30 秒，
  避免从英文单词中间硬切**。

## 二、当前软件的问题

当前 SenseVoiceSmall 二进制支持内置 FSMN-VAD，但：

- 主界面 ASR 窗口默认 `asrVadMaxSeg = 8000`（8 秒），滑块上限只有 15 秒；
- `render-service` 的 `/api/v1/asr` 默认回退也是 8000ms；
- 校对窗口的「语音分段长度」默认 8 秒，并把旧值持久化到 `localStorage`；
- 实际样本在 8 秒上限下，识别结果被强制切在 8 秒边界，出现 `s coastas`、`Court fire`
  （本应为 `caught fire`）、`intent` 被截断等英文错误。

## 三、本次实现的改进

1. 主界面 ASR 窗口：默认 VAD 上限 `8000 → 30000ms`，滑块范围 `4–15 → 4–30 秒`；
   `asrVadMaxSeg` 缺省值同步为 30 秒。
2. `render-service` 的 `/api/v1/asr`：默认/回退 VAD 上限 `8000 → 30000ms`，与 UI 一致。
3. ASR 插件设置元数据：`语音分段长度` 的 `max=30, defaultValue=30`。
4. 校对窗口：`语音分段长度` 默认 `8 → 30 秒`，范围 `4–15 → 4–30`；
   旧版本保存在 `localStorage` 的默认 8 秒首次运行迁移为 30 秒，并写入一次性迁移标记；
   之后用户仍可手动改回 4–30 秒内的任意值。
5. `asrfix-core.mjs` 的 `runAsr`/`runCorrection` 默认 `vadMaxseg` 改为 30000，并对 4000–30000 做归一化；
   Python 命令行 `tools/asr_correct.py` 的默认值也改为 30000。
6. 修正界面说明：VAD 分段长度确实参与识别分段，不再误写为「只影响分句对齐、不影响识别」；
   并加入「英文长句建议 30 秒」提示。

## 四、本地英文样本验证

环境：现有 `llama-funasr-sensevoice.exe` + `sensevoice-small-q8.gguf` + `fsmn-vad.gguf`，
分别用 8 秒/30 秒 VAD 上限识别，再用现有 `correctSrt(EPUB 原文, raw SRT)` 的 `asr_accuracy` 统计。
样本为内置范例的三个英文音频章节：

| 样本 | 8 秒 VAD 准确率 | 30 秒 VAD 准确率 | 变化 |
|---|---:|---:|---:|
| 002 Politics | 92.00% | 94.40% | +2.40% |
| 003 Business | 93.82% | 95.56% | +1.74% |
| 090 Obituary | 91.03% | 91.61% | +0.58% |

补充：

- 002 在 15 秒上限为 93.60%，在 60 秒上限为 96.00%；但 60 秒整段不符合 Fun-ASR 项目文档
  对长段 OOD 的警示，所以采用项目默认的 30000ms，而不是 60000ms。
- 30 秒上限下 Vulkan 与 CPU 的识别结果准确率一致，但 Vulkan 明显更快。

## 五、尚未做的改动

- 未替换为 Fun-ASR-Nano：项目不包含模型文件，需额外约 1.3GB GGUF，且其公开基准主要针对中文；
  在英文场景下无法确认优于现有 SenseVoiceSmall。
- 当前二进制不支持 `--lang` 语言提示，无法强制进入英文解码；若后续拿到支持语言提示的英文优化引擎/模型，
  可在此 30 秒 VAD 基础上继续评估替换。
- 语料中仍会出现模型本身的词级误识别（如 `Pols` 等），这类错误由模型能力决定，
  需要更合适的英文模型或校正参考文本处理。
