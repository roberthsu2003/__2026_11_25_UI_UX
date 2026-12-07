---
version: alpha
name: 草地小誌祭 Zine & Picnic
description: 以手繪拼貼小誌美學打造的戶外獨立出版市集活動頁，結合暖米牛皮紙、炭黑墨線、螢光筆標記與彩色紙膠帶，呈現翻閱手作刊物般的溫暖草地氛圍。

colors:
  primary: "#2D6A4F"
  primary-hover: "#1F4D39"
  on-primary: "#FBF5E9"
  secondary: "#B83B2A"
  accent: "#FDE047"
  on-accent: "#1C1917"
  surface: "#FBF5E9"
  surface-alt: "#F3E9D2"
  surface-card: "#FFFDF7"
  text: "#1C1917"
  text-muted: "#57534E"
  border: "#1C1917"
  border-subtle: "#D6CBB8"
  tape-coral: "rgba(244, 114, 102, 0.72)"
  tape-mint: "rgba(110, 198, 165, 0.72)"
  tape-sky: "rgba(125, 185, 222, 0.72)"
  danger: "#B91C1C"

typography:
  display:
    fontFamily: "'Klee One', 'Zen Maru Gothic', sans-serif"
    fontSize: 52px
    fontWeight: 600
    lineHeight: 1.25
  headline:
    fontFamily: "'Klee One', 'Zen Maru Gothic', sans-serif"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.3
  title:
    fontFamily: "'Klee One', 'Zen Maru Gothic', sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.4
  body:
    fontFamily: "'Noto Sans TC', sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.75
  label:
    fontFamily: "'Noto Sans TC', sans-serif"
    fontSize: 15px
    fontWeight: 700
    lineHeight: 1.4

rounded:
  sm: 4px
  md: 8px
  lg: 12px
  full: 999px

spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  section: 88px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: 14px
    height: 48px
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.text}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: 14px
    height: 48px
  button-secondary-hover:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
  highlight-badge:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 4px
  tag-accent:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 6px
  card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.text}"
    rounded: "{rounded.sm}"
    padding: 24px
  card-meta:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.text-muted}"
    typography: "{typography.label}"
  washi-tape-coral:
    backgroundColor: "{colors.tape-coral}"
    width: 96px
    height: 26px
  washi-tape-mint:
    backgroundColor: "{colors.tape-mint}"
    width: 96px
    height: 26px
  washi-tape-sky:
    backgroundColor: "{colors.tape-sky}"
    width: 96px
    height: 26px
  section-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text}"
  input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.text}"
    rounded: "{rounded.sm}"
    height: 48px
  input-error:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.danger}"
  divider:
    backgroundColor: "{colors.border}"
    height: 2px
  page:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
---

# 草地小誌祭 Zine & Picnic 設計規範

## Overview

- **風格**：手繪拼貼雜誌風（Zine & Scrapbook 美學）。像是在秋日晴朗的華山大草原野餐墊上，翻開一本由獨立插畫家手工裝訂、貼滿紙膠帶與螢光筆重點的孔版印刷（Risograph）活動小誌。整體充滿手工溫度與親切的紙本觸感，絕非冰冷工整的企業科技網頁。
- **目標對象**：喜歡獨立出版、插畫貼紙、手作網版印刷、手繪創作與假日草地野餐的大學生與文創愛好者。
- **核心頁面架構**（對應 `PRD.md`）：
  1. **塗鴉感導覽列（Header）**：左側「草地小誌祭 ✎」、右側「出攤名單／手繪小教室／野餐地圖」與「免費登記逛展」按鈕。
  2. **主視覺區（Hero）**：主標語「帶一塊野餐墊，把喜歡的小誌帶回家」、副標語「80 位獨立創作者、手作網版印刷體驗、草地吉他彈唱，這個週末在華山大草原見！」，搭配雙行動按鈕。
  3. **三大市集角落**：三張頂部貼上半透明彩色紙膠帶、輕微不對稱旋轉的剪貼卡片（獨立小誌交換角、隨手網版印刷攤、草地塗鴉接力牆）。
  4. **活動資訊與頁尾（Footer）**：呈現時間地點（`2026.11.14–15 11:00–17:30｜台北華山中央藝文公園`）、聯絡信箱（`hi@zine-picnic.example`）與「草地小誌祭籌備小組 手工整理 © 2026」。
- **最重要的行動**：引導訪客點擊「免費登記逛展」或「創作者攤位報名」。

## Colors

