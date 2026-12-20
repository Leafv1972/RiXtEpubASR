# RiXtSub 源码 API 索引

> 由 `tools/api_index.py` 从解包源码自动提取（导出符号 + 紧邻注释首句）。
> 供二次利用时按名索骥；完整注释与实现请直接读源码。
导出符号合计：**145** 个。


## @rixt/contracts

`node_modules/@rixt/contracts/dist/index.js` — 契约层：常量与类型，零依赖

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `SCHEMA_VERSION` | const | `= 1;` | 契约层：只有类型、接口与常量，没有实现，也不依赖任何包 |
| `DEFAULT_FPS` | const | `= 30;` |  |
| `LOGICAL_SHORT_EDGE` | const | `= 1440;` |  |

## @rixt/core · document

`node_modules/@rixt/core/dist/document.js` — 工程文档模型（不可变更新）与时间标尺

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `nextId` | const | `= (prefix = "id") => `${prefix}_${Date.now().toString(36)}_${(seq++).toString(36)}`;` |  |
| `cloneDocument` | const | `= (doc) => JSON.parse(JSON.stringify(doc));` | 工程文档是纯 JSON 数据，用值拷贝保证不可变更新不泄漏引用 |
| `createEmptyDocument` | function | `(name = "未命名工程")` |  |
| `validateDocument` | function | `(doc)` |  |
| `durationOf` | function | `(doc)` | 视频长度 = 最后一张片段的末尾（毫秒），不含余量 |
| `frameCountOf` | function | `(doc)` | 帧数 = 轨道末尾向上取整到完整帧（含末帧） |
| `playbackEndMs` | function | `(doc)` | 内容末端（最后一张卡片的末尾，毫秒）= 播放、导出、进度条、播放头的上限， **唯一真相值**，就是 `durationOf` |
| `playheadEndMs` | function | `(doc)` | 播放头最远能停的位置＝内容末端（最后一张卡片的末尾）= `durationOf` |
| `findClip` | function | `(doc, clipId)` |  |
| `addTrack` | function | `(doc, kind, name)` | 以下写操作全部返回新文档，配合命令快照实现撤销 |
| `addClip` | function | `(doc, trackId, input)` |  |
| `updateClip` | function | `(doc, clipId, patch)` |  |
| `removeClip` | function | `(doc, clipId)` |  |

## @rixt/core · commands

`node_modules/@rixt/core/dist/commands.js` — 命令栈（撤销/重做）

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `makeCommand` | function | `(label, before, after, id, ui)` |  |
| `createCommandStack` | function | `(options = {})` | 整包快照 + 短时合并 + 栈深限制 |

## @rixt/core · events

`node_modules/@rixt/core/dist/events.js` — 事件总线

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `createEventBus` | function | `()` | 模块之间只通过事件总线广播变化，不持有彼此引用 |

## @rixt/core · registry

`node_modules/@rixt/core/dist/registry.js` — 模块注册表（插件式挂载）

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `createModuleRegistry` | function | `(deps)` | 模块只向注册表「贡献能力」 |

## @rixt/core · persistence

`node_modules/@rixt/core/dist/persistence.js` — 工程序列化 / 反序列化（.rixt）

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `serializeProject` | function | `(doc, pretty = true)` |  |
| `deserializeProject` | function | `(text)` |  |

## @rixt/core · edit-actions

