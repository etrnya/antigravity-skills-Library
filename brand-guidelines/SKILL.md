---
name: brand-guidelines
description: "Apply consistent brand styling — colors, typography, and visual identity — to any artifact or design. Use when user mentions brand colors, brand guidelines, corporate style, visual identity, wants content to 'look on-brand', or needs to apply a company's design standards to slides, documents, or web content."
source: ported-from-claude-skills
date_added: "2026-05-06"
---

# 品牌規範套用 Skill

將品牌的官方視覺識別（顏色、字型）一致地套用到任何成果物上。

---

## 使用流程

1. **確認品牌**：詢問是要套用哪個品牌的規範
2. **讀取規範**：使用已知的品牌色彩和字型（或請用戶提供）
3. **套用**：將色彩和字型一致地套用到所有元素
4. **確認對比度**：確保所有文字在背景上清晰可讀

---

## 通用套用方式

### HTML / CSS

```css
:root {
    /* 替換為實際品牌色彩 */
    --color-primary: #141413;    /* 主色 */
    --color-light: #faf9f5;      /* 淺色 */
    --color-accent: #d97757;     /* 點綴色 */
    --color-mid-gray: #b0aea5;   /* 中灰 */
    --color-light-gray: #e8e6dc; /* 淺灰 */

    --font-heading: 'Poppins', Arial, sans-serif;
    --font-body: 'Lora', Georgia, serif;
}

h1, h2, h3, h4, h5, h6 {
    font-family: var(--font-heading);
    color: var(--color-primary);
}

body {
    font-family: var(--font-body);
    color: var(--color-primary);
    background-color: var(--color-light);
}

.accent { color: var(--color-accent); }
.btn-primary {
    background-color: var(--color-accent);
    color: var(--color-light);
}
```

### Python（用於 PPTX）

```python
from pptx.dml.color import RGBColor

def hex_to_rgb(hex_code):
    """將 #RRGGBB 轉為 RGBColor"""
    hex_code = hex_code.lstrip('#')
    r, g, b = int(hex_code[0:2], 16), int(hex_code[2:4], 16), int(hex_code[4:6], 16)
    return RGBColor(r, g, b)

# 套用品牌色
PRIMARY = hex_to_rgb('#141413')
LIGHT = hex_to_rgb('#faf9f5')
ACCENT = hex_to_rgb('#d97757')

for slide in prs.slides:
    for shape in slide.shapes:
        if shape.has_text_frame:
            for para in shape.text_frame.paragraphs:
                for run in para.runs:
                    if para.runs[0] == run:  # 第一個 run 通常是標題
                        run.font.name = 'Poppins'
                    else:
                        run.font.name = 'Lora'
```

---

## 若用戶未提供品牌規範

詢問：
1. 主要品牌色（Primary color）
2. 背景色
3. 點綴色
4. 標題字型偏好
5. 內文字型偏好

或詢問是否有品牌手冊可以參考。

---

## 對比度檢查

確保文字在背景上可讀（WCAG AA 標準：至少 4.5:1 的對比度）：

| 背景 | 文字 | 建議 |
|------|------|------|
| 深色背景 | 使用淺色 / 白色文字 | |
| 淺色背景 | 使用深色 / 主色文字 | |
| 點綴色按鈕 | 使用對比文字（通常是白或黑）| |

---

## 一致性原則

- **標題**：始終使用同一字型
- **內文**：始終使用同一字型
- **色彩**：只用品牌調色盤內的顏色
- **間距**：保持一致的邊距和行距
- **形狀**：在整個文件中使用相同的圓角半徑

## When to Use
當用戶需要將品牌規範套用到任何成果物時使用。

## Limitations
- 自訂字型需要事先安裝在系統上
- 具體品牌數據（顏色、字型）需要用戶提供或已知
