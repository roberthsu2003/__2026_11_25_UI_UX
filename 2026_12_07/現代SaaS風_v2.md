---
version: alpha
name: 現代SaaS風設計系統(v2)
description: 自現代 B2B SaaS 參考介面萃取的明亮系設計規範，以純白極簡基底、高飽和電光寶藍膠囊主按鈕、深藍黑關鍵字雙色大標與 3×2 柔影功能卡片為視覺骨幹，並已完成繁體中文字型在地化配對。

colors:
  primary: "#1D54FA"             # 電光寶藍：自首屏與頁首／頁尾主 CTA 取樣
  primary-hover: "#1643D6"       # 主要按鈕懸停狀態（推測值，請人工確認）
  on-primary: "#FFFFFF"          # 主色與強調色上的純白文字
  accent: "#2563EB"              # 科技藍：自大標高亮詞與功能圖示取樣
  accent-soft: "#EFF4FF"         # 極淺冰藍底：自 FEATURES 徽章與卡片圖示盒取樣
  surface: "#FFFFFF"             # 頁面純白主底色
  surface-alt: "#F8FAFC"         # 交替區塊極淺冷灰白底（推測值，請人工確認）
  surface-card: "#FFFFFF"        # 功能卡片純白底色
  text: "#0F172A"                # 深藍黑主要文字（替代原圖壓縮近黑值，禁用純黑）
  text-muted: "#64748B"          # 次要說明文字與信任企業列表（推測值，請人工確認）
  border: "#E6ECF5"              # 卡片極細冷灰邊框與分隔線（推測值，請人工確認）
  danger: "#DC2626"              # 表單錯誤提示色（原圖未出現；推測值，請人工確認）

typography:
  display:                       # 原圖為英文幾何無襯線體（字型推測值，已在地化補上 Noto Sans TC）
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
    fontSize: 18px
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
  sm: 6px                        # 小標籤（如 NEW）與表單輸入框
  md: 10px                       # 功能卡片內圖示底盒與次要按鈕
  lg: 14px                       # 3×2 功能卡片與產品預覽外框（推測值，請人工確認）
  full: 999px                    # 膠囊主按鈕與區塊眉標徽章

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
    rounded: "{rounded.full}"
    padding: 20px
    height: 48px
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.accent}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 16px
    height: 48px
  badge-update:
    backgroundColor: "{colors.accent-soft}"
    textColor: "{colors.accent}"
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
    rounded: "{rounded.sm}"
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

# 現代SaaS風設計系統(v2) 設計規範

## Overview

- **設計系統名稱**：現代SaaS風設計系統(v2)（已替換原參考圖品牌識別，不沿用 `Nexora`）
- **核心設計風格**：現代 SaaS 風（Modern SaaS）——明亮純白基底、膠囊形高飽和寶藍主按鈕、雙色重點標題與左圖示右文 3×2 功能卡片網格
- **來源與取樣範圍（模式 B）**：
  - 取樣區塊：頂部導覽列、首屏左欄 Hero（產品更新徽章、雙色大標、副標、膠囊主 CTA、觀看展示次按鈕、3 項安心保證列）、企業 Logo 信任列、置中標題＋3×2 功能卡片網格、底部左圖右文雙欄特色區。
  - 明確排除：右側 3D 藍球與菱形水晶插畫色彩、產品 Dashboard 截圖內部多色圖表與狀態標籤色，以及左下角「↗ 造訪網站」與右下角平台介面覆蓋物。

## Colors

- **純白極簡基底**：頁面主底色採用純白 `#FFFFFF`（`surface`），交替區塊使用極淺冷灰白 `#F8FAFC`（`surface-alt`），搭配深藍黑主要文字 `#0F172A`（`text`）與次要灰藍文字 `#64748B`（`text-muted`），確保極高閱讀明亮度。
- **電光寶藍焦點與雙色標題高亮**：主要行動按鈕使用自首屏 CTA 取樣的電光寶藍 `#1D54FA`（`primary`）；大標題重點詞彙（例如每句結尾 1 組核心名詞或動詞）與功能卡片單色圖示使用科技藍 `#2563EB`（`accent`），建立明確掃讀節奏。
- **極淺冰藍襯底**：區塊眉標徽章（如 `FEATURES`、`BUILT FOR GROWTH`）與卡片左側圖示底盒使用 `#EFF4FF`（`accent-soft`）。
- **色碼禁用規範**：嚴禁使用純黑 `#000000` 作為文字或背景色，亦不得將 3D 裝飾球體或 Dashboard 內部折線圖的多色色票混入頁面 UI 色彩系統。

