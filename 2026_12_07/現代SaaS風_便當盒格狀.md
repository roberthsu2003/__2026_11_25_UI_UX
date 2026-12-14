---
version: alpha
name: 現代SaaS風_便當盒格狀設計系統
description: 參考高精準度現代 SaaS 與便當盒格狀（Bento Grid）版面骨架建立之設計系統，保留純白畫布、極細髮絲框線、雙層內嵌微預覽卡片與緊湊幾何大標節奏，並更換為獨立品牌識別之深海靛藍主色與深松石綠強調色。

colors:
  primary: "#1E3A5F"             # 深海靛藍：替換原參考站深炭黑主色，維持高對比沉穩份量感
  primary-hover: "#152C49"       # 主要按鈕懸停狀態
  on-primary: "#FFFFFF"          # 主色、強調色與深色頁尾上的純白文字
  accent: "#0F766E"              # 深松石綠：替換原參考站焦橘強調色，理性且高辨識
  accent-soft: "#F0FDFA"         # 極淺松石綠底：重點徽章與系統正常狀態提示底色
  surface: "#FFFFFF"             # 頁面純白主底色
  surface-alt: "#F9FAFB"         # 便當盒卡片內部預覽井與交替區塊極淺灰底
  surface-plate: "#F3F4F6"       # 小標籤、FAQ 列表與表單輸入框底板淺灰
  surface-card: "#FFFFFF"        # 便當盒外層卡片純白底色
  surface-dark: "#18181B"        # 高對比深色頁尾底色（以深鋅灰替代純黑）
  text: "#242424"                # 深炭灰主要文字（替代純黑）
  text-body: "#374151"           # 段落內文深灰
  text-muted: "#6A6E78"          # 次要說明與輔助灰
  border: "#E5E7EB"              # 細邊框與分隔線
  danger: "#DC2626"              # 錯誤與警告提示色

typography:
  display:                       # 緊湊幾何大標題（已完成繁體中文字型在地化）
    fontFamily: "'Plus Jakarta Sans', 'Noto Sans TC', sans-serif"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.08
  headline:
    fontFamily: "'Plus Jakarta Sans', 'Noto Sans TC', sans-serif"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.12
  title:
    fontFamily: "'Plus Jakarta Sans', 'Noto Sans TC', sans-serif"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.3
  body:
    fontFamily: "'Inter', 'Noto Sans TC', sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "'Inter', 'Noto Sans TC', sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4

rounded:
  sm: 8px                        # 更新公告條外框、小標籤、表單輸入框
  md: 14px                       # 主／次行動按鈕、便當盒卡片內部預覽井
  lg: 22px                       # 便當盒外層大卡片、大型產品外框
  full: 999px                    # 狀態指示點與膠囊微標籤

spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  section: 112px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: 16px
    height: 48px
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: 16px
    height: 48px
  badge-announcement:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 12px
    height: 32px
  tag-accent:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
  card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.text}"
    rounded: "{rounded.lg}"
    padding: 20px
  card-preview-well:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: 16px
  card-meta:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.text-muted}"
    typography: "{typography.label}"
  section-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text}"
  input:
    backgroundColor: "{colors.surface-plate}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    height: 44px
  input-error:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.danger}"
  divider:
    backgroundColor: "{colors.border}"
    height: 1px
  footer-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
  page:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
---

# 現代SaaS風_便當盒格狀設計系統 設計規範

## Overview

- **設計系統名稱**：現代SaaS風_便當盒格狀設計系統
- **核心設計風格**：現代 SaaS 風 × 便當盒格狀（Modern SaaS × Bento Grid）
- **來源與改寫原則（模式 C：參考別人網站）**：
  - **保留了什麼**：純白畫布與極細髮絲框線的清爽節奏、浮動毛玻璃圓角導覽列、置中超大緊湊標題搭配大型產品預覽框架、寬鬆的區塊留白（`112px`）、雙層內嵌式便當盒功能卡片（`22px` 外殼＋`14px` 淺灰預覽井＋底部短句說明），以及高對比深色頁尾。
  - **更換了什麼**：全面移除原參考網站品牌名稱、行事曆排程語境與視覺識別色，替換為獨立的系統名稱、深海靛藍主色（`#1E3A5F`）、深松石綠強調色（`#0F766E`）與可通用於各類 B2B／生產力產品的繁體中文語氣。

## Colors

