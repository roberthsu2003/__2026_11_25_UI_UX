---
version: alpha
name: Swiss Grid System — 瑞士國際主義格線設計系統
description: 專為 Google Stitch 打造的瑞士國際主義排版風格（Swiss International Typographic Style）設計系統，以外顯式 1px 黑色直線網格、紅黑白三色極簡張力、完全 0px 直角幾何、靠左對齊超大粗體標題、IBM Plex Mono 等寬編號與非對稱 8:4 欄格結構構成。

colors:
  primary: "#E5322D"
  primary-hover: "#0A0A0A"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  surface-inverse: "#0A0A0A"
  text: "#0A0A0A"
  text-inverse: "#FFFFFF"
  text-muted: "rgba(10, 10, 10, 0.64)"
  border: "#0A0A0A"
  danger: "#E5322D"

typography:
  display:
    fontFamily: "'Inter', 'Noto Sans TC', sans-serif"
    fontSize: 68px
    fontWeight: 900
    lineHeight: 1.08
  headline:
    fontFamily: "'Inter', 'Noto Sans TC', sans-serif"
    fontSize: 40px
    fontWeight: 800
    lineHeight: 1.15
  title:
    fontFamily: "'Inter', 'Noto Sans TC', sans-serif"
    fontSize: 24px
    fontWeight: 800
    lineHeight: 1.25
  body:
    fontFamily: "'Inter', 'Noto Sans TC', sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "'Inter', 'Noto Sans TC', sans-serif"
    fontSize: 14px
    fontWeight: 800
    lineHeight: 1.2
  mono-display:
    fontFamily: "'IBM Plex Mono', monospace"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.0
  mono:
    fontFamily: "'IBM Plex Mono', monospace"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.4

rounded:
  none: 0px

spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  section: 96px

components:
  page:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
  grid-container:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    border: "1px solid {colors.border}"
  grid-cell:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    border: "1px solid {colors.border}"
    rounded: "{rounded.none}"
    padding: 24px
  grid-cell-inverse:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.text-inverse}"
    border: "1px solid {colors.border}"
    rounded: "{rounded.none}"
    padding: 24px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: 16px
    height: 48px
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    border: "1px solid {colors.border}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: 16px
    height: 48px
  button-secondary-hover:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.text-inverse}"
  index-number:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.mono-display}"
    rounded: "{rounded.none}"
  tag-mono:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.text-inverse}"
    typography: "{typography.mono}"
    rounded: "{rounded.none}"
    padding: 4px
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    border: "1px solid {colors.border}"
    rounded: "{rounded.none}"
    height: 48px
  input-error:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.danger}"
  divider:
    backgroundColor: "{colors.border}"
    height: 1px
---

# Swiss Grid System 瑞士國際主義格線設計規範

## Overview

- **風格**：瑞士國際主義排版風格（Swiss International Typographic Style，又稱 Swiss Style）。源於 1950 年代瑞士蘇黎世與巴塞爾的現代主義平面設計運動，核心精神為「客觀、理性、秩序與資訊清晰度」。本系統將實體海報與建築藍圖的數學結構帶入 Google Stitch 數位介面，透過**外顯式 1px 黑色直線網格（Visible Grid）**、**紅黑白三色極簡視覺張力**、**完全直角（0px）幾何邊界**、**非對稱欄位比例**以及**超大靠左對齊無襯線粗體標題**，打造毫無多餘裝飾的高辨識度現代主義系統。
- **適用場景與目標對象**：設計展覽、建築與工業設計品牌、字體排印工坊、現代藝文出版、設計系統文件與高資訊密度的編輯式網頁（Editorial Web）。
- **版面核心骨架**：
  1. **格線導覽列（Header）**：貫穿全幅的 `1px solid #0A0A0A` 底線分隔，左側配置極粗無襯線品牌字標，右側以等寬編號索引（`01 / 02 / 03`）搭配直角導覽項目。
  2. **非對稱主視覺區（Asymmetric Hero）**：以 `8 : 4` 欄位分割，左側 8 欄擺放超大號靠左對齊粗體主標語，右側 4 欄配置精簡摘要、`IBM Plex Mono` 座標資訊與瑞士紅（`#E5322D`）直角主按鈕。
  3. **編號格線內容模組（Numbered Grid Modules）**：以相鄰共用 1px 黑線的等分或多欄格線排列，每格左上角置入醒目的 `01 / 02 / 03` 等寬數字編號，搭配靠左粗體標題與純文字說明。
  4. **高對比結構化頁尾（Footer）**：採 `surface-inverse（#0A0A0A）` 黑底白字反轉或嚴謹 12 欄格線呈現聯絡資訊、座標與版權聲明。

