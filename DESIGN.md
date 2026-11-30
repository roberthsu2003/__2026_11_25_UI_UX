---
name: 編輯雜誌風 (Editorial Magazine Style)
colors:
  surface: '#faf8f5'
  surface-dim: '#e2ddd5'
  surface-bright: '#faf8f5'
  surface-container-lowest: '#faf8f5'
  surface-container-low: '#f3efea'
  surface-container: '#f3efea'
  surface-container-high: '#e2ddd5'
  surface-container-highest: '#e2ddd5'
  on-surface: '#141413'
  on-surface-variant: '#575551'
  inverse-surface: '#141413'
  inverse-on-surface: '#faf8f5'
  outline: '#8c8881'
  outline-variant: '#e2ddd5'
  surface-tint: '#c83e2b'
  primary: '#c83e2b'
  on-primary: '#faf8f5'
  primary-container: '#141413'
  on-primary-container: '#faf8f5'
  inverse-primary: '#faf8f5'
  secondary: '#2c4a3e'
  on-secondary: '#faf8f5'
  secondary-container: '#f3efea'
  on-secondary-container: '#2c4a3e'
  tertiary: '#575551'
  on-tertiary: '#faf8f5'
  tertiary-container: '#f3efea'
  on-tertiary-container: '#575551'
  error: '#c83e2b'
  on-error: '#faf8f5'
  error-container: '#f3efea'
  on-error-container: '#c83e2b'
  background: '#faf8f5'
  on-background: '#141413'
  surface-variant: '#f3efea'
  color-bg-paper: '#FAF8F5'
  color-bg-surface: '#F3EFEA'
  color-bg-ink: '#141413'
  color-ink-primary: '#141413'
  color-ink-secondary: '#575551'
  color-ink-muted: '#8C8881'
  color-ink-inverse: '#FAF8F5'
  color-accent-primary: '#C83E2B'
  color-accent-secondary: '#2C4A3E'
  color-border-subtle: '#E2DDD5'
  color-border-strong: '#141413'
typography:
  display:
    fontFamily: Noto Serif TC
    fontSize: 56px
    fontWeight: '500'
    lineHeight: 60px
    letterSpacing: -0.025em
  headline-lg:
    fontFamily: Noto Serif TC
    fontSize: 44px
    fontWeight: '500'
    lineHeight: 50px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Noto Serif TC
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
    letterSpacing: -0.015em
  headline-sm:
    fontFamily: Noto Serif TC
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 30px
    letterSpacing: -0.01em
  title-md:
    fontFamily: Noto Serif TC
    fontSize: 19px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: 0em
  body-lg:
    fontFamily: Source Serif 4
    fontSize: 17px
    fontWeight: '400'
    lineHeight: 30px
    letterSpacing: 0.01em
  body-md:
    fontFamily: Noto Sans TC
    fontSize: 17px
    fontWeight: '400'
    lineHeight: 29px
    letterSpacing: 0.01em
  body-sm:
    fontFamily: Noto Sans TC
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
    letterSpacing: 0.1em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.12em
rounded:
  sm: 0rem
  DEFAULT: 0rem
  md: 0rem
  lg: 0rem
  xl: 0rem
  full: 0rem
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 3rem
  margin-mobile: 1.25rem
  margin-desktop: 3rem
  section: 6rem
  section-mobile: 4rem
  space-xs: 0.5rem
  space-sm: 1rem
  space-md: 1.5rem
  space-lg: 2rem
  space-xl: 3rem
  space-2xl: 4rem
---

## 品牌與風格 (Brand & Style)

本設計系統定義了「編輯雜誌風（Editorial Magazine Style）」數位產品與網頁的設計規範，專為設計師、前端工程師及 AI Coding Agent 打造。風格融合 **Editorial（編輯雜誌風）**、**High-Contrast Serif（高對比襯線體）**、**Grid & Rule Lines（網格與細分隔線）**、**Generous Negative Space（大量呼吸感留白）** 與 **Print-inspired Typography（印刷級排版層次）**，參考標竿包含 *Kinfolk*、*Monocle*、*The New Yorker* 與 *Readymag Editorial Showcase*。

