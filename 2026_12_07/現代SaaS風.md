---
version: alpha
name: 現代SaaS風設計系統
description: 以 Linear 與 Stripe 的高精準度數位產品美學為靈感，結合淺灰白底、深藍黑文字、1px 細邊框與信任藍焦點，打造理性、清晰且高可信度的現代 SaaS 介面通用標準規範。

colors:
  primary: "#2563EB"             # 信任藍主按鈕與關鍵文字連結
  primary-hover: "#1D4ED8"       # 主要按鈕滑鼠移上狀態
  on-primary: "#FFFFFF"          # 放在主色與強調色上的文字顏色
  accent: "#0369A1"              # 冷靜科技青藍強調色（無紫色成分，與白字對比度 5.93:1）
  accent-soft: "#EFF6FF"         # 淺藍底：產品更新徽章與功能圖示容器底色
  surface: "#F8FAFC"             # 頁面淺灰白主底色
  surface-alt: "#F1F5F9"         # 交替區塊底色
  surface-card: "#FFFFFF"        # 卡片與表單輸入框純白底色
  text: "#0F172A"                # 深藍黑主要文字（替代純黑）
  text-muted: "#475569"          # 次要說明與輔助文字（與淺底對比度 > 7:1）
  border: "#E2E8F0"              # 1px 細邊框與分隔線
  border-strong: "#CBD5E1"       # 表單預設邊框與卡片 hover 邊框
  danger: "#DC2626"              # 錯誤與警告提示色

typography:
  display:
    fontFamily: "'Plus Jakarta Sans', 'Noto Sans TC', sans-serif"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.15
  headline:
    fontFamily: "'Plus Jakarta Sans', 'Noto Sans TC', sans-serif"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.25
  title:
    fontFamily: "'Plus Jakarta Sans', 'Noto Sans TC', sans-serif"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.4
  body:
    fontFamily: "'Inter', 'Noto Sans TC', sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "'Inter', 'Noto Sans TC', sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4

rounded:
  sm: 6px
  md: 8px
  lg: 12px
  full: 999px

spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  section: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: 16px
    height: 44px
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.text}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: 16px
    height: 44px
  badge-update:
    backgroundColor: "{colors.accent-soft}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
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
    padding: 24px
  card-meta:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.text-muted}"
    typography: "{typography.label}"
  section-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text}"
  input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    height: 44px
  input-error:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.danger}"
  divider:
    backgroundColor: "{colors.border}"
    height: 1px
  page:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
---

# 現代SaaS風設計系統 設計規範

## Overview

- **設計系統名稱**：現代SaaS風設計系統（通用標準版；若後續導入 `PRD.md`，可依產品名稱與品牌調性更新）
- **核心設計風格**：現代 SaaS 風（Modern SaaS，參考 Linear 與 Stripe 的高精準度數位產品美學）
- **目標對象**：B2B 企業決策者、開發者工具使用者、雲端協作與生產力軟體團隊成員
- **核心行動目標**：透過清晰資訊階層、克制高對比與結構化功能卡片，快速傳達產品核心價值，引導訪客點擊「免費試用」或「預約產品展示（Demo）」

## Colors

- **90% 中性介面基底**：頁面主底色使用淺灰白 `#F8FAFC`（`surface`），卡片使用純白 `#FFFFFF`（`surface-card`），交替區塊使用 `#F1F5F9`（`surface-alt`），主要文字使用深藍黑 `#0F172A`（`text`），次要說明文字使用 `#475569`（`text-muted`），線條使用 `#E2E8F0`（`border`），確保畫面乾淨、理性且符合 WCAG AA 閱讀對比度。
- **克制焦點色**：信任藍 `#2563EB`（`primary`）僅用於主要行動按鈕、關鍵文字連結與互動聚焦狀態；`#1D4ED8`（`primary-hover`）僅用於主按鈕懸停狀態。
- **產品更新徽章與強調色**：首屏產品更新徽章與功能圖示容器底色使用淺藍 `#EFF6FF`（`accent-soft`）搭配 `#2563EB` 文字；重點標籤使用冷靜科技青藍 `#0369A1`（`accent`），不含任何紫色成分，每個畫面最多出現一處高飽和強調。
- **純色紀律**：所有底色、卡片與按鈕一律使用純淨實色，嚴禁使用紫藍漸層背景，亦禁止使用純黑 `#000000`。