`node_modules/@rixt/core/dist/edit-actions.js` — 时间轴编辑动作库（剪切/移动/吸附/入场动效）

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `quantizeMs` | const | `= (ms, fps) =>` | ---------------------------------------------------------------- 时间量化与… |
| `frameOf` | const | `= (ms, fps) => Math.round((ms * fps) / 1000);` |  |
| `frameMs` | const | `= (fps) => 1000 / (fps \|\| 30);` |  |
| `fmtTimecode` | function | `(ms, fps)` | 时:分:秒.帧，末位按帧率进制，不写死两位小数 |
| `fmtMs` | const | `= (ms) => Number(ms.toFixed(3)).toString();` | 供界面显示的毫秒：固定 3 位小数，不出现 1000.0000000000001 |
| `wordWeight` | function | `(text)` | 中文一字 1 权重，英文/数字两字符折算 1 个字，空白不计 |
| `setSelection` | function | `(doc, clipIds)` | ---------------------------------------------------------------- 选中与设置 |
| `setSetting` | function | `(doc, key, value)` |  |
| `setVideoConfig` | function | `(doc, patch)` |  |
| `insertClip` | function | `(doc, trackId, input)` | ---------------------------------------------------------------- 片段增删改 |
| `estimateSubtitleDurationMs` | function | `(text)` | 一条字幕该占多久：按去空白后的字数估，短句至少 1.2 秒 |
| `insertSubtitleAt` | function | `(doc, atMs, text, style = {})` | 在播放头插入一条字幕，任何情况下都不允许卡片互相重叠 |
| `patchClip` | function | `(doc, clipId, patch)` |  |
| `deleteClips` | function | `(doc, ids)` |  |
| `dragBounds` | function | `(doc, ids)` | 整体平移的允许区间：按各自轨道找最近的前/后未移动卡片， 任何一张移动中的卡片都不许压到未移动卡片，也不许被推出 0 点之前 |
| `moveClips` | function | `(doc, ids, deltaMs)` | 选中片段整体平移 |
| `clipSourceRange` | function | `(clip)` |  |
| `withSourceRange` | function | `(data, from, to)` | 写进片段 data 的源区间（创建 / 切分时调用） |
| `trimRange` | function | `(doc, clipId, edge, neighborId)` | 拖动预览与真正裁剪共用同一份边界，避免「看到能拖、松手又被打回」 |
| `trimClip` | function | `(doc, clipId, edge, deltaMs, neighborId)` | 裁剪卡片：字幕只改 start/end |
| `splitClip` | function | `(doc, clipId, atMs)` | 切分：返回后半段 id，界面据此默认选中后半卡片 |
| `splitAllAt` | function | `(doc, atMs)` | 切分同时作用字幕与音频：播放头落在哪些卡片内就一起切 |
| `splitTextIntoClips` | function | `(doc, trackId, clipId, pieces)` | 拆句按字数分配时长：把一段文本按行/标点拆成多条，总时长不变 |
| `mergeClips` | function | `(doc, ids)` | 并句：合并选中片段的文本，时间取首尾 |
| `fillGaps` | function | `(doc, trackId)` | 自动填充空隙：把每条字幕的右端延长到下一条的起点，不动音频、不移动任何卡片 |
| `removeGaps` | function | `(doc)` | 消除缝隙：字幕与音频一起向前贴，任一轨道先贴住整组就停 |
| `sortTrack` | function | `(doc, trackId, sync = false)` | 自动排序：音频轨按时间顺序首尾相接，第一张也贴到 0 帧 |
| `snapTime` | function | `(doc, timeMs, playheadMs, thresholdPx, pxPerMs, options = {})` | 吸附：把 timeMs 吸到时间轴起点、终点、卡片边缘或播放头，容差至少一帧 |
| `snapShift` | function | `(doc, rawDeltaMs, candidates, thresholdPx, pxPerMs, enabled = true)` | 拖动吸附的是位移量：候选为「让卡片边缘落到别人边缘/播放头/平移边界」的 delta |
| `TIMELINE_FLOOR_MS` | const | `= 5000;` | 时间轴长度下限：空轨道与不足 5 秒的工程都按 5 秒铺 |
| `timelineTotal` | function | `(doc)` | 时间轴总长：末尾留余量，有音频时按末尾的 8% 留（3~15 秒），没有音频留 2 秒 |
| `applyStyleRules` | function | `(doc, opts)` | ---------------------------------------------------------------- 样式规则（… |
| `applyRotationPlan` | function | `(doc, rng = Math.random)` | 重排旋转计划：按当前「随机移动」设置（rotationMode / rotationInterval）重新决定 每条字幕的 moveAnim… |
| `randomizeEnter` | function | `(doc, rng = Math.random)` | 旧版 Ke：打开「随机样式」时给每条字幕随机分配一个入场动画 |
| `applyGlobalEnter` | function | `(doc, fx)` | 全局入场动画 = 一次批量写入：把设置与**每一条字幕**的 enterAnimation 都改成同一个值 |
| `sliceDocument` | function | `(doc, startMs, durationMs)` | ---------------------------------------------------------------- 导出范围 … |

