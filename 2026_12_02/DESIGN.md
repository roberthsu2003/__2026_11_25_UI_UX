---
version: alpha
name: 日新印刷所 Jih-Hsin Press
description: 以台灣老舖與昭和活版印刷美學打造的復古懷舊紙本風格設計規範，結合泛黃古董紙背景、深咖啡墨字、硃砂印章紅、雙層復古印刷線框與票根虛線卡片，呈現傳承三代鑄字工坊的紙墨溫度。

colors:
  primary: "#B8332A"
  primary-hover: "#96261E"
  on-primary: "#F4EAD5"
  secondary: "#4A372C"
  accent: "#8C6239"
  surface: "#F4EAD5"
  surface-alt: "#E8DABE"
  surface-card: "#FAF3E3"
  text: "#2A1B15"
  text-muted: "#6B5446"
  border: "#2A1B15"
  border-dashed: "#7D6453"
  border-subtle: "#CBB99B"
  stamp-bg: "rgba(184, 51, 42, 0.08)"
  danger: "#9E2A22"

typography:
  display:
    fontFamily: "'Noto Serif TC', 'Songti TC', serif"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.3
  headline:
    fontFamily: "'Noto Serif TC', 'Songti TC', serif"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.35
  title:
    fontFamily: "'Noto Serif TC', 'Songti TC', serif"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.4
  body:
    fontFamily: "'Noto Serif TC', 'Songti TC', serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.85
  label:
    fontFamily: "'Noto Serif TC', 'Songti TC', serif"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.4
  mono:
    fontFamily: "'Space Mono', monospace"
    fontSize: 13px
    fontWeight: 700
    lineHeight: 1.4

rounded:
  none: 0px
  xs: 2px
  sm: 4px

spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  section: 80px

components:
  page:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
  page-frame-outer:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    border: "2px solid {colors.border}"
    padding: 6px
  page-frame-inner:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    border: "1px solid {colors.border}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 14px
    height: 48px
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.text}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 14px
    height: 48px
  button-secondary-hover:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text}"
  stamp-seal:
    backgroundColor: "{colors.stamp-bg}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    width: 72px
    height: 72px
  ticket-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.text}"
    rounded: "{rounded.xs}"
    padding: 24px
  ticket-serial:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.text-muted}"
    typography: "{typography.mono}"
  numeral-badge:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.title}"
    rounded: "{rounded.none}"
  section-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text}"
  input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.text}"
    rounded: "{rounded.xs}"
    height: 48px
  input-error:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.danger}"
  divider:
    backgroundColor: "{colors.border}"
    height: 2px
---

# 日新印刷所 Jih-Hsin Press 設計規範

## Overview

- **風格**：復古懷舊紙本風（Retro / Vintage Print，融合台灣老舖與昭和活版印刷美學）。整體宛如一張剛從台北太原路老印刷行圓盤機壓印出爐的典藏樣張——在泛黃古董棉紙上以雙層復古印刷線框裝裱，搭配深咖啡色油墨排版、硃砂印章紅落款、大寫漢字「壹、貳、參」與虛線裁切票根卡片，展現沉靜而紮實的手工活版質感。
- **目標對象**：喜歡紙本溫度、台灣老街文化、繁體中文鉛字工藝與手作體驗的文青及海內外旅人。
- **核心頁面架構**（對應 `PRD.md`）：
  1. **刊頭導覽列（Header）**：左側標註商號「日新印刷所 · 昭和四十三年創業」，右側並列「鉛字博物館、體驗預約、紙品選物」三個導覽連結。
  2. **主視覺區（Hero）**：右側配置「老舖認證」方形硃砂紅印章，主標語「每一枚鉛字，都壓印著紙張的呼吸」，副標語「台北太原路巷弄裡最後一間繁體中文鑄字與活版印刷工坊，邀你親手撿字、上墨、壓印一張屬於自己的名片。」，搭配主要行動按鈕「預約活版體驗」。
  3. **三大工坊體驗（3 張票根虛線框卡片）**：依序以大寫漢字序號「壹、貳、參」與復古票號編排「壹 · 拾字名片體驗｜NO. 1968-01」、「貳 · 活版節氣明信片｜NO. 1968-02」、「參 · 百年老紙選物櫃｜NO. 1968-03」。
  4. **商號資訊與頁尾（Footer）**：呈現商號地址「台北市大同區太原路 97 巷 13 號」、營業時間「週三至週日 10:00–18:00」與版權宣告「日新印刷所 謹製 © 2026」。