- **surface（`#FBF5E9`）**：全站主背景，呈現暖米牛皮紙底色；可搭配極細微紙張纖維感，禁止使用冰冷純白或漸層背景。
- **surface-alt（`#F3E9D2`）**：深一階再生牛皮紙色，用於頁尾（Footer）或區塊交替底色，與 `surface` 形成柔和的紙張分層。
- **surface-card（`#FFFDF7`）**：暖象牙剪貼紙色，專門用於三大市集角落卡片與次要按鈕底色，避免使用 `#FFFFFF` 造成刺眼與科技感。
- **text / border（`#1C1917`）**：手繪炭黑墨色，同時作為主要文字、元件主框線（`2px solid #1C1917`）與紙本硬陰影的統一墨色。
- **text-muted（`#57534E`）**：暖炭灰，用於副標語輔助資訊、活動時間地點、卡片註記與頁尾版權文字。
- **primary（`#2D6A4F`）／ primary-hover（`#1F4D39`）**：草地墨綠，僅用於最高優先級的主要行動按鈕（「免費登記逛展」）與重要互動連結，搭配 `on-primary（#FBF5E9）` 確保高對比度。
- **accent（`#FDE047`）**：螢光筆黃，專門作為主視覺大標語與區塊標題後方的「半歪斜螢光筆高亮底塊」，以及次要按鈕 hover 填色，不可大面積鋪滿整個區塊背景。
- **secondary（`#B83B2A`）**：孔版朱紅，僅作為活動日期印章標籤（`tag-accent`）或少量點綴重點使用，一個畫面最多出現 1–2 處。
- **tape-coral／tape-mint／tape-sky**：半透明彩色紙膠帶三色（珊瑚粉 `rgba(244, 114, 102, 0.72)`、薄荷綠 `rgba(110, 198, 165, 0.72)`、晴空藍 `rgba(125, 185, 222, 0.72)`），專用於三大市集角落卡片頂部中央的 Washi Tape 裝飾條。

## Typography

- **字型搭配**：
  - **標題字型（Display / Headline / Title）**：優先使用 **Klee One**（`wght: 400, 600`），筆畫帶有鋼筆與鉛筆手寫的溫度感；若特定標題需要更飽滿圓潤的粗體視覺，可改用 **Zen Maru Gothic**（`wght: 700`）作為替代或備援字型。
  - **內文與介面標籤（Body / Label）**：使用 **Noto Sans TC**（`wght: 400, 500, 700`），確保繁體中文長句、活動時間地點與按鈕文字在任何尺寸皆清晰易讀。
- **Google Fonts CDN**：

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Klee+One:wght@400;600&family=Noto+Sans+TC:wght@400;500;700&family=Zen+Maru+Gothic:wght@500;700&display=swap" rel="stylesheet">
```

- **響應式字級調整**：
  - 桌機版：`display` 52px、`headline` 34px、`title` 22px、`body` 16px、`label` 15px。
  - 手機版（`< 768px`）：`display` 調整為 34px、`headline` 調整為 26px、`title` 調整為 20px，`body` 維持 16px（行高 1.75）確保閱讀舒適度。
- **排版細節**：標題文字適當加入 `letter-spacing: 0.04em`，避免螢光筆底塊與文字過於緊貼。

## Layout

- **頁面寬度與留白**：
  - 桌機內容最大寬度 `1120px`（近似實體獨立刊物跨頁比例），置中對齊；手機版左右留白固定 `20px`。
  - 區塊上下間距桌機為 `88px`（`spacing.section`），手機為 `56px`，讓暖米牛皮紙底色保有充足的留白呼吸感。
- **各區塊版面配置**：
  - **塗鴉感導覽列（Header）**：單列彈性排布，左側放置品牌名稱「草地小誌祭 ✎」，右側排列三個文字連結與「免費登記逛展」主按鈕；手機版收納文字連結並保留品牌名稱與主按鈕（或手繪三條線漢堡選單）。
  - **主視覺區（Hero）**：採用略帶不對稱感的拼貼編排（主標語與雙按鈕居左或微偏左，搭配少量手繪 SVG 星星與波浪底線留白裝飾），避免呆板僵硬的置中企業 Banner。
  - **三大市集角落**：桌機為 3 欄網格（`grid-template-columns: repeat(3, 1fr)`，`gap: 32px`），預留足夠間距避免微傾斜卡片邊角互撞；平板為 2 欄；手機為 1 欄垂直堆疊（上下間距 `36px`，上方保留紙膠帶突出空間 `padding-top: 20px`）。
  - **活動資訊與頁尾（Footer）**：以 `2px dashed #1C1917`（或手繪波浪分隔線）與上方內容區隔，採 `surface-alt` 滿版底色，內部以簡潔兩欄（桌機）或單欄（手機）呈現時間地點、聯絡信箱與手工整理版權宣告。

## Elevation & Depth