- **高明度中性畫布**：頁面主底色採純白 `#FFFFFF`（`surface`），便當盒內部微預覽井與交替區塊使用 `#F9FAFB`（`surface-alt`），小標籤與表單底板使用 `#F3F4F6`（`surface-plate`），文字以深炭灰 `#242424`（`text`）、內文灰 `#374151`（`text-body`）與次要灰 `#6A6E78`（`text-muted`）建立層次，高對比深色頁尾採用深鋅灰 `#18181B`（`surface-dark`）。
- **獨立品牌主色與強調色**：主按鈕與關鍵轉換點使用深海靛藍 `#1E3A5F`（`primary`，hover 為 `#152C49`）；重點徽章、系統運作燈與關鍵提示使用深松石綠 `#0F766E`（`accent`）搭配極淺底 `#F0FDFA`（`accent-soft`），與純白文字皆達 WCAG AA 以上對比度。
- **純黑禁用原則**：所有文字、按鈕與深色頁尾底色一律嚴禁使用純黑 `#000000`。

## Typography

- **繁體中文在地化配對**：原參考站使用自有幾何展示無襯線字型（未含繁體中文），本規範改採幾何張力相近且易於跨平台載入的 `'Plus Jakarta Sans', 'Noto Sans TC', sans-serif` 擔任標題層級（`display`、`headline`、`title`），搭配 `'Inter', 'Noto Sans TC', sans-serif` 擔任內文與按鈕標籤（`body`、`label`）。
- **轉成網頁階段（必須執行）**：生成 HTML / React 時，必須於 `<head>` 加入以下 Google Fonts `<link>`，同時載入中英文字型與 `Material Symbols Outlined` 單色線條圖示：

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Noto+Sans+TC:wght@400;500;700&family=Plus+Jakarta+Sans:wght@600;700&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..24,400,0,0" rel="stylesheet">
```

- **字距、行高與響應式縮放**：
  - `display` 與 `headline` 設定 `letter-spacing: -0.01em` 並維持緊湊行高（`1.08–1.12`），呈現雜誌級標語份量感。
  - 平板（`< 1200px`）將 `display` 縮至 `42px`、`headline` 縮至 `32px`；手機版（`< 768px`）將 `display` 縮至 `34px`、`headline` 縮至 `26px`，`body` 維持 `16px`。

## Layout

- **版面容器與大尺度留白**：桌機主容器最大寬度 `1320px`（左右保留 `24px` 邊距，手機保留 `20px`）；大區塊上下留白桌機為 `112px`–`128px`（`spacing.section`），平板縮至 `96px`，手機縮至 `72px`。
- **浮動毛玻璃導覽列**：置頂懸浮圓角長條（高度 `64px`、左右外距 `24px`、圓角 `16px`），左側為品牌標誌，中央排列核心產品導覽連結，右側配置純文字次要操作與主行動按鈕。
- **首屏 Hero（置中垂直堆疊＋全寬產品預覽）**：
  1. 頂部置中公告條（`badge-announcement`）。
  2. 緊湊厚實的置中大標題（`display`，建議 2 行內收斂）。
  3. 單行置中副標題（`20px`、`text-muted`）。
  4. 並排雙轉換按鈕組（深海靛藍主按鈕＋純白細框次按鈕）與文字輔助連結。
  5. 下方緊接全寬產品工作區預覽框架，直接展示真實介面能力。
- **便當盒格狀功能區（Bento Grid）**：
  - 桌機採 `3 欄` 不對稱格狀（欄間距 `24px`），首張主打功能卡跨 `2 欄`（`col-span-2`）放大呈現，其餘卡片佔 `1 欄`（`col-span-1`）；平板轉 `2 欄`，手機轉 `1 欄`。
  - 每張卡片採「上方淺灰微預覽井＋下方標題與單句精簡說明」結構。
- **後續模組節奏**：流程分步互動切換區 → 客戶案例指標與雙欄／多欄評價牆 → 雙欄 FAQ 手風琴 → 高對比深色頁尾（`footer-dark`）。

## Elevation & Depth

- **極細髮絲框線與玻璃通透感**（純 CSS 細節統一於此規範，不寫入 YAML）：
  - **浮動導覽列**：`background: rgba(244, 244, 244, 0.72); backdrop-filter: blur(12px); border-radius: 16px;`
  - **便當盒外層卡片（`card`）**：不使用厚重外陰影，改以極細髮絲內邊框建立俐落邊界：`box-shadow: inset 0 0 0 1px rgba(15, 35, 75, 0.071);`（或等價 `1px solid #E5E7EB`）；懸停時微幅強化外影 `box-shadow: inset 0 0 0 1px rgba(15, 35, 75, 0.14), 0 6px 20px rgba(15, 23, 42, 0.05);`。
  - **主／次行動按鈕高光與微影**：
    - `button-primary`：`border: 1px solid #1E3A5F; box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08), inset 0 1px rgba(255, 255, 255, 0.16);`
    - `button-secondary`：`border: 1px solid #E5E7EB; box-shadow: 0 1px 2px rgba(15, 23, 42, 0.04);`