- **核心轉換目標**：引導訪客點擊主視覺與票根卡片的「預約活版體驗」按鈕，選擇週末工作坊場次。

## Colors

- **surface（`#F4EAD5`）**：全站主背景，呈現溫潤泛黃的古董棉紙色調，確保長時間閱讀不刺眼，嚴禁使用純白（`#FFFFFF`）或現代漸層背景。
- **surface-alt（`#E8DABE`）**：陳年牛皮紙深一階底色，專用於頁尾（Footer）與次要區塊交替背景，建立如老帳簿般的紙張層次。
- **surface-card（`#FAF3E3`）**：淡米棉紙卡片底色，專用於三大工坊體驗票根卡片、次要按鈕與表單輸入框底色，嚴禁使用 `#FFFFFF`。
- **text / border（`#2A1B15`）**：深咖啡油墨色，同時作為全站主要文字、頁面外圍雙層復古印刷線框與實線分隔線之統一墨色，嚴禁使用冰冷純黑（`#000000`）。
- **text-muted（`#6B5446`）**：陳舊褐墨色，用於副標語輔助說明、復古票號（`NO. 1968-01`）、商號營業時間與版權宣告等次要資訊。
- **primary（`#B8332A`）／ primary-hover（`#96261E`）**：硃砂印章紅與深硃砂印泥紅，僅用於「老舖認證」方形印章、「壹、貳、參」序號強調與最高優先級按鈕「預約活版體驗」（搭配 `on-primary: #F4EAD5` 古董紙色反字，禁止反白為 `#FFFFFF`）。
- **secondary（`#4A372C`）／ accent（`#8C6239`）**：老木鉛字架深褐與復古黃銅褐，用於導覽次要標識、銅版插畫裝飾線條或細節分隔點綴，嚴禁任何現代霓虹色。
- **border-dashed（`#7D6453`）／ border-subtle（`#CBB99B`）**：分別用於票根卡片虛線邊框（`dashed border`）、票根裁切線與紙面淡折痕細線。
- **stamp-bg（`rgba(184, 51, 42, 0.08)`）**：極淡硃砂印泥透紙底色，讓方形印章標記自然融入泛黃紙纖維之中。
- **danger（`#9E2A22`）**：深印泥警示紅，專用於預約表單輸入錯誤狀態提示。

## Typography

- **字型搭配**：
  - **標題、商號名稱與按鈕（Display / Headline / Title / Label）**：統一使用 **Noto Serif TC**（`wght: 700`），重現台灣老印刷行厚實典雅的繁體中文明體鉛字神韻；`Songti TC` 與 `serif` 僅作為系統備援。
  - **內文（Body）**：使用 **Noto Serif TC**（`wght: 400, 500`），搭配寬裕行高 `1.85`，讓段落如書頁排印般從容可讀。
  - **編號與票號資訊（Mono）**：使用 **Space Mono**（`wght: 400, 700`），專用於復古票號（`NO. 1968-01`、`NO. 1968-02`、`NO. 1968-03`）、創業年份（`1968`）、營業時間（`10:00–18:00`）與序號刻度，營造機械打字機與鉛字號碼機的精準感。