- **無模糊漸層陰影**：不使用科技感的大範圍柔和模糊陰影（如 `box-shadow: 0 12px 32px rgba(0,0,0,0.1)`），改以實體紙張疊放與孔版錯位印製的**實色硬陰影（Hard Offset Shadow）**搭配手繪墨線建立層次：
  - **基準框線**：所有卡片、按鈕與輸入框一律使用 `2px solid #1C1917` 炭黑墨線。
  - **剪貼卡片層次**：`box-shadow: 4px 4px 0 #1C1917`，表現剪貼紙卡貼在牛皮紙上的厚實邊緣。
  - **互動按鈕層次**：`box-shadow: 3px 3px 0 #1C1917`，強化可點擊的實體印章／貼紙手感。
  - **紙膠帶浮貼層次**：Washi Tape 位於卡片上方 `z-index: 2`（`position: absolute; top: -13px; left: 50%`），略微超出卡片頂部邊緣，以半透明色彩疊透出底下的墨線與紙色，不加厚重陰影。

## Shapes

- **元件圓角**：
  - 剪貼卡片與表單輸入框使用極小圓角 `rounded.sm（4px）` 或近直角裁紙邊緣，呈現手工裁剪紙片的俐落感。
  - 按鈕使用 `rounded.md（8px）`，兼具手繪親切感與清楚的點擊邊界。
  - 印章式分類標籤使用膠囊形 `rounded.full（999px）`。
- **標題螢光筆黃底塊**：
  - 使用偽元素 `::before` 或行內包裝層放置於標題文字後方（`z-index: -1`），背景為 `#FDE047`，套用半歪斜變形 `transform: rotate(-1.2deg) skewX(-6deg)`，高度約佔文字下方 45%–60%，呈現用寬頭螢光筆隨手畫過重點的視覺效果。
- **卡片微不對稱旋轉（嚴格維持 ±2 度內）**：
  - 第 1 張卡片（獨立小誌交換角）：`transform: rotate(-2deg)`
  - 第 2 張卡片（隨手網版印刷攤）：`transform: rotate(1.5deg)`
  - 第 3 張卡片（草地塗鴉接力牆）：`transform: rotate(-1deg)`
  - 手機版可等比收斂至 `-1deg / 1deg / -0.5deg`，確保小螢幕閱讀依然平穩舒適。
- **紙膠帶裝飾條（Washi Tape）**：
  - 尺寸 `96px × 26px`，置於卡片頂部正中央上方，各自微調角度（約 `-2.5deg`、`2deg`、`-1.5deg`），左右兩端可透過 CSS `clip-path` 或輕微鋸齒 SVG 表現手撕紙膠帶邊緣。
- **手繪感 SVG 點綴**：
  - 少量使用單色炭黑（`stroke="#1C1917"`, `stroke-width="2"`, `stroke-linecap="round"`, `fill="none"`）的手繪波浪底線（置於導覽列 hover 或重點詞彙下方）與手繪五角星／閃爍塗鴉（點綴在 Hero 標題側邊或區塊標題旁）。

## Motion & Micro-interaction

- **按鈕按壓回饋（印章手感）**：
  - Hover 時按鈕向右下位移 `translate(2px, 2px)`，硬陰影由 `3px 3px 0 #1C1917` 縮減為 `1px 1px 0 #1C1917`，過渡時間 `150ms ease-out`，模擬按下實體橡皮印章的手感。
  - 次要按鈕 hover 時背景由 `surface-card（#FFFDF7）` 轉為螢光筆黃 `accent（#FDE047）`。
- **剪貼卡片互動**：
  - 滑鼠移至傾斜卡片時，以 `200ms ease-out` 輕微回正至 `rotate(0deg) translateY(-4px)`，硬陰影微擴至 `6px 6px 0 #1C1917`，方便閱讀文字並呈現拿起小卡片端詳的親切互動。
- **動效克制原則**：
  - 不使用連續循環的晃動、彈跳、閃爍或科技感視差滾動動畫。
  - 全面支援 `@media (prefers-reduced-motion: reduce)`，在系統開啟減少動態時停用位移動畫。

## Voice & Content Strategy

- **語氣個性**：像認識已久的獨立插畫家朋友，坐在華山草地的野餐墊上熱情招呼你來翻翻剛印好的新書——自然、真誠、帶著手作溫度與一點俏皮感。
- **文案風格**：
  - 使用具體生活畫面（如「帶一塊野餐墊」、「3 分鐘把圖案印在自己的帆布袋上」、「超大卷牛皮紙與彩色麥克筆」、「手工整理」）。
  - 行動呼籲直白友善：「免費登記逛展」、「創作者攤位報名」。
