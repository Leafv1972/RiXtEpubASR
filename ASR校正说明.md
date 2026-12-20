# ASR 识别结果校正（epub 正确文本 → 修正 ASR 错误）

用 epub 里的正确英文文本，自动修正语音识别（ASR）的识别错误，并提供人工校对界面。
算法实现有两份，结果与产物一致：

- **应用内**（RiXtSub 0.0.3+）：`tools/correction_assets/asrfix-core.mjs`，纯 Node 标准库，
  由主进程通过 IPC 调用；不需要 Python。
- **命令行**：`tools/asrfix/*.py`，纯 Python 标准库，用于批处理与回归验证。

## 应用内入口（0.0.3+，0.0.4 起支持整句对比）

打开 RiXtSub → 标题栏右侧「校」按钮 → 「ASR 字幕校正」窗口：

1. 选 EPUB → 自动按 spine 列出章节；同时递归搜索 EPUB 同目录的 mp3/wav/m4a/flac
   等音频（最多 3 层、400 个），按文件名或同目录 m3u 的 `#EXTINF` 标题与章节配对，
   生成「候选音频」下拉（单独占满一整行，不遮挡「已有 SRT」选框）；切换章节会同步到推荐音频，手动选音频也会反向定位章节。
2. 音频可沿用自动配对结果，也可手动「选择」覆盖；已有 SRT 可直接载入，跳过识别只做校正
3. 选识别引擎和参数：
   - **Whisper large-v3-turbo（英文，CPU，默认）**：随包提供的原生 whisper.cpp 离线英文引擎，
     首次加载约 1.5GB GGML 模型较慢，自带 VAD，不需要 Python 环境和网络；固定 CPU，后端选择会自动置灰。
   - **Whisper large-v3-turbo（英文，CUDA）**：同一离线英文模型与 VAD，使用 NVIDIA 显卡和 CUDA 12.4 运行时；
     需要可用的 NVIDIA 驱动；同样不需要 Python，后端选择会自动置灰。
   - **FunASR SenseVoice（多语言）**：速度快，可选 Vulkan 或 CPU；由「语音分段长度」控制 VAD 分段。
   另可按需要调整与「语音转字幕」一致的分句对齐参数：
   语音分段长度（4–30 秒，默认 30；仅 FunASR 使用）、
   单句最多字数（8–24，默认 14）、单句最长时长（2–8 秒，默认 4.5）；
   以及「切分标点」下拉：句末 + 分号（默认）、仅句末标点、句末 + 分号 + 逗号、全部标点（含冒号、顿号）。
   除语音分段长度外，其余参数只影响分句对齐的断句标准，不改变识别精度；
   开关引擎会同步禁用 / 启用后端和语音分段长度；分段参数记在本地，下次打开自动回填
   （旧版存下的默认 8 秒首次升级时迁移为 30 秒）。
4. 点「识别并校正」，进度走 `rixt:asrfix-progress` 通道回传；完成后默认按 **EPUB 原文整句** 校对
5. 导出 SRT（ASR 原时间轴）/ 整句 SRT / 分句对齐 SRT（均附带原始音频）/ 决策 JSON，
   或一键存进程序旁的 `output/`；「导出分句对齐 SRT」「导出决策」「保存到 output」在标题栏的「更多 ▾」下拉菜单里

文件对话框与导出保存对话框都挂在发起调用的校正窗口上，关闭后焦点回到校对窗口，
不会跳回主界面（包括「导出整句 SRT」「导出决策」）。

**整句对比**：EPUB 正文按 `.` `?` `!` 切成整句（缩写、小数点、连排标点不切），
左栏显示该句对应的 ASR 转写，右栏是 EPUB 原句；时间轴按词在 VAD 段中的位置分摊，
点「播放」即按句同步播放。视图通过标题栏「整句对比 / ASR 原段」下拉框切换；
整句视图每行带复选框，可勾选多条后点
「全部采纳 ASR 转写」或「全部采纳 EPUB 原句」批量写入决定；未勾选时作用于当前全部句。

**分句对齐**：用与「语音转字幕」第 ③ 步同款的算法，把校正后字幕按切分标点、单句最多字数、
单句最长时长重新切分并分摊时间码（英文按词计字数，中文按字计）。
「切分标点」下拉可选只按句末、句末+分号、句末+分号+逗号或全部标点切分。
在「视图」下拉里选「分句对齐」查看，或在「更多 ▾」里单独导出 `.aligned.srt`。
切换「ASR 原段」可回到原始识别分段视图；
两种视图的采纳/还原/手改决定分开保存，互不覆盖。

