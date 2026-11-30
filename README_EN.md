# 🚀 21306.top

> ZMH's Personal Project Showcase · Open Source Tools · Student Newspaper · Online Experiments

[![Project Status](https://img.shields.io/badge/Status-Active-success?style=flat-square&logo=github)](https://github.com/TechBeet/21306.top)
[![License](https://img.shields.io/badge/License-AGPL--3.0-blue?style=flat-square&logo=gnu)](LICENSE)
[![Last Update](https://img.shields.io/badge/Last_Update-Nov_30,_2026-brightgreen?style=flat-square&logo=calendar)](README_EN.md)

[English](README_EN.md) | [中文](README.md)

---

## 📖 About

**21306.top** is TechBeet（ZMH）'s personal project showcase and open-source tools website, as well as the publishing platform for the "Chinese Language Class 6 Group 5" student newspaper. Main contents include:

- **Open Source Project Index** — ClassIn-DL, FlowLens, LlamaUI, Blender plugin Chinese localization, PCL-OpenCN
- **Online Utilities and Experiments** — Analog Clock, WebGL Mandelbulb performance test
- **Three-Dimensional Archaeological Reconstruction** — Parametric modeling and structural disassembly of five ancient Chinese vessel types
- **Student Newspaper Platform** — Version index, image drafts and PDF export

Built entirely with frontend technologies, requiring no backend, deployable to any static hosting platform (e.g., GitHub Pages).

---

## ✨ Features

| Module | Path | Description |
|--------|------|-------------|
| 🏠 **Homepage** | `/` | Project showcase & tool navigation, supports light/dark theme toggle |
| 📹 **ClassIn-DL** | GitHub | Course video parser and downloader (Rust · Iced, v1.0.2) |
| 🔍 **FlowLens** | GitHub | Windows proxy-free HTTP/HTTPS packet capture and debugging tool (Rust) |
| 🦙 **LlamaUI** | GitHub | LLM local deployment desktop console (Rust · Tauri 2, archived) |
| 🎨 **Blender ZH** | GitHub | Chinese localization collection for 7 Blender plugins |
| 🧱 **PCL-OpenCN** | GitHub | Minecraft launcher community branch (VB.NET, v2.99.0.1) |
| ⏱️ **Analog Clock** | `/clock/` | Fullscreen analog clock with responsive scaling and fullscreen button |
| ⚡ **Toadstool Benchmark** | `/vsbm/` | WebGL Mandelbulb renderer to test device GPU performance |
| ⛵ **Chinese Ancient Vessel Fleet** | `/ship/` | Five vessel types Three.js reconstruction, disassembly view and HUD annotations |
| 📰 **Mysterious Newspaper** | `/np/` | Newspaper version index, with v1 / v2 / Zhang Kangyou group entries |
| 💖 **Sponsor** | `/Sponsor/` | 15 cryptocurrency donation addresses (one-click copy) |
| 🚧 **404 Page** | `/404.html` | Custom terminal-style error page |
| 🚧 **Fujian Line** | `/train/` | Private page (not indexed, accessible only by direct URL) |

---

## 🗂️ Project Structure

```
21306.top/
├── index.html                  # Homepage (project showcase + tool entry + theme toggle)
├── 404.html                    # 404 error page
├── favicon.ico                 # Site icon
├── CNAME                       # Custom domain (21306.top)
├── LICENSE                     # AGPL-3.0 full text
├── README.md                   # Project documentation (Chinese)
├── README_EN.md                # Project documentation (English)
├── robots.txt                  # Crawl rules (fully open, only /train/ disallowed; declares Sitemap)
├── sitemap.xml                 # Sitemap (9 pages + image index)
│
├── clock/                      # Analog clock module
│   └── index.html
├── vsbm/                       # Toadstool WebGL Benchmark (Mandelbulb renderer)
│   └── index.html
├── ship/                       # Ancient vessel Three.js reconstruction
│   └── index.html
├── Sponsor/                    # Sponsorship page
│   └── index.html
├── np/                         # Student Newspaper
│   ├── index.html              # Newspaper index (version navigation)
│   ├── v1/
│   │   └── index.html          # v1: Campus Daily · Sports & Health Special
│   ├── v2/
│   │   ├── index.html          # v2: Lingyun Zhufeng (dual-page A4 landscape)
│   │   ├── 这是一张图.jpg       # Sports mock exam scene
│   │   └── 这又是一张图.jpg     # Physical fitness test preparation scene
│   ├── 张坤洋组/
│   │   ├── index.html
│   │   ├── 0001.png … 0012.jpeg（含 0002-修改中.png / 0007-修改中.png / 0009-导出.png）
│   │   ├── 标题.png
│   │   ├── 配图.png
│   │   └── 红黄色报纸风复古城市快报海报（竖版）.pdf
│   └── old/                    # 44 historical version snapshots
│       └── v0001-20261007132222.html … v0044-20261011171803.html
│
├── train/                      # Private page (not indexed, direct URL only)
│   └── index.html
├── _docs/                      # Technical documentation (not indexed)
│   ├── README.md               # Documentation index
│   └── 全部船体规划.md           # Five vessel modeling data and deterministic boundaries
```

### Naming Conventions

- Resource directories and file names retain the original Chinese naming (e.g., `np/张坤洋组/`, `np/v2/这是一张图.jpg`), without English transliteration. Relative and absolute references in historical snapshots remain valid as-is.
- Internal technical documentation is unified under `_docs/`.
- `np/old/` preserves 44 historical version snapshots for reference and comparison.

---

## 📰 Student Newspaper

### Design Philosophy

- A4 landscape (297mm × 210mm) actual paper ratio, CSS zoom responsive to screen width
- Classic newspaper layout: double-line masthead, two-column text, KaiTi bylines, Songti body
- Native print support (`@media print` + `@page size: A4 landscape`)
- Fonts loaded via Google Fonts, subresource-split for fast first paint

### Version History

| Version | Title | Date | Description |
|---------|-------|------|-------------|
| v1 | Campus Daily · Sports & Health Special | 2026-10-08 | Issue 001, four articles |
| v2 | Lingyun Zhufeng | 2026-10-09 | Dual-page A4 with inline images, dispatch section, reporter credits, full layout upgrade |
| Zhang Kangyou group | City Report Poster | — | 12 comic panels + vertical poster PDF |
| old | Historical snapshots | 2026-10-07 to 2026-10-11 | 44 version snapshots |

---

## 🔍 Crawling, Indexing & SEO

Search-engines and AI crawlers: fully open strategy:

| Item | Configuration |
|------|---------------|
| `robots.txt` | Single `User-agent: *` group: `Allow: /`, only `Disallow: /train/`; no Crawl-delay; Sitemap declared at the end |
| `sitemap.xml` | Lists 9 pages (home, ship, np, np/v1, np/v2, np/张坤洋组, clock, vsbm, Sponsor) plus image sitemap entries for `np/v2` and `np/张坤洋组`; Chinese paths are percent-encoded per RFC 3986 |
| Page-level | Each page declares `<link rel="canonical">` and `<meta name="robots" content="index, follow, max-image-preview:large">`; `404.html` is `noindex, follow` |
| Private page | `/train/` is kept out of every index: `Disallow: /train/` in `robots.txt`, page has `noindex, nofollow, noarchive, nosnippet, noimageindex`, absent from `sitemap.xml`, no homepage entry — reachable only by typing the URL |
| Consistency | Both bound domains (`21306.top`, `www.21306.top`) share the same source station; canonical unified to `https://21306.top/`, avoiding duplicate content |

---

## 🚀 Quick Start

### Local Preview

```bash
# Clone the repository
git clone https://github.com/TechBeet/21306.top.git
cd 21306.top

# Serve with any static server
python -m http.server 8080
# or
npx serve .
```

### Deployment

Pure static site — upload all files to the web root directory. If changing the domain, update canonical / Open Graph addresses on all pages.

---

## 🤝 Contributions

Contributions are welcome! Please feel free to submit Issues and Pull Requests.

1. Fork this repository
2. Create a feature branch (`feature/description`)
3. Commit your changes
4. Push to the branch
5. Submit a Pull Request

---

## 📄 License

This project is distributed under the **AGPL-3.0** license (GNU Affero General Public License v3). See the [LICENSE](LICENSE) file for details (SPDX identifier: `AGPL-3.0-only`).

Third-party resources follow their original licenses:

| Resource | License |
|----------|---------|
| Three.js | MIT |
| Google Fonts（Fira Code、Ma Shan Zheng、Noto Serif SC） | SIL Open Font License 1.1 |
| `np/` student newspaper images and text | Copyright belongs to the original authors; unauthorized reproduction is prohibited |

---

## 🔗 Related Links

- GitHub Homepage: [github.com/TechBeet](https://github.com/TechBeet)
- This Repository: [github.com/TechBeet/21306.top](https://github.com/TechBeet/21306.top)
- Site Address: [https://21306.top](https://21306.top)

<div align="right">
  <strong>Last Updated:</strong> Nov 30, 2026
</div>
