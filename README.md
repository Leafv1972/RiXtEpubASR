RiXtEpubASR v0.2.7.32L多功能阅读器

[https://space.bilibili.com/1215484179](https://www.bilibili.com/video/BV1AJyuz4E4K/?spm_id_from=333.1387.homepage.video_card.click&vd_source=678124cf83a1acc0de0ecfe5f31b07dc)

https://gitee.com/leafv1972/rix

https://github.com/Leafv1972/rix 

123网盘：[https://1781484.share.123pan.cn/123pan/DGX9-9tZZd](https://1781484.share.123pan.cn/123pan/DGX9-9tZZd)

# RiXtEpubASR-0.2.7.32aaa1

**RiXtEpubASR 0.2.7.32** 是一个完全在本机运行的 Windows x64 桌面工具，用于 EPUB / WIM / 文本 / 字幕处理，以及文章音频匹配和语音识别。主界面内置 EPUB 编辑器、文章统计、文章音频、ASR 语音识别、WIM 工具；字幕工坊作为独立窗口集成在同一进程中；软件文档 Markdown 阅读器支持多面板、窗口控制和字号缩放。

> 本软件默认不联网、不上传书籍和音频内容。音频、字幕和用户数据保留在本机。

## 主要能力

- **EPUB**：打开、解包、编辑正文 / 元数据 / 章节、封面、目录、查找替换、撤销重做、保存、另存为、合并、结构校验。
- **正文清理**：当前章节「清理」和全书「清理全书」，移除网页导航栏、菜单、原文 URL 等正文外壳信息。
- **文章统计**：RIX、Lexile、AME 20k、BNC 15k、Collins 星级、词频与词汇覆盖；未匹配音频的文章黄色高亮。
- **文章音频**：自动扫描 m3u / 音频文件夹、标题匹配、手动对应、底部播放器、音频编辑（剪裁 / 删除 / 导出 / 另存 WAV）。
- **ASR**：文章统计窗口和文章音频窗口均可运行 ASR 识别匹配；默认 FunASR SenseVoice，可选 Whisper CPU / CUDA；支持缓存、45 秒采样回退、停止任务、自动另存 `-ASR匹配.m3u`。
- **字幕工坊**：多轨时间轴、字幕编辑、音频轨道、录音、Whisper / FunASR 转字幕、ASR 字幕校正、逐帧视频渲染、SRT / VTT / TXT / JSON 导出、`.rixt` 工程、字体管理。
- **软件文档 Markdown 阅读器**：左文档列表、右标题大纲、底文档信息三块面板可拖动换位和缩放；标题栏显示 / 隐藏；最小化 / 最大化 / 全屏按钮；`Shift+Alt+↑ / ↓` 调整正文字号；打开 `.md` / `.markdown` 自动使用该阅读器。
- **文本 / 字幕文件**：TXT、DOCX 导入为单章书籍并自动关联同目录同名音频；MD / Markdown 自动用软件文档阅读器打开；SRT 打开后自动导入字幕工坊时间轴并同步同名音频。
- **WIM**：打包、解包、编辑、追加镜像、提取、哈希校验；集成随包 `wimlib-imagex` 与 `libwim-15.dll`。
- **界面**：打开 / 保存格式菜单、帮助信息工具入口、深色 / 浅色主题、防息屏、TTS（Audio8-TTS 可选）、多标签、最近打开、拖拽打开。
- **导出**：EPUB、TXT、Markdown、HTML、PDF、分篇、文件夹、勾选文章正文 + 词汇统计。

## 快速开始

### 使用发行包

1. 解压 `RiXtEpubASR-<版本>-win64.zip` 到任意英文路径。
2. 双击 `RiXtEpubASR.exe`。
3. 用「打开」菜单打开 EPUB、WIM、TXT、MD、DOCX 或 SRT。

标准便携包不包含完整的 Audio8-TTS 模型（约 3.48 GB）；需要 TTS 时按 [tools/audio8/README.txt](tools/audio8/README.txt) 将 `Audio8-TTS` 放到程序同级，或设置 `RIX_AUDIO8_HOME`。

### 开发运行

```bash
node scripts/dev.mjs
```

开发前需要准备运行时：

```bash
node scripts/prepare-runtime.mjs --source "<含 electron.exe 的目录>"
```

### 构建与发行

```bash
node scripts/build.mjs       # 构建编辑器前端
node scripts/package.mjs     # 组装便携目录与 app.asar
node scripts/release.mjs     # 自动升版本号、打包便携目录并生成 zip
```

`scripts/release.mjs` 会按 `0.2.7.31 → 0.2.7.32` 的规则自动升版本号，同步版本到 `package.json`、`packages/contracts/index.mjs`、`src/preload.cjs`、`使用说明.txt`、`apps/editor/src/App.tsx` 和 `apps/editor/src/components/HelpDialog.tsx`。

## 文档

| 文档 | 内容 |
| --- | --- |
| [使用说明.txt](使用说明.txt) | 面向用户的完整操作说明 |
| [软件功能.md](软件功能.md) | 功能清单、界面入口与限制 |
| [开发文档.md](开发文档.md) | 架构、模块、数据流、构建、测试与扩展指南 |
| [开发日志.md](开发日志.md) | 0.2.7.21–0.2.7.32 版本开发与验收记录 |
| [发布合规.md](发布合规.md) | 第三方许可、Jeek / RiXtSub 版权声明保留、发布检查清单 |
| [测试与验收.md](测试与验收.md) | 测试环境、用例、冒烟命令与验收记录 |
| [README.md](README.md) | 文档索引 |
| [构建说明.md](构建说明.md) | RiXtSub 字幕组件构建说明（历史组件文档） |

发行包内，`docs/` 位于 `resources/docs/`，可在字幕工坊「帮助 → 软件文档」中离线阅读；根目录的 `README.md` 和 `使用说明.txt` 也随包提供。

## 目录结构

```text
apps/
  editor/        React + TypeScript 编辑器前端
  subtitle/      字幕工坊编译产物（dist）
  desktop/       桌面图标等资源
packages/
  contracts/     应用常量与 IPC 名称
  core/          EPUB / OPF / HTML / ZIP / XML / 转换核心
  engine/        EPUB 会话、保存、导出、文本导入、音频与 ASR 桥接
  rixtext/       文章分析 / 词汇覆盖
  vocabtest/     词汇量测试
src/
  main.mjs       Electron 主进程、IPC、静态服务、窗口和任务清理
  preload.cjs    主界面 preload 白名单
  subtitle-studio.mjs / subtitle-preload.cjs  字幕工坊集成
  asr-match.mjs / asrfix-core.mjs             ASR 匹配与校正
  wim-core.mjs                                WIM 工具核心
resources/       随包 bin / asr / wim 资源
third-party/     RiXtSub 及原 JeekSubCut 的版权与声明文件
docs/            开发、功能、日志、合规、测试与组件文档
scripts/         构建、打包、发行、冒烟和回归测试
runtime/electron Electron 运行时
```

## 品牌与合规

- 当前宿主应用品牌为 **RiXtEpubASR**；字幕组件仍以 **RiXtSub** 名义保留其独立说明与版权文件。
- **Jeek 第三方版权文件保持不变**：见 [third-party/LICENSE](third-party/LICENSE)、[NOTICE.md](third-party/NOTICE.md)、[THIRD_PARTY_NOTICES.md](third-party/THIRD_PARTY_NOTICES.md) 与 [LICENSES/JeekSubCut-MIT.txt](third-party/JeekSubCut-MIT.txt)。
- 代码中不再使用 `jeek` 作为默认标识；历史版本记录、旧样例路径和第三方版权文件中保留的历史引用不属于当前产品品牌。
- 发布前检查、第三方组件清单和 GPL / LGPL 源码提供的注意事项见 [docs/发布合规.md](docs/发布合规.md)。

## 历史资料

- 根目录的 `!!!RiXtEpubASR0.2.7.31log整合RiXtSub语音识别6.md` 是本次文档整理前的原始会话记录，供追溯使用，不随发行包分发。
- `docs/开发日志.md` 是整理后的正式版本记录。

123网盘：[https://1781484.share.123pan.cn/123pan/DGX9-9tZZd](https://1781484.share.123pan.cn/123pan/DGX9-9tZZd)