## @rixt/core · move-plan

`node_modules/@rixt/core/dist/move-plan.js` — 多片段移动规划（防重叠）

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `buildMovePlan` | function | `(count, mode, every = 0, random = Math.random)` |  |

## @rixt/core · export-config

`node_modules/@rixt/core/dist/export-config.js` — 导出参数归一化与编码器选择

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `EXPORT_QUALITY` | const | `=` |  |
| `EXPORT_CRF_MIN` | const | `= 1;` |  |
| `EXPORT_CRF_MAX` | const | `= 51;` |  |
| `EXPORT_CRF_SLIDER_MIN` | const | `= 14;` | 面板滑杆的范围，比合法区间窄，避免一上手就调到极端 |
| `EXPORT_CRF_SLIDER_MAX` | const | `= 30;` |  |
| `defaultConcurrency` | function | `(cpuCount = 8, totalMemGb = 32)` | 默认并行帧数：不超过 4，也不吃满机器（CPU 核数一半、每路按 8 GB 内存估） |
| `outputSize` | function | `(shortEdge, ratio)` | 短边固定、长边按比例推出来，两边都取偶数，避免编码器要求偶数宽高 |
| `normalizeExportConfig` | function | `(input = {})` |  |
| `logicalSize` | function | `(ratio)` | 逻辑画布尺寸：短边固定 1440，长边按比例推出来 |
| `gpuEncoderOf` | function | `(codec)` | 显卡编码器名：H.264 / H.265 各一支 |
| `cpuEncoderOf` | function | `(codec)` | CPU 编码器名：libx264 / libx265 |
| `gpuUnsupportedMessage` | function | `(codec)` | 编码器口径不支持的提示，与旧版同一句话 |

## @rixt/core · subtitle-format

`node_modules/@rixt/core/dist/subtitle-format.js` — 字幕解析与生成（SRT/VTT/JSON/TXT）

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `parseStamp` | function | `(value)` | ------------------------------------------------------------------ 时间码… |
| `formatStamp` | function | `(ms)` | SRT 口径的时间戳 HH:MM:SS,mmm |
| `detectFormat` | function | `(fileName, raw)` |  |
| `parseSubtitles` | function | `(raw, format, fileName = "")` | 四种格式统一入口：认出时间轴就用时间轴，认不出就按行拆句 |
| `parseSubtitleText` | function | `(raw)` | 老调用口径：带时间轴的返回 cue 数组，纯文本返回行数组 |
| `cuesFromDocument` | function | `(doc)` | ------------------------------------------------------------------ 生成 |
| `toSrt` | function | `(cues)` |  |
| `toVtt` | function | `(cues)` |  |
| `toTxt` | function | `(cues)` |  |
| `toJson` | function | `(cues)` |  |
| `buildSubtitleText` | function | `(cues, format)` |  |
| `sortedSubtitles` | function | `(doc)` |  |

## @rixt/core · subtitle-edit

`node_modules/@rixt/core/dist/subtitle-edit.js` — 字幕文本级编辑（拆分/合并/查找替换）

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `splitSubtitleAt` | function | `(doc, clipId, pos)` | 字幕列表：在光标位置把一条字幕拆成两条端点相接的字幕 |
| `mergeSubtitleWithPrev` | const | `= (doc, clipId) => mergePair(doc, clipId, false);` | 字幕列表：光标在开头按 Backspace，与上一条合并 |
| `mergeSubtitleWithNext` | const | `= (doc, clipId) => mergePair(doc, clipId, true);` | 字幕列表：光标在末尾按 Delete，与下一条合并 |
| `countMatches` | function | `(doc, find, caseSensitive)` | 查找替换面板的实时匹配数：按「处」计数，一条字幕里出现多次算多处 |
| `replaceSubtitleText` | function | `(doc, find, replacement, caseSensitive)` | 替换全部字幕文本，返回替换处数 |
| `activeSubtitleId` | function | `(doc, playheadMs)` | 播放时列表高亮的当前句：播放头落在这条的 [start, end) 区间内才高亮（照旧版帧循环） |