## Typography

- **中英字型在地化配對**：原參考圖為英文幾何無襯線體，本規範推測對應 `Plus Jakarta Sans`（標題）與 `Inter`（內文／標籤），並依繁體中文網頁需求補上 `Noto Sans TC` 作為後備堆疊（皆維持英文字型在前、繁體中文字型在後）。
- **轉成網頁階段（必須執行）**：生成 HTML / React 時，必須於 `<head>` 加入以下 Google Fonts `<link>`，同時載入中英文字型與 `Material Symbols Outlined` 單色線條圖示：

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Noto+Sans+TC:wght@400;500;700&family=Plus+Jakarta+Sans:wght@600;700&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..24,400,0,0" rel="stylesheet">
```

- **雙色重點標題與響應式規則**：
  - 每個主要區塊標題（`display`、`headline`）最多挑選 1 組核心關鍵詞套用 `colors.accent`（`#2563EB`），其餘字元維持 `colors.text`（`#0F172A`），避免整段文字過藍失去焦點。
  - 手機版（`< 768px`）將 `display` 縮小至 `34px`、`headline` 縮小至 `26px`，`body` 維持 `16px`。

## Layout

- **版面容器與留白**：桌機內容最大寬度 `1200px`（置中對齊），手機左右保留 `20px` 安全邊距；大區塊之間上下留白 `96px`（`spacing.section`），手機版縮減為 `64px`。
- **頂部導覽列**：左側為品牌標誌，中央排列 5 項以內的導覽連結，右側為純文字「登入」連結搭配膠囊形主按鈕（`button-primary`）。
- **首屏 Hero（左文右產品圖雙欄）**：
  - 左欄依序配置：更新膠囊徽章 → 雙色大標題（`display`）→ 最多兩行說明副標 → 膠囊主按鈕＋純文字播放展示次按鈕 → 3 項橫向排列的打勾安心保證列。
  - 右欄配置清晰產品 Dashboard 介面預覽圖，與文字區保持明確間距。
- **企業信任 Logo 列**：置中細字小標搭配單色低飽和灰階企業標誌橫列。
- **功能特色區（3×2 卡片網格）**：置中眉標徽章（`badge-update`）＋雙色大標（`headline`）＋單行副標，下方桌機採 `3 欄 × 2 列`、平板 `2 欄`、手機 `1 欄` 排列，欄間距 `24px`（`spacing.lg`）。
- **進階價值區（左圖右文交替雙欄）**：左欄放置產品績效／分析預覽卡片，右欄依序配置眉標徽章 → 雙色標題 → 精煉說明 → 垂直打勾條列 → 膠囊主按鈕。

## Elevation & Depth

- **柔和現代立體層次**（純 CSS 細節統一於此規範，不寫入 YAML）：
  - **功能卡片靜止（`card`）**：`border: 1px solid #E6ECF5; box-shadow: 0 4px 20px rgba(15, 23, 42, 0.04);`（推測值，請人工確認）
  - **功能卡片懸停（`card:hover`）**：`border-color: #CBD5E1; box-shadow: 0 8px 24px rgba(15, 23, 42, 0.07);`（推測值，請人工確認）
  - **膠囊主按鈕（`button-primary`）**：`box-shadow: 0 6px 16px -4px rgba(29, 84, 250, 0.28);`（克制柔和藍影，不可擴散成刺眼霓虹光暈）
  - **首屏背景氛圍**：可於右側產品展示圖後方加入極低透明度冷藍徑向柔光（`radial-gradient(circle, rgba(29, 84, 250, 0.06) 0%, transparent 70%)`），但左側文字閱讀區必須維持純淨白底以確保對比度。

## Shapes

- **膠囊主按鈕與眉標徽章**：主要按鈕（`button-primary`）、區塊眉標徽章（`badge-update`）與狀態標籤（`tag-accent`）皆採用全圓膠囊形 `rounded.full`（`999px`）。
- **卡片與容器**：功能卡片與產品預覽外框採用 `rounded.lg`（`14px`；推測值，請人工確認）。
- **內部小元素**：卡片左側圖示底盒與次要框線元件採用 `rounded.md`（`10px`），行內小標籤（如 `NEW`）與表單輸入框採用 `rounded.sm`（`6px`）。

## Motion & Micro-interaction

