# 魔光审片工具（引力魔方-审片工具）官方发布仓库

> 本仓库仅用于客户端在线自动更新分发（`latest.json` 与 Release 更新包），不含源码与业务数据。

- 最新版本：`v2.2.1`（发布类型：轻量热补丁（无需重装），兼容最低底座：`v2.0.0`）
- 发布历史页：https://github.com/sanwu8687/moguang-review-releases/releases
- 更新清单：`https://raw.githubusercontent.com/sanwu8687/moguang-review-releases/main/latest.json`

## 轻量热补丁（v2.2.1）

- 补丁直链：[moguang-review-patch-v2.2.1.zip](https://github.com/sanwu8687/moguang-review-releases/releases/download/v2.2.1/moguang-review-patch-v2.2.1.zip)（894.0 KB）
- 国内加速：[国内镜像加速](https://gh-proxy.com/https://github.com/sanwu8687/moguang-review-releases/releases/download/v2.2.1/moguang-review-patch-v2.2.1.zip)
- SHA256：`1f39c1a02397ed5598f3ce9ec826cddcc8b4c76b5c1229db0f3fc113690b1c38`

### 更新说明

v2.2.1 外语字幕翻译、GPU 提速与画面质检精度升级：
1) 新增外语短剧 SRT 字幕自动匹配、翻译与画面叠加：默认内置百度翻译 API（支持限额/异常自动切换免费接口兜底），按文件名/集数自动绑定视频，支持直接在视频画面上拖动字幕位置、滚轮调节字号及切换双语/仅译文/仅原文/隐藏（批注截图自动隔离不入图）；
2) 画面质检接入 GPU 硬件解码（NVIDIA NVDEC/D3D11VA 自动回退 CPU）并修复 RapidOCR 多集并发线程争抢，新增「日常交片快检 / 全量深度检测」预设；
3) 显著降低高噪声画面误报：修正红衣/暖光误报紫屏花屏，过滤淡入淡出与线性叠化转场误报夹帧；
4) 新增非编时间线标记导出（DaVinci Resolve EDL / Premiere Pro CSV）与非破坏性批量音视频响度/规格修复能力，并同步开放 23 项 MCP AI 审片接口。