核心設計原則：
- **文字即視覺主體（Typography as Architecture）**：頁面不依賴裝飾性插畫或炫麗漸層，而是透過字體粗細、斜體節奏、字距（Tracking）與行高（Leading）建立視覺權威與美感。
- **線條與留白取代陰影（Hairline Rules over Shadows）**：完全捨棄 `box-shadow` 與大圓角卡片，改用 `1px solid` 細分隔線（Rule Lines）與充裕留白來劃分內容層級。
- **非對稱但嚴謹的欄位網格（Asymmetric Precision）**：在 12 欄網格基礎上，運用 4:8、5:7 或跨欄標題與留白偏移（Offset），營造紙本雜誌翻頁般的視覺律動。
- **溫潤紙張與克制用色（Tactile Warmth & Restraint）**：以帶有微暖色調的紙張白為基底，搭配深墨黑文字與極低比例的編輯強調色（佔比 `< 5%`），讓攝影影像與長文閱讀成為焦點。

## 色彩規範 (Colors)

編輯雜誌風強調印刷油墨與紙張的質感對比，避免使用純白（`#FFFFFF`）與純黑（`#000000`）造成螢幕刺眼，並嚴格限制強調色的使用面積（佔比 `< 5%`）：

- **主背景（紙張暖白） `--color-bg-paper` (`#FAF8F5`)**：全站預設底色（Warm Alabaster），模擬高級銅版／道林紙張。
- **次級背景（淺米灰） `--color-bg-surface` (`#F3EFEA`)**：專題區塊、側欄、引言底色或表格偶數列。
- **深色反轉區塊 `--color-bg-ink` (`#141413`)**：頁尾（Footer）、特別專題（Feature Spread）深色背景。
- **主要文字（深墨黑） `--color-ink-primary` (`#141413`)**：主標題、長文內文（對比度 > 15:1）。
- **次要文字（暖炭灰） `--color-ink-secondary` (`#575551`)**：導言（Deck）、摘要、作者簡介。
- **輔助資訊（石板灰） `--color-ink-muted` (`#8C8881`)**：圖說（Caption）、發布日期、閱讀時間、刊號。
- **主強調色（朱砂紅） `--color-accent-primary` (`#C83E2B`)**：眉標（Kicker）、關鍵連結、首字放大或點狀標記。
- **替代強調色（深松綠） `--color-accent-secondary` (`#2C4A3E`)**：次要分類標籤、深度專欄或按鈕 Hover 狀態。
- **細分隔線（淺灰褐） `--color-border-subtle` (`#E2DDD5`)**：欄位間距線、文章列表底線、表格隔線。
- **強分隔線（深墨線） `--color-border-strong` (`#141413`)**：報頭雙線（Double Rule）、區塊頂部結構線。

```css
:root {
  --color-bg-paper: #FAF8F5;
  --color-bg-surface: #F3EFEA;
  --color-bg-ink: #141413;
  --color-ink-primary: #141413;
  --color-ink-secondary: #575551;
  --color-ink-muted: #8C8881;
  --color-ink-inverse: #FAF8F5;
  --color-accent-primary: #C83E2B;
  --color-accent-secondary: #2C4A3E;
  --color-border-subtle: #E2DDD5;
  --color-border-strong: #141413;
}
```

## 字體排版 (Typography)

建立「**高對比襯線標題 + 高易讀性內文 + 等寬／大寫元資訊**」的三層字體架構：

