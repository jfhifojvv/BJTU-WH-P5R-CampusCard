<div align="center">

# BJTU (Weihai) · Persona 5 Royal × EVA Campus Card Open-Source Kit
### 北京交通大学（威海）· 川渝 P5R × EVA 风格校园卡开源设计包

[![Standard](https://img.shields.io/badge/Card%20Spec-ISO%2FIEC%207810%20ID--1%20(CR80)-D40816)](#print-specifications)
[![Print DPI](https://img.shields.io/badge/Print%20Ready-600%20DPI%20%2B%202mm%20Bleed-000000)](#print-specifications)
[![Modular Assets](https://img.shields.io/badge/DIY%20Ready-62%20Aligned%20Layers%20%2B%20catalog.json-D40816)](#diy-web-customizer-integration)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey)](./LICENSE)

**[English](#english)** | **[简体中文](#简体中文)**

</div>

---

## English

An open-source, print-ready **ISO/IEC 7810 ID-1 (CR80)** campus card design kit crafted for **Beijing Jiaotong University, Weihai Campus** (Sino-foreign joint education campus) with **Sichuan-Chongqing ("雄起!" / Panda)** cultural elements, styled after ***Persona 5 Royal*** and ***Neon Genesis Evangelion*** typography.

### Highlights
- **Print-Ready CR80 Masters**: Full 600 DPI (`89.60 × 57.98 mm` with `2.00 mm` bleed) editable **Adobe Illustrator (`.ai` / `.svg`)** and **layered print `.pdf`** files with embedded `/TrimBox` and `/BleedBox`.
- **1-Click Illustrator Variant Layers**: Switch between dual front `"雄起！"` fonts, editable vector background light beams, optional back photo cut-in frame vs. pure Weihai landmark layout, independent blazing eye-flash VFX, and 3 vector P5R data plate themes (White / Black / Choice-Menu Mix).
- **Web DIY Customizer Ready**: All 62 transparent PNG split layers in [`assets/`](./assets) share an exact **`2117 × 1370 px`** coordinate canvas and are indexed in [`assets/catalog.json`](./assets/catalog.json) — ready for zero-backend browser Canvas/Konva.js layering.

### Card Previews

#### Front Side (Dual `"雄起！"` Fonts · Horizontal Depth Perspective · 1:1 Geometric Beams)

| Font A · P5R Red-Shadow Sliced (Default) | Font B · EVA Sharp Serif White-Glow |
| :---: | :---: |
| ![Front Font A](./previews/front/front_final_fontA_p5r_slash.png) | ![Front Font B](./previews/front/front_final_fontB_eva_serif.png) |

<details>
<summary>Expand: Multi-style BJTU variants showcase & 2-point perspective construction diagram</summary>

![Front BJTU Variants Showcase](./previews/front/front_variants_showcase.png)
![Front Perspective Diagram](./previews/front/front_perspective_diagram.png)

</details>

#### Back Side (Stylized Weihai 5-Pillar Monument · Toggleable Cut-In Frame · 3 P5R Plate Themes)

| Edition 1 · White Plates (Recommended for Black Thermal Printing) | Edition 3 · Pure Weihai Landmark (Cut-In Hidden in AI) |
| :---: | :---: |
| ![Back Edition 1](./previews/back/back_v1_white_plates.png) | ![Back Edition 3](./previews/back/back_v3_pure_landmark.png) |

| Edition 2A · Black SNS Plates | Edition 2B · P5R Choice-Menu Mix |
| :---: | :---: |
| ![Back Edition 2A](./previews/back/back_v2a_black_plates.png) | ![Back Edition 2B](./previews/back/back_v2b_mix_plates.png) |

<details>
<summary>Expand: Cut-in frame & independent eye-flash visual demo (demo preview only; no third-party character art inside source files)</summary>

> **IP Notice**: The character artwork below is included strictly as a visual demonstration preview of how a portrait sits inside the torn cut-in mask beneath the independent eye-flash layer. All editable `.ai` / `.svg` / `.pdf` masters and `assets/back/` layers contain **zero** third-party character art — only an empty aperture slot and a reusable clipping mask (`L07_cutin_clipping_mask.png`).

![Back Cut-In Visual Demo](./previews/back/back_v4_demo_cutin_preview.png)

</details>

### Print Specifications

| Metric | Physical Spec | Pixels @ 600 DPI | Notes |
| :--- | :--- | :--- | :--- |
| **Trim Size (`TrimBox`)** | `85.60 × 53.98 mm` | `2023 × 1276 px` | Standard CR80 corner radius `R = 3.18 mm` (`75 px`) |
| **Full Bleed (`BleedBox`)** | `89.60 × 57.98 mm` | `2117 × 1370 px` | `2.00 mm` (`47 px`) bleed on all 4 sides |
| **Safe Margin** | `3.00 mm` inside trim | `118..1999 / 118..1252` | All typography, emblems, and writing fields stay inside safe zone |
| **Print-Shop PDFs** | `print_masters/*/*_Print_Layered.pdf` | — | Prepress `/TrimBox` & `/BleedBox` embedded; non-printing guides hidden by default |

> **Thermal Printing Tip**: Most university PVC card printers imprint student Name / ID / Category using a **black monochrome thermal ribbon**. **Back Edition 1 (White Plates)** ensures crisp readability for black thermal ink; use **Edition 2A/2B** if printing white text directly via 4-color offset/digital printing.

### Repository Structure

```text
├── README.md                  # Bilingual documentation (EN / ZH)
├── LICENSE                    # CC BY-NC-SA 4.0 License
├── previews/                  # CR80 rounded previews (front & back)
├── print_masters/
│   ├── front/                 # Front .ai / .svg / dual-font print .pdf / 600DPI full-bleed PNGs
│   ├── back/                  # Clean Back .ai / .svg / print .pdf / guides proof / full-bleed PNGs
│   └── combined/              # 2-Artboard Front+Back .ai / double-sided .pdf / side-by-side .svg
└── assets/
    ├── catalog.json           # Standardized slot & variant manifest for DIY web customizers
    ├── front/                 # 600DPI aligned transparent layers (core / bubbles / xiongqi / bjtu / student_card)
    └── back/                  # 600DPI aligned transparent layers (core / plates / variants)
```

### Adobe Illustrator Layer Guide
- **Front (`print_masters/front/BJTU_Front_CR80_Illustrator_Editable.ai`)**:
  - `01a` + `01b`: Base background + live editable vector white geometric beams (`01b`).
  - `02`–`06`: Vector red guideline, DF4 `2327` locomotive, workers, vector red banner + P5 stars, 3-part white BJTU Weihai emblem.
  - `07` / `08A` / `08B`: Horizontal depth-perspective speech bubble + toggleable **Font A (P5R Sliced)** & **Font B (EVA Serif)** `"雄起！"`.
  - `09` / `10` / `11`: Ultra-squat `BJTU`, horizontal `STUDENT CARD`, and toggleable CR80 prepress guides.
- **Back (`print_masters/back/BJTU_Back_CR80_Illustrator_Editable.ai`)**:
  - `01`–`05`: P7 dark rings, P3 steep crimson beams, stylized Weihai 5-pillar monument, centered EVA header, 3-part white logo.
  - `06` / `08` / `09`: Drop your own portrait between `06` and `08` using [`L07_cutin_clipping_mask.png`](./assets/back/core/L07_cutin_clipping_mask.png), then freely position the independent **`09_VFX_Eye_Flash_INDEPENDENT`** layer over the eye — or hide `06`, `08`, and `09` for **Edition 3 (Pure Landmark)**.
  - `10` / `11` / `12`: Live editable vector data plates — toggle between **White (`10`)**, **Black (`11`)**, and **P5R Mix (`12`)**.

### DIY Web Customizer Integration
Every transparent PNG under [`assets/`](./assets) shares identical `2117 × 1370 px` dimensions and coordinates. A pure client-side web app (e.g., React/Vue + Konva.js + `pdf-lib`) can load [`assets/catalog.json`](./assets/catalog.json), composite selected layers directly at `(0, 0)`, let students drag/zoom personal photos inside the cut-in mask, and export 600 DPI print-ready files entirely in-browser without uploading personal photos or student IDs to any server.

---

## 简体中文

一套专为 **北京交通大学（威海）中外合作办学（川渝寒招/同乡文化）** 设计的 **《女神异闻录 5 皇家版 (P5R)》×《新世纪福音战士 (EVA)》风格** CR80 实体校园卡开源工程包，同时服务于**实体印卡**与**后期在线 DIY 定制网站**。

### 核心亮点
- **严格印前标准（ISO/IEC 7810 ID-1 / CR80）**：全套 `600 DPI`（成品 `85.60×53.98 mm` 圆角 `R3.18 mm`，四周 `2.00 mm` 出血 → `89.60×57.98 mm` / `2117×1370 px`），内置标准 `/TrimBox` 与 `/BleedBox`，可直接发印厂。
- **Illustrator 单文件多版本一键开关**：
  - **正面**：`01b` 1:1 原生矢量白色光束可单独调锚点，`08A / 08B` 一键切换红影裂切与 EVA 明朝白光两款水平透视「雄起！」；
  - **背面**：隐藏 `06 / 08 / 09` 一键切换为**版 3 纯净威海五柱校徽碑**，切换 `10 / 11 / 12` 一键互换**白底 / 黑底 / P5R 撞色**原生矢量信息牌；独立「眼睛放光」层可自由移动缩放对准个人照片瞳孔。
- **开箱即用的 DIY 网站素材底座**：[`assets/`](./assets) 下全部 **62 张** 600DPI 透明拆分层（含 9 款 `BJTU`、4 款「雄起！」、4 种 `STUDENT CARD` 排布、3 款气泡框及背面多款威海地标/异形标题/白黑信息牌）均严格统一为 `2117×1370` 原位对齐坐标，并配有标准索引 [`assets/catalog.json`](./assets/catalog.json)。

### 使用方式
1. **直接去印卡**：选用 `print_masters/front/` 与 `print_masters/back/` 下的 `*_Print_Layered.pdf`（辅助线已默认隐藏）或 `*_600DPI_2mmBleed.png` 交付 PVC 制卡商家即可；若学校热敏机使用**黑色色带**补印姓名学号，背面首选 **版 1（白底黑框红影）**。
2. **自定义二创 / 换入个人照片**：在 Adobe Illustrator 中打开 `*_Illustrator_Editable.ai` 或 `.svg`，按上方图层表自由开关组合；背面置入个人照片时，放入 `06` 与 `08` 层之间并配合 [`assets/back/core/L07_cutin_clipping_mask.png`](./assets/back/core/L07_cutin_clipping_mask.png) 做剪切蒙版，再拖动 `09` 号独立星芒对准眼部即可。
3. **搭建在线 DIY 换装网站**：前端直接读取 [`assets/catalog.json`](./assets/catalog.json)，按槽位在 `(0, 0)` 顺序叠加图层，即可零后端成本实现校园卡在线选配与 600DPI 印刷图导出（照片与学号全程仅在用户浏览器本地处理，零隐私风险）。

---

## License & Disclaimer / 开源许可与免责声明

- Licensed under **[CC BY-NC-SA 4.0](./LICENSE)** (Attribution-NonCommercial-ShareAlike 4.0 International). Free to share and remix for non-commercial student community & personal DIY purposes with attribution.
- Beijing Jiaotong University emblems and wordmarks belong to **Beijing Jiaotong University**. Visual design pays non-commercial fan tribute to ***Persona 5 Royal*** (ATLUS / SEGA) and ***Neon Genesis Evangelion*** (khara). Strictly non-commercial — do not use to counterfeit official identification.
