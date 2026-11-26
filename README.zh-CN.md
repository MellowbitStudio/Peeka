# Peeka

**Ultimate Quick Look App · 开发者文件的快速查看工具**

[English](README.md) · 简体中文 · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md)

Peeka 是一款原生 macOS 应用，为「访达」带来更适合开发者的文件预览。选中受支持的文件，按下**空格键**，即可查看应用软件包信息、阅读高亮源码、浏览结构化数据、检查 SQLite 表结构和查看压缩包目录。

[在 App Store 下载](https://apps.apple.com/app/peeka-ultimate-quicklook-app/id6813012289) · [官网](https://mellowbit.studio/peeka) · [反馈问题](https://github.com/MellowbitStudio/Peeka/issues) · [隐私政策](https://mellowbit.studio/peeka/privacy/)

需要 **macOS 14 或更高版本**；Mermaid 图形另需 **macOS 14.4+** 和 Pro。支持**英语、简体中文、繁体中文、日语、韩语、德语、法语和西班牙语**。

**Peeka 0.2.3 已通过 Mac App Store 审核。**

**Peeka 0.2.2 是最近一次通过 TestFlight 审核的版本。** [加入 TestFlight](https://testflight.apple.com/join/5jM8yxDB)。

## 主要功能

以下是 0.2.3 正式版的功能。相较于 0.2.1 的变化见 [0.2.3 更新内容](#023-更新内容)。

- 在访达直接试听兼容的 MP3、M4A、WAV、FLAC、Ogg 等常见音频，支持播放、跳转、调节音量和静音。Peeka Pro 增加兼容的 WMA 和裸 DTS Core 播放。
- Peeka Video Decoder 在 HEVC（hev1）之外，免费补充解码兼容 MP4 中的 H.264（avc3）和 8 位 4:2:0 FFV1。需 macOS 15 或更高版本，并在系统设置启用媒体扩展。
- 视频播放优先使用可用的硬件解码，必要时自动切换到软件解码。修复部分 avc3 视频向后跳转的问题。
- 调整音频预览布局，改善切换文件时的播放衔接，并更新多语言辅助功能标签和 Pro 权益刷新。
- **Mermaid：** 预览独立图表或 Markdown 内图表，支持源码切换与矢量缩放、平移。图形渲染需 Pro 和 macOS 14.4+；Markdown 围栏源码保持免费。
- **日志与崩溃报告：** 免费阅读日志、Android Logcat 和崩溃报告的高亮原文；Pro 提供已识别内容的有界概要与结构化详情。
- **DMG 与扁平 PKG：** 无需挂载镜像或安装软件，即可读取元数据及有界探查得到的应用名称、图标。
- **结构化数据：** JSON、YAML、TOML 和 INI 提供源码、大纲与思维导图视图。支持展开或折叠结构，以及使用触控板平移和缩放思维导图。
- **SQLite：** 免费查看数据库概要与表结构。Peeka Pro 提供只读记录分页和 BLOB 前缀预览。
- **压缩包：** 无需将文件解压到磁盘即可浏览受支持的归档目录，支持列表与分栏视图。
- **本机处理：** 文件内容与元数据在 Mac 上处理，无需注册 Peeka 账号。

## 支持的格式

| 类别 | 免费预览 | Peeka Pro 扩展能力 |
| --- | --- | --- |
| Android 软件包 | APK、APK 风格的 AAR 概要 | AAB、APKS、XAPK、APKM；适用格式的有界权限、签名和清单摘要 |
| Apple 软件包 | IPA、APP、APPEX；DMG 与扁平 PKG 的元数据及有界应用信息探查 | XCArchive、XCFramework、Framework、dSYM、预置描述文件、dylib，以及可取得的签名元数据、组件、链接依赖与隐私声明 |
| Xcode / Swift Package | 基础概要与独立文本文件的 Source 原文 | 可取得的构建设置声明、依赖详情和 Scheme 参数 |
| 源码 | 205 个离线词法配置，涵盖编程语言、模板、着色器、构建脚本与配置；SQL、Diff / Patch、Protobuf、GraphQL | — |
| 文档与配置 | Markdown、JSON / JSONL / NDJSON、XML、YAML、TOML、INI、properties、EditorConfig、plist 及相关 Apple 配置、CSV / TSV、TXT / TEXT 普通原文；dotenv 仅显示键名 | — |
| 媒体 | 常见音频播放。macOS 15 及以上免费补充解码 MP4 | 播放兼容的 WMA、裸 DTS Core 和 MKV、WebM、AVI 等本地视频 |
| Mermaid | Markdown 中 Mermaid 围栏高亮源码 | 独立 `.mmd` / `.mermaid` 与 Markdown 内图形（macOS 14.4+） |
| 日志与报告 | `.log` / `.out` / `.trace`、`.crash`、`.ips` 及已识别 JSONL / NDJSON 日志的高亮原文 | 有界概要与结构化详情，含 Android Logcat / Android Studio 版式 |
| 数据库 | SQLite 概要与表结构（`.sqlite`、`.sqlite3`、`.db`、`.db3`、`.s3db`、`.sdb`） | 只读记录分页与 BLOB 前缀预览 |
| 压缩包 | Apple Archive、ZIP / `.skill`、TAR、TAR.GZ / TGZ、GZ 元数据、JAR / WAR 条目清单 | 受支持的 7z 条目清单与 JAR / WAR 清单详情 |

实际预览取决于文件内容以及 macOS 是否选择 Peeka 扩展。TypeScript 的 `.ts` / `.mts`、dotenv、AAR、TXT / TEXT、IPS 及部分 plist / CSV 存在已知预览器或分发限制。YAML 与 TOML 的结构视图支持有界语法子集。TXT / TEXT 只显示普通原文，不自动识别日志或文档类型。

## 0.2.3 更新内容

- Peeka Pro 新增兼容的本地 MKV、WebM、AVI 等视频预览，支持播放、进度、音量和静音。空格窗口会自动播放，访达列预览停在首帧。
- macOS 15 或更高版本新增免费 MP4 HEVC (hev1) 补充解码。请在系统设置的「媒体扩展」中启用 Peeka HEVC (hev1)。
- 格式列表支持按组启用或停用。媒体页列出各封装的编码示例，内置帮助说明启用方式和兼容性。
- Mermaid 图表在适配窗口时居中。TypeScript 的 .ts 和 .mts 源码着色继续免费。

[正式版更新说明](https://mellowbit.studio/zh-cn/peeka/release-notes/)

## 开始使用

1. 从 [Mac App Store](https://apps.apple.com/app/peeka-ultimate-quicklook-app/id6813012289) 下载 Peeka，也可访问 [Peeka 官网](https://mellowbit.studio/peeka)了解产品详情。
2. 安装后启动 Peeka，按引导完成设置；如有需要，在**系统设置**中启用快速查看扩展。
3. 在 Peeka 的格式列表中，确认对应格式已开启。
4. 在**访达**中选中受支持的文件，按下**空格键**。

调整格式开关或解锁 Pro 后，请关闭并重新打开快速查看窗口。主应用提供引导、格式开关、设置与购买入口，文件预览通过访达完成。

主应用提供格式搜索和按源码语言独立控制的开关。具体限制与常见问题见[功能参考](skills/peeka/references/features-and-plans.md)和[故障排查](skills/peeka/references/troubleshooting.md)。

## Peeka Pro

Peeka 为常用格式提供免费预览。**Peeka Pro** 是可选的**一次性应用内购买**，**无订阅，也不按预览次数收费**，解锁上表中的更多格式与详情。

可在**设置 → Peeka Pro** 中购买或恢复购买。实际价格以应用内 Apple StoreKit 显示的当地价格为准。

部分预览存在以下限制：

- SQLite 每页最多 **100 行**，并受 **1 MiB** 展示预算约束；BLOB 最多预览前 **4 KiB**。Peeka 不编辑数据库或执行维护。
- 签名元数据展示可用的签名信息，不代表签名有效性验证。
- 日志与报告的原文和详情有资源上限，统计仅覆盖已解析的预览部分。IPS 结构化支持标准崩溃报告（309），不执行符号化。
- 内置离线 Pele 引擎支持 20 类 Mermaid 图形；不支持的语法、配置指令或超限内容会显示高亮源码与原因。
- Pro 可列出受支持的单编码器固实 7z 目录；加密头、过滤链或不支持的变体可能无法列出。归档列表受资源限制，大型压缩包可能只显示部分清单。

资源与兼容性限制同样适用于免费与 Pro 预览。

## AI Agent Skill

公开的 [`peeka` skill](skills/peeka/SKILL.md) 版本为 **0.2.3**，可供 Codex、Claude Code 等兼容的 AI Agent 使用，涵盖 App Store 下载安装、支持格式、免费与 Pro 功能、预览开关和问题排查。

Skill 发布到本仓库的默认分支后，可执行以下命令安装：

```sh
npx skills add MellowbitStudio/Peeka --skill peeka
```

Skill 内置 [Preview Doctor](skills/peeka/references/preview-doctor.md)，使用 Python 3.9+ 检测文件类型和候选预览器，支持有界追踪及可恢复的扩展修复。支持的格式优先使用 Peeka，由 Agent 直接开启对应格式开关；需要 Pro 时说明具体能力并引导购买，最终付款由你确认。不支持的格式由 AI 查询方案，未解决的问题生成脱敏 GitHub 草稿，经确认后提交。证据不足时会明确标记实际预览器尚未确认。

该命令安装的是 Agent skill；Peeka 应用需另外从 Mac App Store 下载。指定 Agent、全局安装和本地测试方式见 [skill 安装说明](skills/README.md)。执行桌面操作需要 Agent 具备本机工具，Apple 账户验证与购买确认由你完成。

## 反馈与支持

遇到问题或有功能建议，可[提交 Issue](https://github.com/MellowbitStudio/Peeka/issues)。请附上 macOS 版本、Peeka 版本、文件格式、复现步骤和预期行为。截图或不含敏感信息的小型样本有助于排查预览问题。

也可发送邮件至 [support@mellowbit.studio](mailto:support@mellowbit.studio)。

## 关于本仓库

这是由 [Mellowbit Studio](https://mellowbit.studio/peeka) 维护的 Peeka 产品介绍与反馈仓库，用于提供产品信息和公开文档。**本仓库不包含应用源码。**