- **展示與標題字體（Display & Headings）**：英文 `'Playfair Display'`, `'Instrument Serif'`, Georgia, serif；繁體中文 `'Noto Serif TC'`, `'Songti TC'`, `'PMingLiU'`, serif。
  - **Display（封面大標）**：`clamp(2.75rem, 6vw, 5.5rem)`，字重 `400`/`500`，行高 `1.05`，字距 `-0.025em`。
  - **H1（文章主標題）**：`clamp(2rem, 4vw, 3.25rem)`，字重 `500`，行高 `1.15`，字距 `-0.02em`。
  - **H2（專欄／次標題）**：`clamp(1.5rem, 2.5vw, 2.125rem)`，字重 `500`，行高 `1.25`，字距 `-0.015em`。
  - **H3（卡片／小節標題）**：`1.25rem`–`1.375rem`，字重 `600`，行高 `1.35`，字距 `-0.01em`。
- **內文與長文閱讀（Body Copy）**：介面與短篇採用 `'Inter'`, `'Noto Sans TC'`, sans-serif；長篇深度專題採用 `'Source Serif 4'`, `'Noto Serif TC'`, serif。
  - **Deck / Lead（導言）**：`1.125rem`–`1.25rem`，字重 `400`，行高 `1.6`。
  - **Body（內文）**：`1.0625rem`（`17px`），字重 `400`，行高 `1.75`（中文建議 `1.8`），字距 `0.01em`，最佳閱讀行寬限制在 `max-width: 65ch`（約 `640px`–`680px`）。
- **眉標、編號與註腳（Kicker / Metadata / Captions）**：`'JetBrains Mono'`, `'IBM Plex Mono'`, monospace。
  - **Kicker / Eyebrow（眉標）**：`0.75rem`（`12px`），字重 `600`，行高 `1.2`，字距 `0.12em`（全大寫如 `ESSAY · NO. 14`）。
  - **Caption / Meta（圖說）**：`0.8125rem`（`13px`），字重 `400`，行高 `1.5`，字距 `0.02em`。

```css
/* 首字放大範例 */
.editorial-dropcap::first-letter {
  font-family: var(--font-serif);
  float: left;
  font-size: 3.75rem;
  line-height: 0.85;
  padding-right: 0.6rem;
  padding-top: 0.25rem;
  color: var(--color-accent-primary);
}

/* 雜誌引言 Pull Quote */
.editorial-pullquote {
  font-family: var(--font-serif);
  font-size: clamp(1.375rem, 2.2vw, 1.875rem);
  font-style: italic;
  line-height: 1.4;
  color: var(--color-ink-primary);
  border-top: 1px solid var(--color-border-strong);
  border-bottom: 1px solid var(--color-border-subtle);
  padding: 1.75rem 0;
  margin: 2.5rem 0;
}
```

## 佈局與間距 (Layout & Spacing)

- **響應式網格架構**：
  - 版心最大寬度：`1360px`（大型雜誌展示頁面）或 `1200px`（標準專題站）。
  - 桌機版（`>= 1024px`）：`12` 欄 CSS Grid，`gap: 24px`（或 `32px`），左右頁面留白（Page Margin）至少 `48px`。
  - 平板版（`768px` – `1023px`）：`8` 欄 CSS Grid，`gap: 20px`，左右留白 `32px`。
  - 手機版（`< 768px`）：`4` 欄 CSS Grid，`gap: 16px`，左右留白 `20px`。
- **經典雜誌欄位比例**：封面複合排版（`7 + 5` 或 `5 + 7` 搭配垂直 `1px` 分隔線）、報刊多欄列表（`4 + 4 + 4` 或 `6 + 3 + 3`）、長文閱讀頁面（`2 + 7 + 3` 含 Sticky Metadata 與 Sidenotes）。
- **暴露式網格線與間距規範（8px 基準）**：區隔大章節優先使用水平 `1px solid var(--color-border-subtle)`；章節垂直間距桌機版 `96px`–`128px`（`6rem`–`8rem`），手機版 `64px`；元素間距採用 `8px` 倍數（`8px`, `16px`, `24px`, `32px`, `48px`, `64px`）。

## 高度與深度 (Elevation & Depth)