- **Google Fonts CDN**：

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+TC:wght@400;500;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
```

- **響應式字級調整**：
  - 桌機版：`display` 48px、`headline` 32px、`title` 22px、`body` 16px、`label` 16px、`mono` 13px。
  - 手機版（`< 768px`）：`display` 調整為 32px、`headline` 調整為 24px、`title` 20px，`body` 維持 16px（行高 1.8）、`label` 15px、`mono` 12px，確保繁體中文明體筆畫在小螢幕依然清晰銳利。
- **活版排版細節**：
  - 中文標題建議設定 `letter-spacing: 0.08em`，內文 `0.04em`，按鈕文字 `0.12em`；所有 `Space Mono` 數字編號加上 `font-variant-numeric: tabular-nums` 與 `letter-spacing: 0.1em`，呈現等寬排印的復古規格感。

## Layout

- **頁面外圍雙層復古印刷線框（Double Vintage Print Border）**：
  - 全站頁面包裹於雙層線框內，模擬傳統活版紀念證書、昭和時期廣告傳單與印刷樣張的裝裱邊界。
  - 桌機版外邊距留白 `16px`～`24px` 露出 `surface（#F4EAD5）` 紙邊，外框線 `2px solid #2A1B15`（`page-frame-outer`），向內推入 `6px` 間距後繪製內細框 `1px solid #2A1B15`（`page-frame-inner`）。
  - 手機版（`< 768px`）外邊距收斂為 `8px`，雙線框內距維持 `4px`，確保內容區域不受擠壓。
- **頁面寬度與留白**：
  - 內框之中內容最大寬度為 `1080px`，置中對齊，左右內距桌機 `48px`、手機 `20px`。
  - 各大區塊上下留白桌機為 `80px`（`spacing.section`）、手機為 `48px`，保有古典書刊的疏朗氣韻。
- **各區塊版面配置**：
  - **刊頭導覽列（Header）**：採雙細線或 `2px solid #2A1B15` 底線區隔。左側呈現「日新印刷所 · 昭和四十三年創業」，右側排列「鉛字博物館」、「體驗預約」、「紙品選物」三項連結；手機版改為上下兩列或精簡文字連結列，維持無漢堡彈窗的單純紙本感。
  - **主視覺區（Hero）**：採用報刊頭版式非對稱雙欄或偏左編排（左側放置主標語、副標語與「預約活版體驗」主按鈕；右側上方落款「老舖認證」方形硃砂紅印章，可輔以極簡活版鉛字格線裝飾）。手機版將印章收納於主標語右上方，保持視覺焦點集中。
  - **三大工坊體驗**：桌機為 3 欄等寬票根卡片網格（`grid-template-columns: repeat(3, 1fr)`，`gap: 24px`）；平板為 2 欄；手機為 1 欄垂直堆疊。卡片頂部保留票根號碼列與虛線裁切分隔。
  - **商號資訊與頁尾（Footer）**：以 `2px solid #2A1B15`（上粗下細雙線）分隔，採 `section-alt（#E8DABE）` 底色，桌機以左右分欄呈現商號地址、營業時間與版權宣告；手機改為置左單欄堆疊。

## Elevation & Depth

- **嚴禁模糊陰影與光暈**：全面禁止現代網頁常見的 `box-shadow: 0 10px 30px rgba(...)` 柔和模糊陰影、毛玻璃（Glassmorphism）與發光效果。
- **紙本與印刷線條分層原則**：
  - **層級一（線框裝裱）**：以頁面外圍「外粗 2px、內細 1px」雙層線框界定紙張舞台，表現印刷版心範圍。
  - **層級二（紙色階差）**：透過 `surface（#F4EAD5）`、`surface-card（#FAF3E3）` 與 `surface-alt（#E8DABE）` 三階復古紙色自然區隔主背景、票根卡片與頁尾，不依賴重疊投影。
  - **層級三（銳利墨印壓痕）**：主要按鈕與重點卡片若需強化按壓層次，僅可使用極克制的 `2px 2px 0 #2A1B15` 實色無模糊位移（`blur: 0`），模擬鉛版套印微錯位或木刻版畫的硬邊界。

## Shapes

- **極簡裁紙邊緣（嚴禁大圓角膠囊）**：
  - 全站元件採用裁紙直角（`rounded.none: 0px`）或極微導角（`rounded.xs: 2px`、`rounded.sm: 4px`），嚴禁任何 `rounded-full`、`999px` 大圓角膠囊或現代圓潤按鈕。
- **雙層復古印刷線框結構**：
  - 頁面最外圍使用 `border: 2px solid #2A1B15` 實線框，內部 `padding: 6px` 再包覆 `border: 1px solid #2A1B15` 實線框；角落可於內框四角點綴極細小的十字定位線（Registration Marks）或幾何角花，呼應傳統印刷對位記號。