校正产物落在 `output/asrfix/<任务名>-<哈希>/`，含 raw SRT、corrected SRT、
带数据的 `.review.html`（可拷走单独打开）以及音频副本；校对页通过
`/asrfix/<job>/<file>` 同源路由播放音频。

## 快速开始（命令行）

```bash
# 批量：按 m3u 自动配对音频与 epub 章节（含真实 ASR 识别）
python tools/asr_correct.py --epub samples/TE_mixed1.epub \
    --m3u samples/TE_mixed.m3u --audio-dir samples --out asrfix_out

# 单个音频 + 指定章节
python tools/asr_correct.py --epub samples/TE_mixed1.epub \
    --audio samples/xxx.mp3 --chapter 0 --out asrfix_out

# 已有 SRT，只做校正不重新识别
python tools/asr_correct.py --epub samples/TE_mixed1.epub \
    --audio samples/xxx.mp3 --chapter 0 --srt xxx.srt --out asrfix_out
```

ffmpeg / ASR 引擎 / 模型会按 `release/` → `upstream/` → `runtime/` 顺序自动定位，
也可以用 `--ffmpeg` `--asr` `--model` `--vad` 显式指定。

## 产物

| 文件 | 说明 |
|---|---|
| `<name>.raw.srt` | ASR 原始识别结果 |
| `<name>.corrected.srt` | 用正确文本修正后的字幕（**时间轴与 raw 完全一致**） |
| `<name>.report.md` | 逐段差异报告：统计 + 每段 ASR/修正对照 + 改动明细 |
| `<name>.review.html` | 人工校对界面，双击即可在浏览器打开 |
| `summary.json` | 批量任务的汇总统计 |

音频会被拷进输出目录，所以整个目录可以随意搬走。

## 人工校对界面

双击 `<name>.review.html` 打开。功能：

- **逐段对照**：左侧 ASR 原文（删除线标出被删的词），右侧修正结果（黄色标替换、绿色标补入）
- **三种决策**：`a` 采纳修正 / `r` 还原 ASR 原文 / `e` 手工编辑
- **播放片段**：空格键播放当前段音频，可开循环
- **筛选**：只看未处理 / 已修正 / 未匹配的段
- **持久化**：决策自动存 localStorage，刷新不丢
- **导出**：导出 SRT、导出决策 JSON、导入之前的决策 JSON
- **快捷键**：`j`/`k` 或方向键切换，`a`/`r`/`e` 决策，空格播放

决策 JSON 可以用命令行回灌成 SRT（与页面导出结果逐字节一致）：

```bash
python tools/apply_decisions.py asrfix_out/a.decisions.json asrfix_out/a.final.srt
```

## 工作原理

```
epub 章节 ──► 参考文本（保留导航栏与小标题：音频里可能真的念了）
                    │
ASR 音频 ──► SRT ──► token 流 ──► 全局 DP 对齐 ──► 逐段可信度判定 ──► 修正后 SRT
                                                      │
                                                      └─► 不可信段保留原文，标「未匹配」
```

### 1. 参考文本抽取（`epub_text.py`）

从 epub 的 OPF/NCX 按 spine 顺序读章节，抽出正文块。导航栏（`nav`）和小标题
（`subhead`）不参与对齐 —— 它们在音频里通常不念，参与只会制造噪音。

行内元素之间只在「两侧都是词字符」时补空格，避免把 `“Grand Theft Auto VI”`、
`video game ,` 拆成独立词。

### 2. 对齐（`align.py`）

带仿射空位罚分的 Needleman-Wunsch 变体，三层状态（匹配/替换、ref 侧空位、
asr 侧空位）。打分：

| 项 | 分值 |
|---|---:|
| 完全相同 | +2.0 |
| 高度相似（仅大小写/标点差异） | +0.8 |
| 完全不同 | −1.0 |
| 开空位 | −1.2 |
| 延伸空位 | −0.4 |

**长文本加速**：`n×m > 250000` 时先找锚点（两侧都唯一且相同的词，连续 ≥3 个）
切块后逐块 DP。锚点不足时自动回退全量 DP —— 宁可慢也不冒错位风险。
实测 2000 词真实文本 3.5s，唯一词密集的 4000 词 0.02s。

### 3. 修正（`correct.py`）

**关键设计：局部对齐，不是全局替换。**