## Colors

- **嚴格三色系統（Red / Black / White Only）**：全站色彩嚴格限制在純白（`#FFFFFF`）、極深墨黑（`#0A0A0A`）與瑞士紅（`#E5322D`）三色之中，視覺面積建議維持 **約 80% 白、15% 黑、5% 瑞士紅** 的黃金比例，絕不允許出現第四種裝飾色或任何 CSS 漸層。
- **surface（`#FFFFFF`）**：全站主畫布與一般網格儲存格底色，提供最大化的負空間留白與純粹光學對比。
- **surface-inverse（`#0A0A0A`）**：純黑反轉區塊底色，用於頁尾（Footer）、焦點數據欄位或 `tag-mono` 標籤，搭配 `text-inverse（#FFFFFF）` 製造強烈黑白衝擊。
- **text / border（`#0A0A0A`）**：極深墨黑，同時擔任全站主要文字、外顯式 `1px` 直線網格、元件框線與水平／垂直分隔線。
- **text-muted（`rgba(10, 10, 10, 0.64)`）**：由主墨黑 `#0A0A0A` 透過透明度衍生的無彩度次要文字色，僅用於輔助說明或次要註記，確保不引入額外灰色系或第四色。
- **primary（`#E5322D`）／ primary-hover（`#0A0A0A`）**：經典瑞士印刷紅，僅用於最高優先級行動按鈕（搭配 `on-primary: #FFFFFF`）、大型 `01 / 02 / 03` 索引編號點綴與焦點狀態標記；Hover 時直接反轉為 `#0A0A0A` 純黑底白字。
- **danger（`#E5322D`）**：共用瑞士紅作為表單驗證錯誤提示色，貫徹三色系統的純粹性。

## Typography

- **字型搭配**：
  - **標題與介面文字（Display / Headline / Title / Body / Label）**：英文與數字優先採用 **Inter**，繁體中文採用 **Noto Sans TC**。標題層級強制使用極高字重 **`800`（ExtraBold）與 `900`（Black）**，搭配緊密行高與微負字距，營造如金屬活字緊密壓迫般的建築量感；內文採用 `400`（Regular）。
  - **等寬編號與系統參數（Mono-Display / Mono）**：統一採用 **IBM Plex Mono**（`wght: 400, 500, 700`），專用於章節與卡片大型編號（`01`、`02`、`03`）、欄格座標、日期年份與按鈕／連結前綴序號。
- **Google Fonts CDN**：

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;700&family=Inter:wght@400;700;800;900&family=Noto+Sans+TC:wght@400;700;800;900&display=swap" rel="stylesheet">
```

- **對齊與排版鐵則**：
  - **全站標題一律靠左對齊（`text-align: left`）**：無論大標、次標或卡片標題皆嚴格對齊左側格線垂直軸（Flush Left, Ragged Right），**嚴禁置中對齊（`text-align: center`）**。
  - **字距與數字對齊**：`display` 與 `headline` 英文設定 `letter-spacing: -0.03em`、中文設定 `letter-spacing: -0.01em`；所有 `IBM Plex Mono` 數字設定 `font-variant-numeric: tabular-nums` 與 `letter-spacing: 0.04em`。
- **響應式字級調整**：
  - 桌機版：`display` 68px（`900`）、`headline` 40px（`800`）、`title` 24px（`800`）、`body` 16px（`400`）、`label` 14px（`800`）、`mono-display` 36px（`700`）、`mono` 13px（`500`）。
  - 手機版（`< 768px`）：`display` 調整為 40px（`900`）、`headline` 調整為 28px（`800`）、`title` 調整為 20px（`800`）、`mono-display` 調整為 28px（`700`），`body` 維持 16px（行高 `1.65`）確保閱讀舒適度。

## Layout

- **外顯式 1px 黑色直線網格（Visible Grid）**：
  - 全站以 12 欄數學網格為核心架構，所有區塊邊界與欄位分隔線皆**直接顯示為 `1px solid #0A0A0A` 實線**，不隱藏格線。
  - **1px 線條合併原則（No Double Borders）**：相鄰儲存格不得各自繪製四周邊框造成重疊處變成 `2px` 粗線。實作上應由外層 `grid-container` 繪製上、左框線（`border-top: 1px solid #0A0A0A; border-left: 1px solid #0A0A0A`），每個子儲存格 `grid-cell` 僅繪製右、下框線（`border-right: 1px solid #0A0A0A; border-bottom: 1px solid #0A0A0A`），或採用 `gap: 1px; background-color: #0A0A0A` 搭配純白儲存格底色達成精準一致的 `1px` 網格線。