- **過渡曲線與時間**：按鈕、連結與卡片交互統一使用 `transition: all 150ms cubic-bezier(0.16, 1, 0.3, 1)`。
- **細節回饋**：膠囊主按鈕 hover 時背景色由 `#1D54FA` 切換至 `#1643D6`，且右側白圓內的箭頭圖示可微幅向右位移 `2px`；功能卡片 hover 時可微幅上移 `2px`（`translateY(-2px)`）並加深外框與陰影。
- **無障礙動態規範**：禁止持續無限循環動畫或發光脈動，並必須透過 `@media (prefers-reduced-motion: reduce)` 關閉位移動畫。

## Voice & Content Strategy

- **語氣定位**：自信、高效率且強調可立即驗證結果的現代 B2B SaaS 敘事——多用動詞與具體效率承諾，並搭配「無須信用卡／14 天免費試用／隨時取消」等低門檻安心條列促進轉換。
- **品牌替換要求**：撰寫實際頁面時，必須全面替換為自家產品名稱、真實功能效益與產品截圖，**嚴禁沿用原參考圖中的 `Nexora` 名稱、Logo 或英文示範文案**。

## Components

- **膠囊主按鈕（`button-primary`、`button-primary-hover`）**：全圓膠囊形（`999px`）、電光寶藍 `#1D54FA` 底與純白文字，右側內嵌一個 `28px × 28px` 純白圓形容器，內置 `#1D54FA` 的 Google Material Symbols `arrow_forward` 單色線條圖示。
- **次要播放／文字按鈕（`button-secondary`）**：無外框純文字搭配 `play_circle` 單色線條圖示（用於「觀看產品展示」等輔助引導）。
- **更新與眉標徽章（`badge-update`、`tag-accent`）**：
  - 首屏頂部更新膠囊：白底配 `1px solid #E6ECF5` 細框，左側嵌入 `#EFF4FF` 圓角小標（如 `最新`／`NEW`），右側配 `chevron_right` 箭頭。
  - 區塊眉標徽章：使用 `#EFF4FF` 淺冰藍底搭配 `#2563EB` 大寫或精簡標籤文字（如 `FEATURES`／`核心功能`）。
- **左圖示右文功能卡片（`card`、`card-meta`）**：卡片內部採橫向雙欄配置——左側為 `44px × 44px`、`rounded.md`（`10px`）、`#EFF4FF` 底色的圖示盒，內置 `22px` Google Material Symbols Outlined 單色線條圖示（顏色使用 `#1D54FA` 或 `#2563EB`）；右側依序排列卡片標題（`title`）、2–3 行說明文字（`text-muted`）與底部的 `了解更多 →` 文字連結（`accent`）。
- **打勾保證條列**：使用 `#1D54FA` 的 `check_circle` 圖示搭配 `14px` 說明文字，用於首屏 CTA 下方橫向安心提示與進階價值區垂直優勢清單。
- **表單與容器（`input`、`input-error`、`divider`、`section-alt`、`page`）**：輸入框採 `44px` 高度、`6px` 圓角與 `1px solid #E6ECF5` 邊框，錯誤狀態以 `#DC2626` 提示。

## Do's and Don'ts

- Do：大標題維持「深藍黑主文＋最多一組科技藍關鍵詞」的雙色節奏，讓訪客第一時間抓到核心價值。
- Do：3×2 功能卡片統一使用 `44px × 44px` 淺冰藍圖示盒搭配單色線條圖示（Google Material Symbols Outlined），且企業信任 Logo 列一律保持單色灰階。
- Do：膠囊主按鈕（含右側白圓箭頭）每個視覺區塊最多放置一顆，保持行動焦點清晰。
- Don't：不可沿用原參考截圖的品牌名稱（`Nexora`）、Logo 或示範文案。
- Don't：不可使用純黑 `#000000` 作為文字或背景色，一律使用 `#0F172A`。
- Don't：不可使用 Emoji 充當介面圖示，一律改用 Google Material Symbols（Outlined）單色線條圖示。
- Don't：不可把原圖右側的 3D 水晶球插畫或 Dashboard 內多色折線圖當成頁面 UI 主色，亦不可套用大面積紫藍漸層背景或霓虹外發光（glow）。

## Changelog

- v1.0：自參考截圖（模式 B）萃取建立，替換原品牌識別並完成繁體中文字型與規範在地化（檔名：`現代SaaS風_v2.md`）。