## @rixt/core · font-catalog

`node_modules/@rixt/core/dist/font-catalog.js` — 字体目录管理

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `SYSTEM_FONTS` | const | `= [` | 字体目录：系统字体 + 用户导入的本地字体 |
| `BUILTIN_FONT_FAMILIES` | const | `= [` | 内置字体清单：只有系统字体（第三方字体不随程序分发，避免授权问题） |
| `isSystemFont` | function | `(family)` | 是否可选、可删除、可改名 |
| `FONT_FILE_EXTENSIONS` | const | `= [".ttf", ".otf", ".woff", ".woff2"];` | 可导入的字体文件后缀（口径照旧版文件选择框） |
| `MAX_FONT_BYTES` | const | `= 200 * 1024 * 1024;` | 单个字体文件上限：字体动辄几 MB，超过 20MB 一律不收   单个字体文件上限：完整中文字体（思源黑体全集等）可到几十 MB，放宽到 2… |
| `DEFAULT_FONT_FAMILY` | const | `= "Microsoft YaHei";` | 默认字体 |
| `builtinFontEntries` | function | `()` |  |
| `fontFamilyOfFile` | function | `(fileName)` | 文件名去掉后缀就是字体名（口径照旧版 `name.replace(/\.[^.]+$/, "")`） |
| `fontNamesFromFile` | function | `(fileName)` | 从文件名拆出中文名与英文名，导入时先自动填好、再让用户改： - 中英混排各自归位（「思源黑体 SourceHanSans」→ 中文「思源黑体… |
| `isFontFile` | function | `(fileName)` |  |
| `mergeFontEntries` | function | `(catalog)` | 合并字体目录：用户导入的排在前面（口径照旧版：选完字体后它就顶到第一位）， 内置的跟在后面，同名只留一条 —— 导入的优先，导入的那份带字体… |
| `sanitizeFontFamily` | function | `(raw)` | 校验目录里的字体名，挡住空名与超长名 |
| `sanitizeFontEntries` | function | `(raw)` | 解析外部来源（工程文件 / 磁盘）的字体目录，脏数据一律丢掉 |
| `fontCatalogBytes` | function | `(catalog)` | 目录里的字体总字节数（用于提示与限额） |
| `defaultFontLabel` | function | `(family, fileName)` |  |

## @rixt/core · audio

`node_modules/@rixt/core/dist/audio.js` — 音频增益 / 降噪 / 归一化（ffmpeg 滤镜串）

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `GAIN_DB_MIN` | const | `= -30;` | 音轨处理：只做数值运算，不碰 Web Audio |
| `GAIN_DB_MAX` | const | `= 30;` |  |
| `GAIN_DB_SILENT` | const | `= GAIN_DB_MIN - 1;` | 滑块最左额外一档：-∞ 静音，用比下限再小 1 的哨兵值表示，保证与 -30 dB 相邻且互不重叠 |
| `GAIN_DB_DEFAULT` | const | `= 0;` | 0 dB = 原始音量（单位增益） |
| `clampGainDb` | function | `(value)` |  |
| `formatGainDb` | function | `(value)` | 面板读数：静音档写 -∞，正增益带 + 号，其余按实际增减益分贝显示 |
| `dbToGain` | function | `(value)` | 分贝 → 线性幅度增益 |
| `readAudioProcessing` | function | `(settings)` | 工程设置 → 音轨处理参数 |
| `segmentNormalizeGain` | function | `(samples, from, count)` | 逐片段响度归一：按片段自身的 RMS 反推补偿增益，夹在 ±12 dB 内 |
| `applyNoiseReduction` | function | `(data, sampleRate)` |  |
| `applyGain` | function | `(data, gain)` | 整轨增益：逐样本施加并夹在 [-1, 1]，正增益时防止削波 |