- **票根虛線邊框卡片（Dashed Ticket Card）**：
  - 卡片主體外框採 `1.5px dashed #7D6453`（或 `2px dashed #7D6453`）票根虛線邊框，內部上方以 `1px dashed #7D6453` 橫向虛線切出「票頭區」（左側放「壹／貳／參」大寫漢字序號，右側放 `Space Mono` 復古票號 `NO. 1968-01`）。
  - 可於票頭虛線兩側邊緣製作半圓形紙張撕口壓痕（背景色取 `surface: #F4EAD5` 遮罩），呈現可沿虛線撕下的實體車票／體驗券手感。
- **方形紅印章裝飾（「老舖認證」）**：
  - 固定為 `72px × 72px` 正方形印章（`rounded: 0px`），外框採 `2.5px solid #B8332A`（內部可再加 `1px solid #B8332A` 內線或採 2×2 田字直排「老舖認證」四字），文字與框線皆為硃砂印章紅 `#B8332A`，背景為 `stamp-bg（rgba(184, 51, 42, 0.08)）`，整體微傾 `-4deg`，呈現老師傅手工落款蓋印的真實質感。
- **「壹、貳、參」與復古票號編排**：
  - 三張體驗卡片固定以「壹」、「貳」、「參」作為視覺首字錨點（`#B8332A` 硃砂紅、Noto Serif TC 700），並以直式細線或 `·` 符號銜接名稱，右上方對齊 `NO. 1968-01`～`NO. 1968-03` 編號。

## Motion & Micro-interaction

- **按鈕壓印手感**：
  - 主要按鈕「預約活版體驗」平時維持 `2px 2px 0 #2A1B15` 銳利墨邊；Hover 時背景由 `#B8332A` 沉澱為 `#96261E`，並位移 `translate(1px, 1px)`、實色邊緣縮為 `1px 1px 0 #2A1B15`（`150ms ease-out`），模擬圓盤機壓印入紙的沉實觸感。
- **票根卡片互動**：
  - Hover 時票根虛線邊框由 `#7D6453` 加深為 `#2A1B15`，右上角 `Space Mono` 票號由 `#6B5446` 轉為 `#B8332A` 硃砂紅（`180ms ease-out`），不進行卡片放大縮放或大幅上浮，維持老印刷品的端莊穩重。
- **導覽連結互動**：
  - Hover 時文字轉為硃砂紅 `#B8332A`，下方浮現 `1px solid #B8332A` 細實線底線。
- **動效克制與無障礙**：
  - 嚴禁彈跳、連續閃爍、流光掃過或視差滾動等現代動態效果。
  - 全面遵循 `@media (prefers-reduced-motion: reduce)`，關閉所有位移動畫。

## Voice & Content Strategy

- **語氣個性**：猶如一位在太原路巷弄守著鉛字架五十餘年的老師傅，說話沉穩謙和、講究工序細節，對紙張與油墨懷抱敬意，沒有絲毫商業喧嘩。
- **用語特色**：
  - 保留傳統商號紀年與排印習慣：例如「昭和四十三年創業」、「壹 · 拾字名片體驗」、「貳 · 活版節氣明信片」、「參 · 百年老紙選物櫃」、「謹製」。
  - 強調手感動作與媒材實感：「親手撿字、上墨、壓印」、「圓盤機」、「棉紙名片」、「雙色套印」、「日本竹尾美術紙」。
- **禁止用語**：嚴禁出現「限時搶購」、「爆款體驗」、「立即下單」、「文創賦能」、「沉浸式元宇宙體驗」等電商促銷或現代科技詞彙。

## Components

- **頁面雙層復古印刷線框（`page-frame-outer`、`page-frame-inner`）**：
  - 外層 `2px solid #2A1B15`，內距 `6px`，內層 `1px solid #2A1B15`，包覆全站刊頭、主視覺、工坊票根與頁尾。
- **刊頭導覽列（Header）**：
  - 底部配置 `divider`（上 `2px solid #2A1B15`、間隔 `3px`、下 `1px solid #2A1B15` 雙層印刷橫線）。
  - 左側商號「日新印刷所 · 昭和四十三年創業」採 `Noto Serif TC（700）`，右側「鉛字博物館」、「體驗預約」、「紙品選物」連結採 `Noto Serif TC（500/700）`。
