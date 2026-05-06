---
name: theme-factory
description: "Apply a consistent visual theme to any artifact — slides, docs, reports, HTML pages, or any other deliverable. Use when user asks to style or theme something, wants to apply colors/fonts to an existing artifact, or needs a professional visual identity for their content. Has 10 pre-set themes and can generate custom themes on demand."
source: ported-from-claude-skills
date_added: "2026-05-06"
---

# Theme Factory Skill

為任何成果物（簡報、文件、報告、網頁等）套用一致的視覺主題。

---

## 使用流程

1. **展示可用主題**：向用戶說明所有主題選項
2. **詢問選擇**：讓用戶挑選主題
3. **確認選擇**：獲得明確確認
4. **套用主題**：將選定主題的色彩和字體套用到成果物上

---

## 10 個預設主題

### 1. Ocean Depths（海洋深淵）
專業冷靜的海洋風格
- 主色：`#1B4F72`（深海藍）
- 輔色：`#AED6F1`（淺藍）
- 點綴色：`#FDFEFE`（白）
- 標題字型：Montserrat / Arial Bold
- 內文字型：Open Sans / Arial

### 2. Sunset Boulevard（夕陽大道）
溫暖活力的落日色彩
- 主色：`#C0392B`（深紅）
- 輔色：`#F39C12`（橙黃）
- 點綴色：`#FDFEFE`（白）
- 標題字型：Playfair Display / Georgia Bold
- 內文字型：Lato / Calibri

### 3. Forest Canopy（森林樹冠）
自然質樸的大地色調
- 主色：`#27AE60`（森林綠）
- 輔色：`#D5E8D4`（淡綠）
- 點綴色：`#6D4C41`（深棕）
- 標題字型：Raleway / Trebuchet MS
- 內文字型：Source Sans Pro / Calibri

### 4. Modern Minimalist（現代極簡）
乾淨現代的灰階風格
- 主色：`#2C3E50`（炭灰）
- 輔色：`#ECF0F1`（淺灰）
- 點綴色：`#E74C3C`（紅色點綴）
- 標題字型：Helvetica Neue / Arial
- 內文字型：Helvetica / Arial

### 5. Golden Hour（黃金時刻）
豐富溫暖的秋季調色盤
- 主色：`#D4AC0D`（金色）
- 輔色：`#784212`（深棕）
- 點綴色：`#FDFEFE`（白）
- 標題字型：Cinzel / Times New Roman Bold
- 內文字型：Crimson Text / Georgia

### 6. Arctic Frost（北極霜雪）
清涼清爽的冬季靈感
- 主色：`#2E86C1`（冰藍）
- 輔色：`#D6EAF8`（霜白）
- 點綴色：`#1B2631`（深藍）
- 標題字型：Quicksand / Calibri
- 內文字型：Nunito / Calibri Light

### 7. Desert Rose（沙漠玫瑰）
柔和精緻的塵土色調
- 主色：`#922B21`（玫瑰紅）
- 輔色：`#F5CBA7`（沙色）
- 點綴色：`#4A235A`（紫色）
- 標題字型：Cormorant Garamond / Garamond
- 內文字型：Libre Baskerville / Georgia

### 8. Tech Innovation（科技創新）
大膽現代的科技美學
- 主色：`#8E44AD`（科技紫）
- 輔色：`#1ABC9C`（青綠）
- 點綴色：`#2C3E50`（深色）
- 標題字型：Exo 2 / Arial Black
- 內文字型：Roboto / Arial

### 9. Botanical Garden（植物園）
新鮮有機的花園色彩
- 主色：`#1E8449`（深綠）
- 輔色：`#ABEBC6`（薄荷）
- 點綴色：`#D4E6F1`（天藍）
- 標題字型：Josefin Sans / Trebuchet MS
- 內文字型：Merriweather / Georgia

### 10. Midnight Galaxy（午夜銀河）
戲劇性的宇宙深色調
- 主色：`#1A1A2E`（深夜藍）
- 輔色：`#E94560`（星紅）
- 點綴色：`#E0E0E0`（星光銀）
- 標題字型：Orbitron / Arial Black
- 內文字型：Rajdhani / Calibri

---

## 套用主題的方式

選定主題後：

### 簡報（PPTX）
```python
from pptx.dml.color import RGBColor
from pptx.util import Pt

# 將十六進位色碼轉換
def hex_to_rgb(hex_code):
    hex_code = hex_code.lstrip('#')
    return tuple(int(hex_code[i:i+2], 16) for i in (0, 2, 4))

# 套用到背景
slide.background.fill.solid()
slide.background.fill.fore_color.rgb = RGBColor(*hex_to_rgb('#1B4F72'))

# 套用字體到文字
for shape in slide.shapes:
    if shape.has_text_frame:
        for para in shape.text_frame.paragraphs:
            for run in para.runs:
                run.font.name = 'Arial'
                run.font.color.rgb = RGBColor(*hex_to_rgb('#FDFEFE'))
```

### HTML / CSS
```css
:root {
    --primary: #1B4F72;
    --secondary: #AED6F1;
    --accent: #FDFEFE;
    --font-heading: 'Montserrat', Arial, sans-serif;
    --font-body: 'Open Sans', Arial, sans-serif;
}

h1, h2, h3 { font-family: var(--font-heading); color: var(--primary); }
body { font-family: var(--font-body); }
```

---

## 建立自訂主題

若現有主題都不適合，根據用戶描述生成新主題：

1. 根據描述選擇合適的色彩（參考色彩心理學）
2. 選擇匹配情境的字型配對
3. 給主題起一個描述性名稱
4. 展示主題供確認
5. 確認後套用

---

## 套用準則

- **對比度**：確保文字在背景上清晰可讀（至少 4.5:1 的對比度）
- **一致性**：在整個成果物中統一使用相同字型和色彩
- **主導性**：讓主色佔 60-70% 的視覺重量

## When to Use
當用戶想要為任何成果物套用視覺主題、設計風格或色彩方案時使用。

## Limitations
- 字型可用性取決於目標平台（若自訂字型未安裝，使用備用字型）
- 複雜動態效果需要額外工具