## Typography

- **設計階段**：Figma / pen.dev / Google Stitch 直接使用上方指定的英文正式字型名稱（`Plus Jakarta Sans`、`Inter`、`Noto Sans TC`），並保持「英文字型在前、繁體中文字型在後」的堆疊順序，確保英文數字與中文混排皆具現代工程質感。
- **轉成網頁階段（必須執行）**：生成 HTML / React 時，必須在 `<head>` 加入以下 Google Fonts `<link>`（含 `Plus Jakarta Sans`、`Inter`、`Noto Sans TC` 與單色線條圖示 `Material Symbols Outlined`），不可只寫 `font-family` 而漏掉字型載入連結：

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Noto+Sans+TC:wght@400;500;700&family=Plus+Jakarta+Sans:wght@600;700&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..24,400,0,0" rel="stylesheet">
```

- **字距與響應式字級**：
  - 標題（`display`、`headline`）搭配英文時建議設定 `letter-spacing: -0.025em`，強化 Linear / Stripe 的緊湊俐落感；繁體中文內文維持預設字距與 `line-height: 1.65`。
  - 手機版（`< 768px`）將 `display` 縮小至 `34px`、`headline` 縮小至 `26px`，`body` 維持 `16px` 以確保可讀性。

## Layout

- **版面容器與留白**：桌機內容最大寬度 `1200px`（置中對齊），手機左右保留 `20px` 安全邊距；大區塊上下留白為 `96px`（`spacing.section`），手機版縮減為 `64px`。
- **首屏 Hero 結構（置中單欄視覺聚焦）**：
  1. 最上方放置一顆膠囊形「產品更新徽章」（`badge-update`，例如「v2.4 更新：自動化工作流引擎上線 →」）。
  2. 中央放置置中大標（`display`，建議 12–18 個中文字以內，最多兩行）。
  3. 副標題置中排列，最大寬度限制為 `640px`、最多兩行說明產品核心效益。
  4. 下方置中並排行動按鈕組：左側為信任藍主按鈕（`button-primary`），右側為白底細框次按鈕（`button-secondary`）。
- **功能卡片格狀排列**：桌機 `3 欄`、平板 `2 欄`、手機 `1 欄`，欄間距統一為 `24px`（`spacing.lg`）。

## Elevation & Depth

- **1px 細邊框搭配極淡陰影**（不將純 CSS 陰影寫入 YAML，統一於此規範）：
  - **靜止卡片（`card`）**：`border: 1px solid #E2E8F0; box-shadow: 0 1px 2px rgba(15, 23, 42, 0.04);`
  - **卡片懸停（`card:hover`）**：`border-color: #CBD5E1; box-shadow: 0 4px 12px rgba(15, 23, 42, 0.06);`
  - **懸浮選單／彈窗（Popover / Modal）**：`border: 1px solid #E2E8F0; box-shadow: 0 10px 24px -8px rgba(15, 23, 42, 0.08);`
- **禁止浮誇立體感**：嚴禁使用大範圍重黑模糊陰影、多層厚重立體浮雕，或彩色霓虹外發光（glow）。

## Shapes

- **中等圓角尺度（8–12px）**：
  - 按鈕（`button-primary`、`button-secondary`）與表單輸入框（`input`）使用 `rounded.md`（`8px`）。
  - 功能卡片（`card`）與數據面板容器使用 `rounded.lg`（`12px`）。
  - 行內小型技術標籤與快捷鍵提示（`<kbd>`）使用 `rounded.sm`（`6px`）。
  - 產品更新徽章（`badge-update`）與狀態標籤（`tag-accent`）使用膠囊形 `rounded.full`（`999px`）。

## Motion & Micro-interaction

- **克制、即時的微互動**：所有按鈕與卡片狀態切換使用 `transition: all 150ms cubic-bezier(0.16, 1, 0.3, 1)`。
- **狀態表現**：主要按鈕 hover 僅從 `#2563EB` 平滑過渡至 `#1D4ED8`；次要按鈕 hover 轉為 `#F8FAFC` 背景與 `#CBD5E1` 邊框；可點擊卡片 hover 至多微幅上移 `1px`（`translateY(-1px)`）並切換邊框與極淡陰影。
- **禁止項目**：避免霓虹閃爍、發光脈動（pulse glow）或持續無限循環的裝飾性動畫；所有動態效果皆須支援 `@media (prefers-reduced-motion: reduce)` 關閉位移。

