# Changelog

## v2.1.0 — Blob URL Revolution (2026-07-01)

### 🚀 Breaking Change: Download → Blob URL

The image delivery mechanism has been completely overhauled. Instead of clicking the download button and searching the local filesystem for saved files, NanoBanana now extracts the blob URL directly from Gemini's `<generated-image>` element.

**Before:** click download → wait → search Downloads folder → return file path  
**After:** query `<generated-image> img` → return `blob:https://gemini.google.com/<uuid>`

### Why

The download-based approach had three failure modes that blob URLs solve:

| Problem | Root Cause | Solution |
|---------|-----------|----------|
| Windows "Save As" dialog blocks download | Chrome setting "Ask where to save" | Blob URL needs no OS interaction |
| `chrome_handle_download` times out | Download stuck waiting for user input on dialog | No download, no timeout |
| File not found after download | Unknown save location / incognito profile path | Blob URL is self-contained |

### ✨ New Features

- **Blob URL extraction**: `querySelector('generated-image img')` returns the blob URL directly
- **ScrollIntoView for lazy loading**: Gemini images use `loading="lazy"` — added `scrollIntoView` to trigger rendering before reading `naturalWidth`
- **chrome_switch_tab activation**: Chrome throttles background tab rendering; now explicitly switches to Gemini tab before polling
- **5-retry fallback with URL return**: If blob URL exists but image won't render locally (e.g., incognito window in background), returns URL anyway after 5 retries

### 📝 SKILL.md Changes

- **Core Principle**: "download to local, return file path" → "extract blob URL, return URL"
- **Step 5 (Polling)**: Detection target changed from download button to `<generated-image> img[src^="blob:"]`; added retry counter with user intervention at 5 retries
- **Step 6 (Download)**: Completely rewritten — now a single `querySelector` call
- **Error Handling**: Removed download-related errors; added incognito background tab scenario
- **All 5 Usage Examples**: Updated end-of-flow from file path to blob URL

### 🔧 Bug Fixes

- Fixed `naturalWidth` always 0 due to `loading="lazy"` — added `scrollIntoView({ block: 'center' })`
- Fixed image never loading when Gemini tab is in background — added `chrome_switch_tab`
- Fixed infinite retry when incognito window can't be brought to foreground — capped at 5 retries, returns URL anyway

---

## v2.0.0 — Initial Release (2026-06-08)

- First public release
- Full browser automation pipeline via Chrome MCP Server
- Comprehensive Prompt Engineering Guide (10-dimension formula)
- TrustedHTML workaround (`textContent` + `createElement`)
- Error handling: login detection, timeout recovery, download fallback
- Multi-language support (EN / ZH)