- **非對稱欄位比例（Asymmetric Column Ratios）**：
  - **8 : 4 比例（主視覺／重點區塊）**：左側佔 8 欄放置超大靠左粗體主標語與視覺留白；右側佔 4 欄放置摘要內文、等寬技術座標與行動按鈕，打破傳統對稱平庸感。
  - **4 : 8 比例（目錄／規格說明區塊）**：左側 4 欄置入大幅 `IBM Plex Mono` 編號（如 `01`）與章節名稱；右側 8 欄展開條列式說明或結構化資料。
  - **4 : 4 : 4 三欄均分（編號卡片列）**：於下方特色模組切出三等分格線（`01` / `02` / `03`），維持整齊垂直軸線。
- **容器寬度與斷點收斂**：
  - 桌機最大寬度可採滿版（`100%`）或固定最大版心 `1360px`（置中且左右緊貼 `1px` 外框），儲存格內距桌機固定 `24px`～`32px`、手機 `16px`～`20px`。
  - 平板（`< 1024px`）與手機（`< 768px`）將 8:4 與三欄網格依序收斂為單欄垂直堆疊，依然嚴守共用 `1px solid #0A0A0A` 水平分隔線，絕不將文字置中。

## Elevation & Depth

- **完全零陰影（Zero Elevation / Strictly Flat）**：
  - 本設計系統徹底排除任何 Z 軸立體高度概念，**嚴禁使用任何 `box-shadow`**（包含柔和模糊陰影、硬邊偏移陰影、內陰影與霓虹發光）。
- **平面層次建構方式**：
  - **格線切割**：以 `1px solid #0A0A0A` 幾何線條明確劃分資訊領域。
  - **字級懸殊對比**：利用 `68px`（`900`）主標與 `13px`（`IBM Plex Mono`）細部座標之間的極端比例差異建立視覺前後景。
  - **高反差反白區塊**：必要時將特定儲存格或頁尾反轉為 `surface-inverse（#0A0A0A）` 黑底白字或 `#E5322D` 紅底白字，以純粹色彩面積權重引導視線焦點。

## Shapes

- **完全直角幾何（`border-radius: 0px`）**：
  - 頁面中所有容器、網格儲存格、主次按鈕、等寬標籤、表單輸入框、選取框與圖片裁切邊緣，一律強制設定 `border-radius: 0px`，**嚴禁出現任何圓角（即使 2px、4px 亦不可）**。
- **等寬數字編號視覺語彙**：
  - 每個主要區塊與卡片皆於左上角或欄位起點配置明顯的兩位數等寬編號（`01`、`02`、`03`），使用 `IBM Plex Mono 700`（`36px`），與緊鄰的 `Inter / Noto Sans TC 800` 標題形成理性的座標對應關係。
- **線條規格一致性**：
  - 全站僅允許實線（`solid`）與 `1px` 寬度作為結構網格線；禁止虛線（`dashed`）、點線（`dotted`）或波浪手繪線條。

## Motion & Micro-interaction

- **機械式瞬時反轉（Crisp & Instant）**：
  - **主按鈕互動**：平時為瑞士紅 `#E5322D` 底、純白字；Hover 時以 `120ms linear` 直接反轉為極深墨黑 `#0A0A0A` 底、純白字，無任何位移或縮放。
  - **次按鈕互動**：平時為 `#FFFFFF` 白底黑框黑字；Hover 時直接反轉為 `#0A0A0A` 黑底白字。
  - **網格儲存格互動**：Hover 時該格內的 `01 / 02 / 03` 等寬編號由 `#0A0A0A` 瞬時切換為 `#E5322D`（或整格反轉為黑底白字），提供清晰俐落的索引回饋。
  - **導覽連結互動**：Hover 時文字由 `#0A0A0A` 切換為 `#E5322D`，或顯示 `1px solid #E5322D` 銳利底線。
- **嚴格禁止效果**：
  - 嚴禁彈簧緩動（bounce / spring）、卡片懸浮上移（`translateY`）、縮放（`scale`）、淡入位移或任何裝飾性背景動畫。
  - 支援 `@media (prefers-reduced-motion: reduce)`，確保動態敏感使用者零干擾。

## Voice & Content Strategy

- **語氣個性**：冷靜、精確、直接、去情緒化，如同瑞士鐵路時刻表或國際建築雙年展導覽手冊。
- **文案撰寫規範**：
  - 標題務必簡短有力，控制在 4–12 個字以內，充分發揮 `68px` 超粗體靠左排版的結構張力。
  - 善用明確數字、年份、規格與名詞短語（例如 `01 / 系統網格`、`2026.12`、`12-COLUMN GRID`），避免多餘的語助詞與修辭。
  - **禁止用語**：禁止感性雞湯、網路流行語、誇飾形容詞（如「超夢幻」、「療癒系」、「極致奢華」）以及任何促銷感嘆號。