- **主視覺區與印章落款（Hero & `stamp-seal`）**：
  - 右側配置 `72px × 72px` 方形紅印章「老舖認證」（雙字直排「老舖／認證」或田字排列，外框 `2.5px solid #B8332A`、`rotate(-4deg)`）。
  - 主標語「每一枚鉛字，都壓印著紙張的呼吸」使用 `typography.display`（`Noto Serif TC 700`）；副標語使用 `typography.body`。
  - 主要按鈕「預約活版體驗」使用 `button-primary`（`#B8332A` 底、`#F4EAD5` 字、`Noto Serif TC 700`、`rounded: 2px`）。
- **三大工坊體驗票根卡片（`ticket-card`、`numeral-badge`、`ticket-serial`）**：
  - **卡片 1**：`壹 · 拾字名片體驗`｜票號 `NO. 1968-01`｜「親手在鉛字架尋找姓名，用圓盤機壓印 20 張棉紙名片」
  - **卡片 2**：`貳 · 活版節氣明信片`｜票號 `NO. 1968-02`｜「雙色套印經典銅版插畫與二十四節氣詩句」
  - **卡片 3**：`參 · 百年老紙選物櫃`｜票號 `NO. 1968-03`｜「日本竹尾美術紙、手工筆記本與黃銅印章收藏」
  - 卡片外框採 `1.5px dashed #7D6453`，票頭底線採 `1px dashed #7D6453`，序號「壹、貳、參」採 `Noto Serif TC 700` 硃砂紅，票號 `NO. 1968-01`～`03` 採 `Space Mono 700`。
- **預約表單欄位與商號頁尾（`input`、`input-error`、`section-alt`）**：
  - 週末工作坊場次預約欄位使用 `surface-card（#FAF3E3）` 底色與 `1.5px solid #2A1B15` 直角框線（`rounded: 2px`），錯誤提示使用 `danger（#9E2A22）`。
  - 頁尾使用 `section-alt（#E8DABE）` 呈現「台北市大同區太原路 97 巷 13 號」、「週三至週日 10:00–18:00」（時間數字套用 `Space Mono`）與「日新印刷所 謹製 © 2026」。

## Do's and Don'ts

- **Do**：全站基底使用泛黃古董紙（`#F4EAD5`）、深咖啡墨字（`#2A1B15`）與硃砂印章紅（`#B8332A`），維持低飽和、高對比的老印刷品溫潤視覺。
- **Do**：頁面最外圍務必實作雙層復古印刷線框（外粗 `2px solid #2A1B15`、內細 `1px solid #2A1B15`），強化印刷版心的儀式感。
- **Do**：三大工坊體驗嚴格採用票根虛線邊框（`dashed border`），並結合「壹、貳、參」大寫漢字與 `Space Mono` 復古票號（`NO. 1968-01`～`03`），主視覺右側落款「老舖認證」方形紅印章。
- **Do**：全站主要標題與按鈕統一使用 Google Fonts `Noto Serif TC（700）`，編號與時間票號統一使用 `Space Mono`。
- **Don't**：嚴禁出現任何純白（`#FFFFFF`）或純黑（`#000000`），包括按鈕文字、卡片背景與線框皆不得使用。
- **Don't**：嚴禁使用現代霓虹色、彩色高亮螢光色或任何 CSS 線性／放射漸層（`linear-gradient`、`radial-gradient`）。
- **Don't**：嚴禁使用大圓角膠囊按鈕或標籤（如 `border-radius: 999px`、`24px`），所有圓角應控制在 `0px`–`4px` 之間。
- **Don't**：嚴禁使用模糊陰影（如 `box-shadow: 0 8px 24px rgba(0,0,0,0.12)`）或毛玻璃效果，避免破壞復古活版印刷的平面真實感。

## Changelog

- v1.0（2026-12-02）：依據 `2026_12_02/PRD.md` 建立「日新印刷所 Jih-Hsin Press」復古懷舊紙本風（Retro / Vintage Print）第一版設計規範。
