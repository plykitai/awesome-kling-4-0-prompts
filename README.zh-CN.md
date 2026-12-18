# Kling 4.0 精选提示词与实战工作流

[English](README.md) | [简体中文](README.zh-CN.md)

Kling 4.0 支持文生视频、图生视频、首尾帧过渡与多镜头叙事，可输出 5 秒或 10 秒成片，提供默认 720p 与 1080p 分辨率以及 16:9、9:16、1:1、21:9 四种画幅。单次 提交前以编辑器实时报价为准，提交前实时显示准确报价，新账号附赠 120 体验积分，成片默认私有且技术失败全额自动退分。

- **Plykit 对应页面**：https://plykit.ai/zh/kling-4-0?utm_source=github&utm_medium=readme&utm_campaign=option_a_model_repo
- **状态 / 模式**：`text-to-video, image-to-video`
- **积分与计费说明**：每次生成前在 Plykit 工作台实时展示预估积分（支持 5 秒 / 10 秒 720p 与 1080p；技术或安全拦截失败 100% 自动退还积分）。

> 提示：在 iOS 应用内浏览器（WebView）中打开时，请切换至 Safari / Chrome 或使用邮箱验证码登录。

## 已验证提示词索引（共 4 条）

| ID | 提示词标题 | 模式 | 文件 |
|---|---|---|---|
| `kling-4-0-qs-1` | 高速 FPV 穿行 | `text-to-video` | [查看提示词](prompts/kling-4-0-qs-1.md) |
| `kling-4-0-qs-2` | 静帧缓推特写 | `image-to-video` | [查看提示词](prompts/kling-4-0-qs-2.md) |
| `kling-4-0-qs-3` | 首尾帧定锚转场 | `first-last-frame` | [查看提示词](prompts/kling-4-0-qs-3.md) |
| `kling-4-0-qs-4` | 三段式商业短片 | `multi-shot` | [查看提示词](prompts/kling-4-0-qs-4.md) |

## Agent Skill

面向 AI 助手的精简规格与边界说明见 [`skills/kling-4-0/SKILL.md`](skills/kling-4-0/SKILL.md)。

## 能力边界与独立声明

提交前请在 Plykit 工作台核对当前模式、时长与分辨率的实时积分报价；如需 3–45 秒草稿升清工作流，请使用 /kling-4-5。

Plykit 为独立多模型在线平台，与 Kuaishou 无隶属或官方背书关系。署名或反馈请联系 `hello@plykit.ai`。