## Components

- **外顯式格線導覽列（Header）**：
  - 採 `grid-container` 規範，底部貫穿 `1px solid #0A0A0A` 實線。
  - 左側佔 4 欄擺放全大寫或粗體標誌（`Inter / Noto Sans TC 900`），右側 8 欄靠左或等距格線排列導覽項目（搭配 `IBM Plex Mono` 小號編號 `01`、`02`、`03`）與一顆直角行動按鈕。
- **非對稱 8:4 主視覺區（Asymmetric Hero）**：
  - 左側 8 欄格線儲存格內放置 `68px`（`900`）靠左對齊超大標題，不加任何背景圖片遮罩或漸層。
  - 右側 4 欄透過垂直 `1px solid #0A0A0A` 格線切分，內部上下堆疊：`IBM Plex Mono` 索引標籤（`tag-mono`）、一段精簡靠左摘要（`body`），以及底部滿寬或靠左對齊的 `button-primary`（`#E5322D` 底、純白字、`0px` 直角）。
- **編號三欄格線卡片（`01 / 02 / 03` Grid Cells）**：
  - 使用共用 `1px` 黑線的三欄網格（桌機 `4 : 4 : 4` 欄位）。
  - 每張卡片皆遵守 `grid-cell` 規格（`#FFFFFF` 底、`0px` 直角、`24px` 內距）：頂部為 `index-number`（`01`、`02`、`03`，`IBM Plex Mono 700` `36px`），下方為靠左對齊的 `title`（`24px` `800`）與 `body` 精簡內文，左下角可附帶單行等寬規格附註。
- **按鈕與表單輸入框（Buttons & Inputs）**：
  - `button-primary`：`#E5322D` 底、`#FFFFFF` 字、`height: 48px`、`rounded: 0px`、無邊框或 `1px solid #E5322D`，Hover 反轉為 `#0A0A0A` 黑底白字。
  - `button-secondary`：`#FFFFFF` 底、`#0A0A0A` 字與 `1px solid #0A0A0A` 框線、`rounded: 0px`，Hover 反轉為 `#0A0A0A` 黑底白字。
  - `input` 與 `input-error`：`#FFFFFF` 底、`1px solid #0A0A0A` 框線、`rounded: 0px`；驗證失敗時改為 `1px solid #E5322D` 框線與 `#E5322D` 等寬錯誤訊息，不加外發光（`outline: none`）。
- **結構化格線頁尾（Footer）**：
  - 採用 `grid-cell-inverse（#0A0A0A）` 黑底白字或 `1px` 黑線分隔的多欄網格，固定以 4:4:4 或 8:4 欄位呈現商號／專案名稱、聯絡座標與等寬年份版權。

## Do's and Don'ts

- **Do**：全站嚴格執行外顯式 `1px solid #0A0A0A` 黑色直線網格，並利用相鄰儲存格共用線條原則避免出現 2px 重疊粗線。
- **Do**：色彩嚴守純白（`#FFFFFF`）、極深墨黑（`#0A0A0A`）與瑞士紅（`#E5322D`）三色，讓負空間留白成為畫面主力。
- **Do**：所有標題嚴格靠左對齊（`text-align: left`），搭配 `Inter + Noto Sans TC（800–900）` 超大粗體與 `IBM Plex Mono` 的 `01 / 02 / 03` 明顯等寬編號，並善用 `8 : 4` 非對稱欄位比例。
- **Do**：所有元件邊角一律設定 `border-radius: 0px`（完全直角）。
- **Don't**：**嚴禁圓角**——任何按鈕、卡片、輸入框、標籤或圖片皆不可出現大於 `0px` 的圓角。
- **Don't**：**嚴禁陰影**——禁止使用任何 `box-shadow`（無論柔和陰影、硬邊陰影或發光效果）。
- **Don't**：**不要置中對齊標題**——全站主標語、章節標題與卡片標題皆不可使用 `text-align: center`。
- **Don't**：**不要第四種裝飾色或漸層**——不可新增藍色、黃色、暖米色等第四色，也不可使用任何 CSS 漸層（`linear-gradient` / `radial-gradient`）。

## Changelog

- v1.0（2026-12-02）：建立 Google Stitch 專用「Swiss Grid System — 瑞士國際主義格線風（Swiss Style）」第一版設計系統規範。