## Shapes

- **分層圓角結構**：
  - 便當盒外層大卡片與大型產品展示外框：`rounded.lg`（`22px`）。
  - 浮動導覽列：`16px`（獨立容器尺度）。
  - 便當盒卡片內部預覽井（`card-preview-well`）與主／次按鈕：`rounded.md`（`14px`）。
  - 更新公告條（`badge-announcement`）、行內小標籤與表單輸入框：`rounded.sm`（`8px`）。
  - 系統狀態指示點與膠囊重點標籤（`tag-accent`）：`rounded.full`（`999px`）。

## Motion & Micro-interaction

- **過渡曲線與時間**：按鈕、標籤頁切換與卡片狀態過渡統一使用 `transition: all 150ms cubic-bezier(0.16, 1, 0.3, 1)`。
- **互動回饋**：分步流程與多標籤展示區（Tabs）切換時，內容預覽採輕量淡入；FAQ 手風琴展開維持流暢垂直高度變化；便當盒卡片 hover 僅強化髮絲邊框與微影，不做誇張跳動或持續循環閃爍。
- **無障礙規範**：支援 `@media (prefers-reduced-motion: reduce)`，關閉非必要位移與展開動畫。

## Voice & Content Strategy

- **語氣定位**：直白、精煉、去修辭化的現代軟體工程語氣——主標題用最短的句子說清楚核心價值，每張便當盒卡片的說明文字嚴格控制在 1 句內（點出動作與結果）。
- **獨立品牌替換規範**：導入實際產品時，須以自家產品名稱、功能指標與真實操作截圖替換所有佔位內容，不可沿用任何參考網站原有之品牌詞彙或特定行事曆排程文案。

## Components

- **主／次行動按鈕（`button-primary`、`button-primary-hover`、`button-secondary`）**：預設高度 `48px`、`14px` 圓角；首屏 Hero 轉換主按鈕可視需求放大至 `56px–64px` 高度配 `20px` 字級以強化焦點。
- **更新公告條（`badge-announcement`）**：`32px` 高度、`8px` 圓角純白底配 `1px solid #E5E7EB`，左側內嵌 `#F3F4F6` 或 `#F0FDFA` 的 `4px` 圓角小標（如 `最新`／`NEW`），右側搭配單色 `chevron_right` 圖示。
- **雙層便當盒功能卡片（`card`、`card-preview-well`、`card-meta`）**：
  - 外層卡片設定 `padding: 8px 8px 22px 8px`、`22px` 圓角與極細髮絲邊框。
  - 上半部放置 `card-preview-well`（`#F9FAFB` 底、`14px` 圓角），承載簡化後的產品微介面縮圖或狀態卡。
  - 下半部左右保留 `14px` 內距，依序放置 `18px` 粗體標題（`title`）與 `14px` 單句次要說明（`card-meta`）。
- **表單輸入框與分隔線（`input`、`input-error`、`divider`）**：輸入框採 `#F3F4F6` 底板或白底配 `1px solid #E5E7EB`、`8px` 圓角與 `44px` 高度；錯誤狀態使用 `#DC2626`。
- **高對比深色頁尾（`footer-dark`）**：底色 `#18181B`，導覽連結使用 `rgba(255, 255, 255, 0.65)`（hover 轉純白 `#FFFFFF`），左下系統運作狀態燈採用 `#0F766E` 搭配 `#F0FDFA` 提示文字。

## Do's and Don'ts

- Do：便當盒卡片堅持「`22px` 純白外殼＋`14px` 淺灰預覽井＋底部精簡單句」的雙層結構，並透過首卡 `col-span-2` 製造視覺主次。
- Do：以極細髮絲邊框（`rgba(15, 35, 75, 0.071)`／`#E5E7EB`）與大尺度留白（`96px–128px`）維持呼吸感，避免疊加厚重黑影。
- Do：所有介面小圖示統一使用 Google Material Symbols（Outlined），維持單色線條與一致視覺重量。
- Don't：不可沿用原參考網站的品牌名稱（`Cal.com`）、原本的深炭黑主色 `#242424` 作為品牌主按鈕色，或原焦橘強調色 `#CC4510`。
- Don't：不可使用純黑 `#000000` 作為文字、按鈕或深色頁尾背景色，一律使用 `#242424` 與 `#18181B`。
- Don't：不可使用 Emoji 充當介面圖示，一律改用 Google Material Symbols（Outlined）。
- Don't：不可加入紫藍漸層背景、霓虹發光按鈕（glow）或過重的立體陰影，以免破壞清爽極簡的便當盒質感。

## Changelog

- v1.0：自參考網站（模式 C）萃取版面骨架與便當盒視覺節奏，替換獨立品牌識別色與語氣並完成繁體中文在地化。