- **禁止用語**：不使用電商促銷口吻（如「限時秒殺」、「最後倒數」、「立即搶購」），也不使用生硬的商業科技行話（如「一站式生態系」、「賦能創作者」）。

## Components

- **塗鴉感導覽列（Header）**：
  - 底色採用 `page`（`surface: #FBF5E9`），底部加上 `divider`（`2px solid` 或 `2px dashed #1C1917`）分隔。
  - 左側「草地小誌祭 ✎」使用 `typography.title`，右側連結「出攤名單、手繪小教室、野餐地圖」hover 時於文字下方顯示手繪感 SVG 波浪底線，最右側配置 `button-primary`（「免費登記逛展」）。
- **螢光筆標題區塊（Hero & Section Titles）**：
  - 主視覺主標語使用 `typography.display`，區塊標題使用 `typography.headline`，關鍵詞後方墊入 `highlight-badge`（`#FDE047`）半歪斜螢光筆底塊，側邊點綴 1–2 個手繪炭黑 SVG 星星塗鴉。
- **主要按鈕（「免費登記逛展」）** → `button-primary`、`button-primary-hover`
  - 搭配 `2px solid #1C1917` 框線與 `3px 3px 0 #1C1917` 硬陰影；每個主要視窗焦點維持一顆最醒目的主按鈕。
- **次要按鈕（「創作者攤位報名」）** → `button-secondary`、`button-secondary-hover`
  - 暖象牙底色 `#FFFDF7` 配 `2px solid #1C1917` 墨線與硬陰影，hover 轉為螢光筆黃 `#FDE047`。
- **三大市集角落剪貼卡片** → `card`、`card-meta`、`washi-tape-coral`、`washi-tape-mint`、`washi-tape-sky`
  - **卡片 1｜獨立小誌交換角**：整體旋轉 `-2deg`，頂部中央貼上 `washi-tape-coral` 珊瑚粉紙膠帶。
  - **卡片 2｜隨手網版印刷攤**：整體旋轉 `1.5deg`，頂部中央貼上 `washi-tape-mint` 薄荷綠紙膠帶。
  - **卡片 3｜草地塗鴉接力牆**：整體旋轉 `-1deg`，頂部中央貼上 `washi-tape-sky` 晴空藍紙膠帶。
  - 每張卡片皆具 `2px solid #1C1917` 框線與 `4px 4px 0 #1C1917` 硬陰影，標題用 `typography.title`，內文用 `typography.body`。
- **活動登記表單與頁尾** → `input`、`input-error`、`section-alt`、`divider`
  - 表單欄位採 `2px solid #1C1917` 框線，錯誤狀態改為 `danger（#B91C1C）` 並以手繪小提醒呈現；頁尾採用 `section-alt（#F3E9D2）` 呈現時間地點、信箱與版權宣告。

## Do's and Don'ts

- **Do**：全站統一維持暖米牛皮紙底色（`#FBF5E9`）、手繪炭黑墨線（`2px solid #1C1917`）與實色硬陰影，營造真實的紙本拼貼與獨立小誌觸感。
- **Do**：三大市集角落卡片嚴格套用 `-2deg`、`1.5deg`、`-1deg` 的微不對稱旋轉，並在頂部中央搭配三色半透明紙膠帶，hover 時柔和回正方便閱讀。
- **Do**：標題後方的螢光筆黃（`#FDE047`）底塊與手繪 SVG 波浪線／星星保持點綴節制，讓文字主次分明且保有紙面呼吸空間。
- **Do**：載入 Google Fonts 的 `Klee One`（或 `Zen Maru Gothic 700`）與 `Noto Sans TC`，確保繁體中文手寫標題與清楚內文的層次對比。
- **Don't**：千萬不要設計成工整對稱、制式無聊的科技公司或 SaaS 產品網頁（嚴禁毛玻璃 Glassmorphism、柔和發光陰影、霓虹漸層與冷色科技藍紫）。
- **Don't**：不要使用冰冷的純白（`#FFFFFF`）或任何漸層色作為頁面或卡片背景。
- **Don't**：卡片旋轉角度絕對不可超過 `±2deg`，以免破壞排版平衡或讓內文歪斜難以閱讀。
- **Don't**：不要以大量系統彩色 emoji 取代手繪炭黑 SVG 塗鴉（僅保留 `PRD.md` 指定品牌字樣「草地小誌祭 ✎」中的鉛筆符號）。

## Changelog

- v1.0（2026-12-02）：依據 `2026_11_30/PRD.md` 與 `DESIGN_template.md` 建立「草地小誌祭 Zine & Picnic」手繪拼貼雜誌風（Zine Collage）第一版設計規範。