完全拒絕數位擬物陰影與懸浮卡片效果，改以印刷結構線與紙張色階建立秩序：
- **線條取代陰影（Hairline Rules over Shadows）**：所有元件強制 `box-shadow: none`，改用 `1px solid #E2DDD5`（細分隔線）與 `1px solid #141413`（強分隔線）劃分層級。
- **紙張色調區分**：以 `#FAF8F5` 暖白紙張為基底，專題與側欄使用 `#F3EFEA` 淺米灰，頁尾與特刊反轉區塊使用 `#141413` 深墨黑。
- **動效與互動準則**：統一緩動曲線 `cubic-bezier(0.22, 1, 0.36, 1)`，微互動 `200ms`–`300ms`、進場 `500ms`–`700ms`。卡片 Hover 僅允許圖片在固定框（`overflow: hidden`）內微幅放大 `transform: scale(1.02)` 與標題細線變化，嚴禁整張卡片向上彈跳（禁止 `translateY(-8px)` 搭配浮起陰影）。

## 形狀規範 (Shapes)

採用絕對幾何與紙本裁切（Guillotine-cut Print）的銳利直角語言：
- **全面零圓角（`0px` / `border-radius: 0`）**：所有 UI 元件（按鈕、圖片容器、文章卡片、輸入欄位、標籤）一律維持 `0px` 直角。
- **絕對禁止（Anti-Patterns）**：禁止使用 `rounded-xl`、`rounded-2xl`、膠囊按鈕（Pill）或濃重 `box-shadow`；禁止純白 `#FFFFFF` 底色搭配高飽和霓虹漸層；禁止在圖片上直接疊加大量膠囊標籤或重度暗角遮罩。

## 元件規範 (Components)

### 導覽列 (Masthead / Navigation)
- 採用報刊報頭（Masthead）設計：頂部可設極細資訊列（刊號 `ISSUE NO. 04`、日期、訂閱連結），主導覽列採「左側分類連結 — 中央襯線刊名（Logo）— 右側搜尋／關於」三段式結構。
- 底部以「雙線（Double Rule）」或 `1px solid #141413` 實線結束，無背景陰影。

### 主視覺區塊 (Editorial Hero)
- 禁止「全螢幕背景圖 + 置中白字 + 膠囊按鈕」。採「上下分離式」或「左右分割式（7:5 或 5:7）」——上方或側欄為襯線大標題與導言（Deck），搭配高解析度攝影圖與圖片外部的署名（Byline）及圖說。

### 文章卡片 (Article Teaser / Card)
- **邊角與陰影**：必須為 `border-radius: 0px` 與 `box-shadow: none`。
- **嚴格排序**：1. 攝影圖片（無圓角，封面 `16:10`/`3:2`、專欄 `4:5`/`3:4`、縮圖 `1:1`，下方 `8px–12px` 放置 `13px` 圖說如 `Fig. 01 — ...`）→ 2. 眉標（Kicker，如 `DESIGN · 8 MIN READ`）→ 3. 襯線標題（2–3 行內）→ 4. 簡短導言（最多 2 行，使用 `#575551`）→ 5. 作者與日期（Byline）。
- **分隔處理**：水平排列卡片之間以垂直 `1px solid #E2DDD5` 細線隔開。

### 按鈕與互動連結 (Buttons & Links)
- **主按鈕 (Primary CTA)**：方角（`border-radius: 0`）、實心深墨黑底 `#141413` 配暖白字 `#FAF8F5`，字體採全大寫寬字距（`0.75rem`, `letter-spacing: 0.1em`）。
- **次按鈕 (Ghost / Outline)**：透明底、`1px solid #141413` 外框、方角。Hover 時平滑反轉為深墨黑底白字。
- **行內文字連結 (Editorial Link)**：底部 `1px solid` 底線，`text-underline-offset: 3px`，Hover 時轉為朱砂紅 `#C83E2B`。

### 表單輸入欄位 (Input Fields & Controls)
- 矩形方角輸入框（`border-radius: 0`），背景 `#FAF8F5`，邊框 `1px solid #E2DDD5`，Focus 時轉為 `1px solid #141413`，無外發光光暈。
