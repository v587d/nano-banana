# 🍌 NanoBanana — Gemini 图片生成 Skill（AI Agent 用）

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-OpenCode-brightgreen.svg)](https://github.com/opencode-ai/opencode)

通过浏览器自动化使用 **Google Gemini** 生成图片 —— **无需 API Key**。NanoBanana 通过 MCP Server 驱动 Chrome，自动完成全流程：打开 Gemini → 输入提示词 → 等待生成 → 提取 blob URL。

> **一句话**：在 OpenCode 输入 `/nano-banana 你的提示词`，拿到 blob URL。完事。

---

## 🎯 为什么选 NanoBanana？

| | 需要 API Key | 图片生成 | 费用 |
|---|---|---|---|
| **Gemini API** | 是 | 需单独开通计费 | 按量付费 |
| **Midjourney** | 需订阅 | 仅限 Discord | $10-30/月 |
| **DALL·E** | 是 | 有频率限制 | 按量付费 |
| **NanoBanana** | ❌ | 通过 Google 账号（免费额度） | 免费 |

NanoBanana 使用你现有 Google 账号的免费 Gemini 配额（免费版约 20 张/天）—— 无需 API Key，无需配置计费，无需订阅。

---

## 🎬 演示

[![NanoBanana 演示](http://mmbiz.qpic.cn/sz_mmbiz_jpg/ia7XX5XENN4yfkbJK6aywiacULpVZWRXLgXq6KDY7iaD9SDibPicu9pvpQHfBftqNGhL6lQEDSPaqJVcb8siahJM7sIpchN8VkC9XUZqbZojYjVBE/0?wx_fmt=jpeg)](http://mpvideo.qpic.cn/0bc3cqc7oaafoianodz36vvfkfgd64kal5ya.f10002.mp4?dis_k=8848d4555795623c13b021d9129e7c93&dis_t=1782876230&play_scene=10600&auth_info=RcTbzuoDFHhMhrKi5gpcRBZVJWwYU0ghdipQOEhVOVl9I2ZOQAY8eA==&auth_key=67ce6a75ad17eaf186f31e974a93f3a7)

> 点击上方预览图观看完整演示视频

---

## ✨ 功能特性

- **零 API Key** — 使用你的 Google 登录态即可
- **一句话生成** — `/nano-banana 一张赛博朋克城市的夜景`
- **全自动浏览器操作** — 无需手动点击、复制粘贴
- **Blob URL 输出** — 直接返回图片 URL，无需 OS 层文件处理
- **内置 Prompt 工程** — Skill 自动将你的自然语言润色为高质量 Gemini prompt
- **双语支持** — 中英文 prompt 均可
- **健壮的错误处理** — 登录检测、超时恢复、无痕/后台标签页回退

---

## 📋 前置条件

### 1. Google Chrome

安装最新版 [Google Chrome](https://www.google.com/chrome/)。

### 2. Chrome MCP Server

一个能将 Chrome DevTools Protocol 暴露给 AI Agent 的 MCP 服务器。推荐使用官方版本：

#### 方案 A：Google 官方 Chrome DevTools MCP *(推荐)*

```bash
# 无需手动安装 — 直接在 Agent 中配置即可：
```

**仓库地址**：[ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)  
**Star 数**：44k+ | **维护方**：Google Chrome DevTools 团队  
**npm**：[`chrome-devtools-mcp`](https://www.npmjs.com/package/chrome-devtools-mcp)

#### 方案 B：社区 Chrome MCP Server

测试说明：NanoBanana 在 OpenCode 中使用名为 `chrome-mcp-server` 的 MCP 服务器进行开发和测试。另一个社区实现可供参考：

**仓库地址**：[syedazharmbnr1/chrome-mcp-server](https://github.com/syedazharmbnr1/chrome-mcp-server)

> ⚠️ **注意**：两种方案均可使用。本 Skill 使用的是标准 Chrome DevTools Protocol 操作（导航、DOM 访问、JS 执行、点击/键盘事件）—— 任何暴露这些能力的 MCP 服务器都兼容。欢迎贡献者测试并报告不同 MCP 服务器实现的兼容性！

### 3. Google 账号

使用前，**提前**在 Chrome 中登录 Google 账号：

1. 打开 Chrome
2. 访问 [`https://gemini.google.com/app`](https://gemini.google.com/app)
3. 登录你的 Google 账号
4. 保持浏览器打开（MCP 服务器会连接到此实例）

> 💡 **提示**：提前手动打开 Gemini 可以避免 Skill 处理登录流程的各种麻烦。

---

## 🚀 安装

### OpenCode 用户

1. 确保 `chrome-mcp-server`（或 `chrome-devtools-mcp`）已在 OpenCode `config.json` 中配置：

```json
{
  "mcpServers": {
    "chrome-mcp-server": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

2. 将 `nano-banana` skill 文件夹复制到 OpenCode skills 目录：

```
~/.config/opencode/skills/nano-banana/
  ├── SKILL.md          # Skill 实现
  ├── README.md         # 英文文档
  ├── README_zh.md      # 你正在读的中文文档
  └── references/
      └── selectors.md  # Gemini UI DOM 选择器参考
```

3. 重启 OpenCode（或重新加载 skills）。

4. 打开 Chrome，访问 `https://gemini.google.com/app`，登录。

5. 在 OpenCode 中输入：`/nano-banana 生成一张日落时分山峦叠嶂的风景图`

---

## 📖 使用方法

### 基础用法

```
/nano-banana generate an image, city at night
```

### 详细 Prompt

```
/nano-banana a cyberpunk Tokyo alleyway at midnight, neon kanji signs reflecting
in rain puddles, steam rising from street vents, a solitary figure in a translucent
raincoat, cinematic low-angle shot, volumetric lighting, blade runner aesthetic, 16:9
```

### 中文 Prompt

```
/nano-banana 生成一张赛博朋克风格的东京夜景图片，霓虹灯倒映在雨水中，
蒸汽从街边排气口升起，电影级低角度广角镜头，体积光，银翼杀手美学，16:9
```

### 执行流程

1. NanoBanana 检查 Chrome 是否已在 Gemini 页面
2. 构造优化后的 prompt（添加风格、构图、相机参数等指令）
3. 通过浏览器自动化将 prompt 输入 Gemini
4. 等待图片生成（通常 15-60 秒）
5. 从 Gemini 的 `<generated-image>` 元素中提取 blob URL
6. 返回 blob URL（如 `blob:https://gemini.google.com/<uuid>`）

---

## 🎨 Prompt 工程指南

NanoBanana 内置了完整的 Prompt 工程指南（详见 `SKILL.md`）。核心原则速查：

| 原则 | 差 | 好 |
|---|---|---|
| **极度具体** | `fantasy armor` | `ornate elven plate armor, etched with silver leaf patterns, falcon-wing pauldrons` |
| **叙事描述** | `cat, cute, sitting` | `a fluffy orange tabby cat sitting regally on a velvet cushion, morning light streaming through a window` |
| **摄影术语** | `take a photo` | `85mm portrait lens, f/1.8, shallow depth of field, golden hour` |
| **宽高比** | *(未指定)* | `16:9` / `1:1` / `9:16` |
| **正向描述** | `no cars, no rain` | `an empty sun-drenched road with clear blue sky` |

查看完整 [Prompt 工程指南](SKILL.md#nanobanana-prompt-工程指南)，包含 10 维度 prompt 构造公式。

---

## 🔧 常见问题排查

| 问题 | 原因 | 解决方法 |
|---|---|---|
| 提示"Sign in" | 登录态过期 | 在 `gemini.google.com` 手动登录，然后重试 |
| 图片始终不出现（>180秒） | 生成超时 | 检查 Gemini 页面错误信息；用更简单的 prompt 重试 |
| "Image Generation Limit Reached" | 当日额度用尽 | 等待次日重置，或更换 Google 账号 |
| 输入框无法填充 / prompt 未提交 | TrustedHTML 限制 | 已通过 `textContent` + `createElement` 方式修复 |
| blob URL 存在但图片不显示 | Gemini 标签页在后台（尤其无痕窗口） | 切换到 Gemini 标签页触发渲染，或直接打开 blob URL |
| Chrome 无响应 | MCP 服务器连接断开 | 重启 Chrome 和 MCP 服务器 |

---

## 🏗️ 架构

```
┌──────────────┐     ┌──────────────────┐     ┌─────────────┐     ┌──────────┐
│   OpenCode   │────▶│  Chrome MCP      │────▶│   Chrome    │────▶│  Gemini  │
│   (Agent)    │     │  Server (CDP)    │     │  (Browser)  │     │  (.com)  │
└──────────────┘     └──────────────────┘     └─────────────┘     └──────────┘
       │                      │                      │                   │
       │  /nano-banana        │  chrome_navigate()   │  gemini.google.   │
       │  "prompt"            │  chrome_javascript()  │  com/app          │
       │                      │  chrome_click_element()│                  │
       │                      │  chrome_read_page()   │                  │
       ▼                      ▼                      ▼                   ▼
  SKILL.md              MCP Tools              DOM/JS Engine      Image Generation
  (指令集)               (stdin/stdout)         (CDP Protocol)     (Gemini Model)
```

---

## 🤝 参与贡献

欢迎贡献！以下方向尤其需要帮助：

- **新 Agent 平台适配**：目前仅在 OpenCode 上测试。欢迎在 Claude Code、Cursor、Windsurf 等平台测试。
- **选择器维护**：Google 频繁更新 Gemini UI，帮助保持 DOM 选择器最新。
- **Prompt 工程**：分享你发现的最佳 prompt 模式和魔法关键词。
- **错误恢复**：改进边缘情况的处理（网络问题、频率限制、UI 变更）。

### 如何贡献

1. Fork 并 clone 仓库
2. 在你自己的 OpenCode 环境中测试修改
3. 更新选择器或 prompt 逻辑
4. 提交 PR，说明修改内容及原因

---

## 📄 许可证

MIT — 详见 [LICENSE](LICENSE)。

---

## 🙏 致谢

- **Google Gemini** — 提供免费图片生成能力
- **Chrome DevTools MCP** — [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)，Chrome 团队官方出品
- **OpenCode** — NanoBanana 诞生的 Agent 平台
- **社区选择器来源** — [kvenux/gemini-image](https://github.com/kvenux/gemini-image)、[schobiDotDev/geminikit](https://github.com/schobiDotDev/geminikit) 等

---

*Made with 🍌 for the AI agent community*