样本 3 的音频开头是主持人串词「Warren Buffett, the sage who gave it all away,
died on December 1, aged 9.」，epub 正文里**没有**这段。照抄参考文本会把真实
字幕删掉。所以修正以「ASR 段」为粒度做可信度判定：

| 判据 | 阈值 | 作用 |
|---|---|---|
| 段内对齐 token 数 | ≥3 | 太短的段（如单独的 `Yeah.`）不信任参考文本 |
| 段内匹配率 | ≥34% | 对不上的段判为「epub 未覆盖」 |
| 改动幅度（删+补）/ 段长 | ≤40% | 拦主持人串词 —— equal 比例看着还行，但删补量远超段长 |

三条都过才应用修正，否则整段保留 ASR 原文并标 `unmatched`，交人工判断。

修正内容：
- **替换** —— ASR 错词换成参考文本的词（`Do` → `docked`、`Court` → `caught`、`1t` → `1st`）
- **补入** —— 参考文本有、音频没念出来的词（`had`、`under way` 的 `way`），按参考文本顺序插到正确位置
- **删除** —— ASR 多出来的词

**时间轴完全不动**，只改文本。

### 4. 校对页（`review.py`）

高亮用一次性扫描 + 词边界匹配实现，避开三个陷阱：
- 子串误伤（标 `is` 不会命中 `this`）
- 标签自污染（后一个词不会命中前一个插进去的 `<mark>` 标签）
- 同词多次（一段里两处相同的词都要标）

## 样本实测结果

三个样本（`samples/TE_mixed1.epub` + `TE_mixed.m3u`，SenseVoice + VAD）：

| 章节 | 段数 | ASR 准确率 | 参考覆盖率 | 已修正 | 未匹配 |
|---|---:|---:|---:|---:|---:|
| Politics this week | 8 | 92.0% | 98.4% | 7 | 1 |
| Business this week | 14 | 93.8% | 95.7% | 13 | 1 |
| Obituary - Warren Buffett | 12 | 91.0% | 91.3% | 9 | 3 |

典型修正：

| ASR | 修正 | 类型 |
|---|---|---|
| `Do in Benghazi` | `had docked in Benghazi` | 补入 + 替换 |
| `Court fire` | `caught fire` | 替换 |
| `December 1t.` | `December 1st` | 替换 |
| `of Libya.` | `off Libya’s` | 替换 |
| `underway` | `under way` | 拆分 + 补入 |
| `Spiderman brand new Day` | `“Spider-Man: Brand New Day”,` | 替换 + 补入 |
| `P6 took $3.8 billion` | `Auto VI” took $3.8bn` | 补入 + 替换 |
| `jeopardized` / `apologized` | `jeopardised` / `apologised` | 英美拼写统一 |

未匹配段（正确保留 ASR 原文）：`Yeah.`（开场语气词）、`Abituary.`（栏目播报）、
`Warren Buffett, the sage who gave it all away...`（主持人串词，epub 里没有）。

### 需要人工判断的一处

Politics 段 4：epub 原文就是 `cost was also hit`，ASR 听到的是 `coastas`。
`cost` 其实是 epub 的笔误（应为 `coast`）。修正忠实照搬了 epub —— 这正是
人工校对要处理的情况：页面里按 `e` 手改即可。

## 已知限制

- **长文本慢**：锚点不足时回退全量 DP，8000 词约 1 分钟，整期杂志（6.6 万词）
  会明显吃力。真实语料唯一词稀疏，这个回退经常发生。
- **epub 笔误会照搬**：修正以 epub 为准，epub 本身有错时不会纠正。
- **跨段补词**：ASR 的 VAD 硬切会切断词（`...warship that.` / `Do in Benghazi`），
  补入的词按参考文本顺序落在对应段，可能与实际朗读位置有细微偏差。
- **不做时间轴重排**：只改文本，不调整字幕时间。

## 模块结构

| 文件 | 职责 |
|---|---|
| `tools/asr_correct.py` | CLI 主流程：ASR 调用、章节配对、产物生成 |
| `tools/apply_decisions.py` | 校对决策 JSON → 最终 SRT |
| `tools/asrfix/epub_text.py` | epub 章节与正文抽取 |
| `tools/asrfix/textnorm.py` | 分词、规范化、相似度 |
| `tools/asrfix/srt.py` | SRT 解析与格式化 |
| `tools/asrfix/align.py` | 词级 DP 对齐 + 锚点分块 |
| `tools/asrfix/correct.py` | 可信度判定 + 修正映射 |
| `tools/asrfix/review.py` | 人工校对界面生成 |
