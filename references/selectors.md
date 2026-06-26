# Gemini UI — DOM 选择器参考

本文档汇总了 `gemini.google.com` 的已知 DOM 选择器，用于 Chrome MCP 浏览器自动化。

> **警告**：Google 频繁更新 Gemini UI。以下选择器可能随时失效。当主选择器不工作时，使用 `chrome_read_page` 重新探测页面结构。

---

## 1. 输入框

| 优先级 | 选择器 | 类型 | 说明 |
|--------|--------|------|------|
| ★★★ | `.ql-editor` | CSS | Quill 富文本编辑器（最常用） |
| ★★★ | `div[contenteditable="true"][role="textbox"]` | CSS | 通用 contenteditable 输入区 |
| ★★ | `.ql-editor[aria-label="Enter a prompt here"]` | CSS | 英文界面 aria-label |
| ★★ | `.ql-editor[aria-label="为 Gemini 输入提示"]` | CSS | 中文界面 aria-label |
| ★☆ | `rich-textarea .ql-editor` | CSS | 嵌套在 rich-textarea 中 |
| ★☆ | `div.ql-editor.textarea.new-input-ui p` | CSS | 内部段落元素 |

**推荐输入方式**：
```javascript
// 用 JS 直接设置，绕过富文本编辑器限制
const editor = document.querySelector('.ql-editor');
editor.innerHTML = '<p>YOUR_PROMPT</p>';
editor.dispatchEvent(new Event('input', { bubbles: true }));
```

---

## 2. 发送/提交按钮

| 优先级 | 选择器 | 说明 |
|--------|--------|------|
| ★★★ | `button[data-testid="send-button"]` | 最稳定的 test-id 选择器 |
| ★★★ | `Keyboard: Enter` | 在输入框中直接按 Enter |
| ★★ | `button[aria-label*="Send"]` | aria-label 模糊匹配 |
| ★★ | `[data-mat-icon-name="send"]` | Angular Material 图标 |
| ★☆ | `button.mat-mdc-icon-button.send-button` | Material Design 按钮类名 |

---

## 3. 图片下载按钮

图片生成完成后，以下任一信号表示可以下载：

| 优先级 | 选择器 | 说明 |
|--------|--------|------|
| ★★★ | `mat-icon[fonticon="download"]` | 跨语言稳定（Material icon font） |
| ★★★ | `[data-test-id="download-generated-image-button"]` | 自定义 Web Component |
| ★★ | `download-generated-image-button` | 自定义元素标签 |
| ★★ | `button:has(mat-icon[fonticon="download"])` | 包含下载图标的按钮 |
| ★☆ | `[data-mat-icon-name="download"]` | Angular Material 图标名 |
| ★☆ | `.google-symbols[data-mat-icon-name="download"]` | Google Symbols 字体图标 |

---

## 4. 生成图片元素

| 优先级 | 选择器 | 说明 |
|--------|--------|------|
| ★★★ | `img[src*="googleusercontent.com"]` | Google CDN 图片 URL |
| ★★★ | `img[src*="lh3.google"]` | 备用 Google CDN |
| ★★ | `generated-image` | 自定义 Web Component（新版 UI） |
| ★★ | `.generated-image-container` | 图片容器类名 |
| ★☆ | `generated-image img` | 嵌套在 Web Component 中的 img |

**提取图片 URL 的 JS**：
```javascript
const img = document.querySelector(
  'generated-image img, img[src*="googleusercontent.com"], .generated-image-container img'
);
return img ? img.src : null;
```

---

## 5. 登录状态检测

| 信号 | 选择器 | 含义 |
|------|--------|------|
| 已登录 | `img[aria-label*="Google Account"]` | 有 Google 头像 |
| 已登录 | `img[src*="googleusercontent.com/a/"]` | Google 账号头像 URL |
| 已登录 | `.ql-editor` 或 `[contenteditable="true"]` 存在 | 输入框可见 |
| 未登录 | `a[href*="accounts.google.com"]` | 有登录链接 |
| 未登录 | 包含 "Sign in" 文本的按钮 | 需要登录 |

---

## 6. 错误/状态信息

| 现象 | 检测方式 | 含义 |
|------|---------|------|
| "Can't create it right now" | `chrome_read_page` 查找文本 | 认证/网络问题 |
| "Image Generation Limit Reached" | `chrome_read_page` 查找文本 | 日限额已满 |
| "Something went wrong" | 页面错误提示 | 通用错误 |
| 无下载按钮超时 | 180 秒内无变化 | 生成失败或超时 |

---

## 7. 其他 UI 元素

| 用途 | 选择器 |
|------|--------|
| 点赞 | `mat-icon[fonticon="thumb_up"]` |
| 点踩 | `mat-icon[fonticon="thumb_down"]` |
| 分享 | `[aria-label*="Share image"]` |
| 复制 | `copy-button`（自定义元素） |
| 增强下载 | `[data-test-id="download-enhanced-image-button"]` |

---

## 8. 选择器退化策略

当主要选择器无效时，按以下顺序尝试：

1. **页面快照**：`chrome_read_page(filter="interactive")` → 从无障碍树中人工识别新元素
2. **JS 通用查询**：
   ```javascript
   // 查找所有按钮
   [...document.querySelectorAll('button')].map(b => ({
     text: b.textContent?.trim().slice(0, 30),
     aria: b.getAttribute('aria-label'),
     testid: b.getAttribute('data-testid')
   }))
   ```
3. **截图分析**：`chrome_screenshot` → 视觉确认 UI 布局
4. **控制台检查**：`chrome_console` → 查看是否有 JS 错误

---

## 参考来源

这些选择器汇总自以下开源项目（截至 2026-06）：

- [kvenux/gemini-image](https://github.com/kvenux/gemini-image) — Claude Code Playwright MCP skill
- [schobiDotDev/geminikit](https://github.com/schobiDotDev/geminikit) — TypeScript Playwright 库
- [AIkaptan/gemini-image-gen-automation](https://github.com/AIkaptan/gemini-image-gen-automation) — Python Selenium
- [WJZ-P/gemini-skill](https://github.com/WJZ-P/gemini-skill) — CDP 下载流水线
- [Nagi-ovo/gemini-voyager](https://github.com/Nagi-ovo/gemini-voyager) — Chrome Extension
- [1n0xtik/browser2api](https://github.com/1n0xtik/browser2api) — Playwright + CDP
- [redf0x1/camofox-browser](https://github.com/redf0x1/camofox-browser) — CamoFox 浏览器
