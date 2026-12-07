# Changelog

## v1.1.2 (2026-12-07)

- **优化**：在 `metadata.yaml` 补充插件市场分类（`category: 工具`）与搜索标签（`tags`），方便在 AstrBot 插件市场分类浏览与检索。

## v1.1.1 (2026-12-05)

- **修复**：收紧 `BaseParser.extract_links_from_event` 与 `BilibiliParser.extract_links_from_event` 对 `raw_message` 的扫描范围，仅读取当前消息段并忽略 NapCat / OneBot 底层 `raw` / `records` / `replyElement` 等引用字段，彻底避免引用旧解析结果发画图指令或群聊回复时重复触发解析（不影响正常链接与 QQ 分享卡片解析）。

## v1.1.0 (2026-12-04)

- **新增**：`media.cover_switches`（「各平台发送封面图」）配置项，支持按平台独立开关封面图发送（覆盖抖音、Bilibili、小红书、微博、微信公众号）。
- **优化**：将视频 / 番剧 / 直播 / 公众号文章的封面图逻辑与图集 / 动态正文配图逻辑（`media.image_switches`）解耦：
  - Bilibili 视频 / 番剧 / 直播封面不再强行归入 `images`，关闭封面图开关后不影响动态与专栏正文配图；
  - 抖音视频链接支持通过封面图开关独立发送视频封面图（可单发封面图，也可与视频一同发送）；
  - 微信公众号文章封面图统一归入 `cover_switches.wechat` 控制（默认开启）。
- **重构**：将 `parsers/xiaoheihe_signing.py` 合并进 `parsers/xiaoheihe.py`，保持各平台解析器均为单文件结构；手动解析指令同时支持 `Bilibili解析`。

## v1.0.3

- 修复 Bilibili 无文案动态、知乎回答重复匹配、小红书状态解析与链接尾部中文标点捕获问题。

## v1.0.2

- 修复抖音页面改版导致无法解析的问题，接入 Feed 接口并增加爬虫 SSR 兜底。

## v1.0.1

- 修复引用旧解析结果消息时被重复触发解析的问题。

## v1.0.0

- 黄瓜解析器初始版本，支持抖音、Bilibili、小红书、贴吧、微博、微信、小黑盒、知乎自动解析。