## Voice & Content Strategy

- **語氣定位**：理性、精煉、證據導向的現代專業語氣（直接說清楚「解決什麼痛點、節省多少時間、如何整合」）。
- **寫作規則**：行動呼籲與功能標題優先以動詞開頭；數字與量化結果優先（例如「3 分鐘完成串接」、「降低 40% 人工審核時間」）；避免浮誇行銷形容詞（「業界最強」、「顛覆宇宙」）與過多驚嘆號。
- **備註**：本版為通用標準語氣，若後續提供 `PRD.md` 或產品文案，應依實際品牌個性與受眾情境更新本節。

## Components

- **主要按鈕（`button-primary`、`button-primary-hover`）**：實心信任藍 `#2563EB`、文字 `#FFFFFF`、`44px` 高度、`8px` 圓角；嚴禁漸層填色或發光陰影。
- **次要按鈕（`button-secondary`）**：純白底 `#FFFFFF` 搭配 `1px solid #E2E8F0` 細邊框與 `#0F172A` 文字，`8px` 圓角，hover 時背景轉 `#F8FAFC`、邊框加深至 `#CBD5E1`。
- **產品更新徽章（`badge-update`）**：置於首屏大標正上方，採用 `#EFF6FF` 淺藍底、`1px solid #BFDBFE` 細邊框與 `#2563EB` 文字；左側可搭配 `6px` 實心圓點或「更新」小標籤，右側搭配 `14px` Google Material Symbols `arrow_forward` 單色線條圖示。
- **功能卡片（`card`、`card-meta`）**：純白底 `#FFFFFF`、`12px` 圓角（`rounded.lg`）、`24px` 內距與 `1px solid #E2E8F0` 細邊框；卡片頂部放置 `40px × 40px`、`8px` 圓角、`#EFF6FF`（或 `#F1F5F9`）單色圖示容器，內嵌 `20px–22px` **Google Material Symbols Outlined 單色線條圖示**（線條色使用 `#2563EB` 或 `#0F172A`，不可使用多色插畫或 Emoji）。
- **表單輸入框（`input`、`input-error`）**：`44px` 高度、`8px` 圓角、靜止邊框 `1px solid #CBD5E1`；Focus 狀態改為 `border-color: #2563EB` 並加上精準的聚焦外環 `box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.12)`（非霓虹 glow）；錯誤狀態使用 `#DC2626` 邊框與錯誤提示文字。
- **區塊容器與分隔線（`page`、`section-alt`、`divider`）**：主頁面採 `#F8FAFC`，需要視覺區隔的功能或定價區塊交替使用 `#F1F5F9`，並以 `1px` 的 `#E2E8F0` 水平細線分隔。

## Do's and Don'ts

- Do：首屏採用置中大標搭配單一精煉的「產品更新徽章」，每個視覺區塊最多只放一顆信任藍主按鈕，維持明確轉換焦點。
- Do：優先利用 `1px` 細邊框（`#E2E8F0`）、`#F8FAFC` 與 `#FFFFFF` 底色對比，以及充足留白建立層次感。
- Do：功能卡片統一使用 Google Material Symbols（Outlined）單色線條圖示，保持相同視覺重量與線寬。
- Don't：**嚴禁紫藍漸層背景**（禁止在 Hero 區塊、主按鈕或卡片背景使用任何紫色至藍色的漸層效果）。
- Don't：**嚴禁霓虹發光按鈕（glow）**（禁止在按鈕或卡片上使用彩色外擴散光暈陰影）。
- Don't：**不要過度誇張的立體陰影**（禁止大面積重黑陰影、擬物凸起或厚重陰影堆疊）。
- Don't：**不可使用純黑 `#000000`** 作為文字或背景色，所有深色文字統一採用 `#0F172A`。
- Don't：**不可使用 Emoji 充當介面圖示**，一律改用 Google Material Symbols（Outlined）單色線條圖示。

## Changelog

- v1.0：建立現代 SaaS 風（Modern SaaS）通用標準版設計規範。
