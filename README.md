# 魔光审片工具（引力魔方-审片工具）官方发布仓库

> 本仓库仅用于客户端在线自动更新分发（`latest.json` 与 Release 更新包），不含源码与业务数据。

- 最新版本：`v2.2.2`（发布类型：轻量热补丁（无需重装），兼容最低底座：`v2.0.0`）
- 发布历史页：https://github.com/sanwu8687/moguang-review-releases/releases
- 更新清单：`https://raw.githubusercontent.com/sanwu8687/moguang-review-releases/main/latest.json`

## 轻量热补丁（v2.2.2）

- 补丁直链：[moguang-review-patch-v2.2.2.zip](https://github.com/sanwu8687/moguang-review-releases/releases/download/v2.2.2/moguang-review-patch-v2.2.2.zip)（897.1 KB）
- 国内加速：[国内镜像加速](https://gh-proxy.com/https://github.com/sanwu8687/moguang-review-releases/releases/download/v2.2.2/moguang-review-patch-v2.2.2.zip)
- SHA256：`aa4573f6b81bf59c263105ec0192c6abe7e8ca6e49d2122fa010c2575f45e1da`

### 更新说明

v2.2.2 外语字幕 DeepSeek 翻译增强：
1) 新增 DeepSeek AI 翻译引擎（支持小语种与短剧口语，自动复用「LLM 智能汇总」DeepSeek 配置或环境变量）；
2) 当百度翻译遇到不支持语种（58001）、限额异常（54004）或静默原样返回未译出文本时，优先自动切换 DeepSeek 精准补翻（再降级免费接口），并扩充马来语/菲律宾语/印地语/缅甸语/高棉语等海外短剧语种；
3) 桌面端「外语字幕」弹窗新增 DeepSeek 密钥、模型选择与连接测试，MCP bind_and_translate_subtitles 同步开放 DeepSeek 参数。
