# 琉璃新年 · Glass NYE

> 液态玻璃风跨年倒计时网站 —— 一起倒数，迎接新的一年
> A liquid-glass New Year countdown web app — count down together to the new year.

## 简介 / Introduction

### 中文
「琉璃新年」是一个单文件跨年主题网站，采用液态玻璃（Liquid Glass）视觉风格：磨砂玻璃卡片、流光高光与极光背景交相辉映。核心功能包括精确到秒的跨年倒计时（支持 7 个城市时区切换）、零点自动触发的烟花庆典与新年祝福、新年签抽签、许愿墙、跨年海报一键生成等。时间来源可在「本地设备时间」与「网络服务器校时」之间一键切换，校时失败自动降级并提示。全站响应式适配移动端，支持低动效模式与手动音效开关。

### English
**Glass NYE** is a single-file New Year themed website featuring a *liquid glass* visual style — frosted-glass cards, glossy highlights and an aurora backdrop. Its core features include a second-precision countdown (switchable across 7 city time zones), an automatic fireworks celebration and greeting at midnight, a New Year fortune draw, a wish wall, and one-click generation of a New Year poster. The time source can be toggled between the *local device clock* and *network server calibration*, with automatic fallback on failure. The site is fully responsive, with a low-motion mode and a manual sound toggle.

## 功能特性 / Features

| 中文 | English |
|---|---|
| 🕐 精确到秒的跨年倒计时（7 个时区可切换） | Second-precision countdown (7 switchable time zones) |
| 🎆 零点自动触发烟花庆典与全屏祝福 | Auto fireworks & full-screen greeting at midnight |
| 🪞 液态玻璃 UI：磨砂、流光高光、极光背景 | Liquid-glass UI: frosted blur, glossy highlights, aurora backdrop |
| ⏱ 本地时间 / 服务器校时一键切换，失败自动降级 | Toggle local time / server calibration, auto fallback |
| 🧧 新年签随机抽签 | Random New Year fortune draw |
| 💫 本地许愿墙（localStorage，防 XSS） | Local wish wall (localStorage, XSS-safe) |
| 📸 Canvas 一键生成跨年海报（PNG 下载） | One-click New Year poster generation (PNG download) |
| 🔊 WebAudio 合成音效，默认静音 | WebAudio synth sound, muted by default |
| ✨ 低动效模式（含 prefers-reduced-motion 适配） | Low-motion mode (respects prefers-reduced-motion) |
| 📱 移动端响应式 | Fully responsive for mobile |

## 快速开始 / Quick Start

无需构建，直接用浏览器打开 `index.html` 即可。
No build step — just open `index.html` in a browser.

部署到 GitHub Pages / Deploy to GitHub Pages:
1. 新建仓库并上传 `index.html` / Create a repo and upload `index.html`
2. Settings → Pages → Deploy from a branch → `main` / `(root)`
3. 访问 `https://<username>.github.io/<repo>/` / Visit the URL above

## 配置 / Configuration

在 `index.html` 的 `CONFIG` 中修改 / Edit `CONFIG` in `index.html`:

```js
const CONFIG = {
  USE_LOCAL_TIME: true,   // true=本地时间 local clock, false=服务器校时 server calibration
  TIME_API_TZ: "https://worldtimeapi.org/api/timezone/", // 校时接口 time API
};
```

## 技术栈 / Tech Stack

纯原生 HTML / CSS / JavaScript（零依赖，单文件）
Vanilla HTML / CSS / JavaScript — zero dependencies, single file.

- 液态玻璃：`backdrop-filter: blur + saturate` / Liquid glass via `backdrop-filter`
- 烟花：Canvas 粒子系统 / Canvas particle fireworks
- 音效：WebAudio 合成 / WebAudio synthesized sound
- 海报：Canvas 导出 PNG / Poster via Canvas toDataURL

## 许可证 / License

MIT License