## @rixt/core · snap

`node_modules/@rixt/core/dist/snap.js` — 数值吸附

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `snapRangeValue` | function | `(raw, min, max, step = 1, bypass = false)` | 滑块轻吸附：与「字幕位置」滑块同手感 —— 每 10 个刻度一个吸附点， 只有落进 1 个刻度内才吸，既能轻松选中整十值，又不会卡住相邻档位 |

## @rixt/engine · evaluate

`node_modules/@rixt/engine/dist/evaluate.js` — 单帧求值：版式/换行/动效/Canvas 绘制

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `MOTION_NAMES` | const | `= [` | ---------------------------------------------------------------- 动效定义 |
| `MOTION_LABELS` | const | `=` |  |
| `EXIT_LABELS` | const | `=` |  |
| `ROTATION_LABELS` | const | `=` |  |
| `ENTER_DURATION_SECONDS` | const | `= 0.2;` | ---------------------------------------------------------------- 帧求值时间… |
| `STACK_TRANSITION_SECONDS` | const | `= 0.25;` |  |
| `FIT_TRANSITION_SECONDS` | const | `= 0.25;` |  |
| `TYPEWRITER_DURATION_SECONDS` | const | `= 0.4;` |  |
| `STACK_GAP` | const | `= 16;` |  |
| `TEXT_RIGHT_PADDING` | const | `= 48;` |  |
| `STACK_LIMIT` | const | `= 5;` |  |
| `ANCHOR_X` | const | `= 0.3;` |  |
| `ANCHOR_Y` | const | `= 0.4;` |  |
| `getSpringProgress` | function | `(frame, fps, durationSeconds)` | 旧版 getSpringProgress：第 0 帧（含）进度为 0，入场随帧推进 |
| `ENTER_FX_NAMES` | const | `= [` | 中文界面上的入场动画名 → 内部标识 |
| `resolveEnterFx` | function | `(value)` |  |
| `readFrameSettings` | function | `(doc)` |  |
| `clearMeasureTextCache` | function | `()` | 字体加载完成 / 目录变化后清空量宽缓存：同一文本在回退字体与真字体下宽度不同 |
| `evaluateFrame` | function | `(doc, timeMs, width = doc.video.width, height = doc.video.height)` |  |
| `wrapText` | function | `(text, maxChars)` | ---------------------------------------------------------------- 画面绘制 … |
| `paintFrame` | function | `(ctx, doc, timeMs, width, height, options = {})` | 屏幕适配只按当前句取景：逻辑短边 1440 等比映射到实际画布 |
| `fingerprintFrame` | function | `(frame)` | 确定性帧指纹：给回归测试与导出校验用 |

## @rixt/engine · index

`node_modules/@rixt/engine/dist/index.js` — 渲染 Provider 与请求校验

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `*` | re-export | `./evaluate.js` |  |
| `visibleClipsAt` | const | `= (request, timeMs) => request.document.tracks` | 时间轴求值：某一时刻有哪些片段可见 |
| `validateRenderRequest` | function | `(request)` |  |
| `createFrameRenderProvider` | function | `()` | 首阶段实现：程序化帧求值 |
| `frameRenderProvider` | const | `= createFrameRenderProvider();` |  |

## @rixt/render-service

`node_modules/@rixt/render-service/src/server.mjs` — HTTP 渲染服务（FFmpeg 导出管线 + ASR）

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `startRenderService` | function | `({ port = 0 } = {})` |  |

## desktop · main

`src/main.mjs` — Electron 主进程（IPC 白名单能力）

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |
| `bootstrap` | function | `()` |  |

## desktop · preload

`src/preload.cjs` — contextBridge 渲染桥

| 符号 | 类型 | 签名 / 来源 | 说明 |
| --- | --- | --- | --- |

