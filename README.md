# GMAT Pixel Vocab

一個以 **GMAT 常見及實用字彙** 為主題的像素風情境式學習教材專案。透過日常或具體情境、英文對話、中文輔助說明與 Q 版像素插畫，幫助學習者理解單字在真實語境中的意思與用法，而不是只靠中文翻譯硬背。

## 專案目的

- 用輕鬆可愛的視覺風格降低背單字的壓力。
- 透過生活化或明確情境讓單字更容易記憶。
- 保留從 **Notes → HTML → PNG** 的完整製作流程，方便後續擴充為系列教材。

## 本次收錄作品

1. **mitigate** — Community Garden（社區花園）
2. **exacerbate** — Emergency Command Center（緊急指揮中心）
3. **negligible** — Dessert Shop（甜點店）

## 製作流程

### 1. Notes
先整理每個單字的核心資訊：
- 詞性
- 中文意思
- 英文定義
- 情境設定（Storyboard）
- 角色對話
- 常見搭配用法（Collocations）
- GMAT-style Example
- Word Notes（近義詞 / 反義詞）

### 2. HTML
將 Notes 內容整理為可直接開啟的單頁 HTML，先確認：
- 版面閱讀順序
- 區塊配置
- 文字層級與標示
- 插畫預留位置

### 3. PNG
最後根據 HTML 的資訊結構與版面，生成完整的像素風單字學習圖卡。

## 風格特色

- 日系 16-bit 像素風
- 可愛 Q 版角色
- 以淺色、粉紫與柔和配色為主
- 像素風邊框與資訊卡排版
- 情境對話 + 字義 + 搭配詞 + 例句的整合式學習圖卡

## 資料夾結構

```text
GMAT-pixel-vocab/
├── README.md
├── prompt.md
├── notes/
│   ├── 001_mitigate_community_garden_notes.md
│   ├── 002_exacerbate_emergency_command_center_notes.md
│   └── 003_negligible_dessert_shop_notes.md
├── html/
│   ├── 001_mitigate_community_garden.html
│   ├── 002_exacerbate_emergency_command_center.html
│   └── 003_negligible_dessert_shop.html
└── images/
    ├── 001_mitigate_community_garden.png
    ├── 002_exacerbate_emergency_command_center.png
    └── 003_negligible_dessert_shop.png
```

## 說明

- 本專案只保留使用者最後指定的三張作品。
- 三張 PNG 皆採用已完成版本，沒有重新修改圖片內容。
- 其中 **mitigate（社區花園）**、**exacerbate（緊急指揮中心）**、**negligible（甜點店）** 的 `notes` 與 `html`，是依照最終完成圖片的內容回填整理，欄位結構遵循先前 **Mitigate－咖啡廳** 的標準格式。
