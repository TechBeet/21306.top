# 🚀 21306.top

> TechBeet（ZMH）的开源项目枢纽 · 硬核桌面工具 · 学生报纸 · 在线实验

[![项目状态](https://img.shields.io/badge/项目状态-活跃中-success?style=flat-square&logo=github)](https://github.com/TechBeet/21306.top)
[![许可证](https://img.shields.io/badge/许可证-AGPL--3.0-blue?style=flat-square&logo=gnu)](LICENSE)
[![最后更新](https://img.shields.io/badge/最后更新-2026年11月30日-brightgreen?style=flat-square&logo=calendar)](README.md)

[English](README_EN.md) | [中文](README.md)

---

## 📖 项目简介

**21306.top** 是 TechBeet（ZMH）的个人项目展示与开源工具站点，承载「语文 6 班 5 组」学生报纸的发布平台，以及若干在线可视化实验。

站点采用纯前端技术栈构建，**零后端依赖**，可直接部署到任意静态托管平台，当前托管于自有 Web 服务器。

主要内容包括：

- **开源项目导航** — ClassIn-DL、FlowLens、LlamaUI、Blender 插件汉化、PCL-OpenCN
- **在线工具与实验** — 模拟时钟、毒蘑菇 WebGL 性能测试
- **三维考古重建** — 五艘中国古代船型的参数化建模与结构拆解
- **学生报纸平台** — 版本索引、图片稿与 PDF 导出

---

## ✨ 功能模块

| 模块 | 路径 | 说明 |
|------|------|------|
| 🏠 **主页** | `/` | 项目展示与工具导航，科幻终端风格，支持亮/暗主题切换 |
| 📹 **ClassIn-DL** | GitHub | 课程视频解析下载器（Rust · Iced，v1.0.2） |
| 🔍 **FlowLens** | GitHub | Windows 无代理 HTTP/HTTPS 抓包与调试工具（Rust） |
| 🦙 **LlamaUI** | GitHub | LLM 本地部署桌面控制台（Rust · Tauri 2，已归档） |
| 🎨 **Blender 汉化** | GitHub | 7 款 Blender 插件简体中文汉化合集（Python） |
| 🧱 **PCL-OpenCN** | GitHub | Minecraft 启动器社区分支（VB.NET，v2.99.0.1） |
| ⏱️ **模拟时钟** | `/clock/` | 全屏模拟时钟，多端自适应与全屏显示 |
| ⚡ **毒蘑菇性能测试** | `/vsbm/` | WebGL Mandelbulb 光线步进渲染，压测 GPU 性能 |
| ⛵ **中国古代船型船队** | `/ship/` | 五艘船型三维重建，可拆解查看构件与实测/推演标注 |
| 📰 **语文 5 组的神秘报纸** | `/np/` | 报纸版本索引，含 v1 / v2 / 张坤洋组三个入口 |
| 💖 **赞助支持** | `/Sponsor/` | 15 种加密货币的收款地址（一键复制） |
| 🚧 **404 页面** | `/404.html` | 自定义终端风格错误页 |
| 🚧 **福建线去程** | `/train/` | 私人页面（不进入任何索引，仅限直接输入网址访问） |

---

## 🗂️ 项目结构

```
21306.top/
├── index.html                  # 主页面（项目展示 + 工具入口 + 主题切换）
├── 404.html                    # 404 错误页面
├── favicon.ico                 # 站点图标
├── CNAME                       # 自定义域名配置（21306.top）
├── LICENSE                     # AGPL-3.0 许可证全文
├── README.md                   # 项目说明（中文）
├── README_EN.md                # 项目说明（英文）
├── robots.txt                  # 抓取规则（全站开放，仅 /train/ 被禁止；声明 Sitemap）
├── sitemap.xml                 # 站点地图（9 个页面 + 图片索引）
│
├── clock/                      # 模拟时钟
│   ├── index.html
│   └── favicon.ico
├── vsbm/                       # 毒蘑菇性能测试（WebGL Mandelbulb）
│   └── index.html
├── ship/                       # 古代船型三维重建（Three.js）
│   └── index.html
├── Sponsor/                    # 赞助支持页
│   └── index.html
├── np/                         # 学生报纸
│   ├── index.html              # 版本索引页
│   ├── v1/
│   │   └── index.html          # 第一版：校园日报 · 体育健康特刊
│   ├── v2/
│   │   ├── index.html          # 第二版：凌云逐风（双页横版 A4）
│   │   ├── 这是一张图.jpg       # 体育模拟考试现场
│   │   └── 这又是一张图.jpg     # 体测备战现场
│   ├── 张坤洋组/
│   │   ├── index.html
│   │   ├── 0001.png … 0012.jpeg（含 0002-修改中.png / 0007-修改中.png / 0009-导出.png）
│   │   ├── 标题.png
│   │   ├── 配图.png
│   │   └── 红黄色报纸风复古城市快报海报（竖版）.pdf
│   └── old/                    # 历史版本快照（44 份）
│       └── v0001-20261007132222.html … v0044-20261011171803.html
│
├── train/                      # 私人页面（不进入索引，仅限直接访问）
│   └── index.html
├── _docs/                      # 技术文档（不参与索引）
│   ├── README.md               # 文档索引
│   └── 全部船体规划.md         # 五艘船的建模数据与确定性边界
```

### 命名约定

- 资源目录与文件名保留原有的中文命名（如 `np/张坤洋组/`、`np/v2/这是一张图.jpg`），不做英文改写，历史快照中的相对与绝对引用全部原样有效。
- 内部技术文档统一放入 `_docs/`。
- `np/old/` 保留 44 份历史版本快照，供查阅与对比。

---

## 🛠️ 技术栈

| 类型 | 技术 |
|------|------|
| **前端** | HTML5 · CSS3 · Vanilla JavaScript（无框架） |
| **三维渲染** | Three.js 0.160.0 · WebGL |
| **性能测试** | WebGL 1.0 Mandelbulb 光线步进 |
| **字体** | Google Fonts（Fira Code、Ma Shan Zheng、Noto Serif SC） |
| **桌面应用** | Rust · Iced（ClassIn-DL）；Rust · Tauri 2（LlamaUI）；VB.NET（PCL-OpenCN） |
| **汉化工具** | Python（Blender 插件汉化） |
| **托管** | 静态站点托管（自有 Web 服务器） |

---

## 📰 学生报纸

### 设计理念

- 横版 A4（297mm × 210mm）真实纸媒比例，CSS 自适应屏幕宽度
- 经典报刊排版：报头双线、两栏正文、楷体署名、宋体正文
- 原生打印支持（`@media print` + `@page size: A4 landscape`）
- 字体按需分片加载，首屏极快

### 版本索引

| 入口 | 名称 | 日期 | 说明 |
|------|------|------|------|
| v1 | 校园日报 · 体育健康特刊 | 2026-10-08 | 总第 001 期，四篇文章 |
| v2 | 凌云逐风 | 2026-10-09 | 双页横版，含配图与组员通讯 |
| 张坤洋组 | 城市快报海报 | — | 12 张分镜图 + 竖版海报 PDF |
| old | 历史快照 | 2026-10-07 至 2026-10-11 | 44 份版本快照 |

---

## 🔍 抓取、索引与 SEO

面向搜索引擎与 AI 抓取，采用**全站开放**策略：

| 项目 | 配置 |
|------|------|
| `robots.txt` | 单一 `User-agent: *` 组：`Allow: /`，仅 `Disallow: /train/`；不设 Crawl-delay；声明 Sitemap |
| `sitemap.xml` | 收录 9 个页面（首页、ship、np、np/v1、np/v2、np/张坤洋组、clock、vsbm、Sponsor）+ `np/v2`、`np/张坤洋组` 的图片索引（image sitemap），中文路径按 RFC 3986 百分号编码 |
| 页面级 | 每个页面均声明 `<link rel="canonical">` 与 `<meta name="robots" content="index, follow, max-image-preview:large">`；`404.html` 为 `noindex, follow` |
| 私人页面 | `/train/` 不进入任何索引：`robots.txt` 中 `Disallow: /train/`，页面自带 `noindex, nofollow, noarchive, nosnippet, noimageindex`，未列入 `sitemap.xml`，首页也不提供入口，仅能通过直接输入网址访问 |
| 一致性 | 两个绑定域名（`21306.top`、`www.21306.top`）共用同一源站，canonical 统一指向 `https://21306.top/`，避免重复内容 |

---

## 🚀 快速开始

### 本地预览

```bash
# 克隆仓库
git clone https://github.com/TechBeet/21306.top.git
cd 21306.top

# 使用任意静态服务器预览
python -m http.server 8080
# 或
npx serve .
```

### 部署

纯静态站点，上传全部文件到 Web 根目录即可。若更换域名，需同步修改各页面中的 canonical / Open Graph 地址。

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建功能分支（`feature/描述`）
3. 提交更改
4. 推送到分支
5. 提交 Pull Request

---

## 📄 许可证与版本

```
Copyright (C) 2026 TechBeet (ZMH)
```

本项目基于 **AGPL-3.0**（GNU Affero General Public License v3）分发，许可证全文见 [LICENSE](LICENSE)（SPDX 标识：`AGPL-3.0-only`）。

第三方资源遵循其原始许可：

| 资源 | 许可 |
|------|------|
| Three.js | MIT |
| Google Fonts（Fira Code、Ma Shan Zheng、Noto Serif SC） | SIL Open Font License 1.1 |
| `np/` 下学生报纸图文 | 版权归原作者所有，未经许可请勿转载 |

---

## 🔗 相关链接

- GitHub 主页：[github.com/TechBeet](https://github.com/TechBeet)
- 本仓库：[github.com/TechBeet/21306.top](https://github.com/TechBeet/21306.top)
- 站点地址：[https://21306.top](https://21306.top)

<div align="right">
  <strong>最后更新：</strong> 2026年11月30日
</div>
