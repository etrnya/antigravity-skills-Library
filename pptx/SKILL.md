---
name: pptx
description: "Use this skill any time a .pptx file is involved — as input, output, or both. Trigger whenever the user mentions 'deck', 'slides', 'presentation', or references a .pptx filename, regardless of what they plan to do with the content. Includes: creating slide decks or pitch decks, reading or extracting content from .pptx files, editing or updating existing presentations, working with slide layouts, speaker notes, or templates. If a .pptx needs to be created or touched, use this skill."
source: ported-from-claude-skills
date_added: "2026-05-06"
---

# PowerPoint 簡報（.pptx）建立與編輯 Skill

## 快速參考

| 任務 | 方法 |
|------|------|
| 讀取/分析內容 | `python-pptx` |
| 建立新簡報 | `python-pptx` |
| 編輯現有簡報 | `python-pptx` 載入後修改 |

---

## 建立新簡報

```python
from pptx import Presentation
from pptx.util import Inches, Pt, Emu
from pptx.dml.color import RGBColor
from pptx.enum.text import PP_ALIGN

prs = Presentation()

# 標準 16:9 尺寸
prs.slide_width = Inches(13.33)
prs.slide_height = Inches(7.5)

# 使用空白版面（index 6）
slide_layout = prs.slide_layouts[6]
slide = prs.slides.add_slide(slide_layout)

# 儲存
prs.save('output.pptx')
```

---

## 設計準則：讓簡報與眾不同

### 開始前：選定大膽的色彩方案

色彩應該為這個**主題量身設計**。如果把你的顏色換到完全不同的簡報上也「看起來還行」，那就代表選擇不夠具體。

**主導色原則**：一個顏色佔 60-70% 視覺重量，加上 1-2 個支撐色和一個強烈點綴色。

**推薦調色盤：**

| 主題 | 主色 | 輔色 | 點綴色 |
|------|------|------|--------|
| Midnight Executive | `#1E2761`（深藍）| `#CADCFC`（冰藍）| `#FFFFFF` |
| Forest & Moss | `#2C5F2D`（深綠）| `#97BC62`（苔綠）| `#F5F5F5` |
| Coral Energy | `#F96167`（珊瑚）| `#F9E795`（金）| `#2F3C7E` |
| Warm Terracotta | `#B85042`（磚紅）| `#E7E8D1`（沙）| `#A7BEAE` |
| Charcoal Minimal | `#36454F`（炭灰）| `#F2F2F2`（白）| `#212121` |

### 每張投影片的版面選項

- 兩欄（文字左、圖片右）
- 圖示 + 文字列（彩色圓形內放圖示）
- 2x2 或 2x3 網格
- 半張出血圖片（左或右）配文字

### 字型配對建議

| 標題字型 | 內文字型 |
|---------|---------|
| Georgia | Calibri |
| Arial Black | Arial |
| Cambria | Calibri |
| Trebuchet MS | Calibri |

| 元素 | 尺寸 |
|------|------|
| 投影片標題 | 36-44pt 粗體 |
| 區段標題 | 20-24pt 粗體 |
| 正文 | 14-16pt |
| 說明文字 | 10-12pt |

---

## 加入文字框

```python
from pptx.util import Inches, Pt
from pptx.dml.color import RGBColor

txBox = slide.shapes.add_textbox(
    Inches(1), Inches(1),   # left, top
    Inches(6), Inches(2)    # width, height
)
tf = txBox.text_frame
tf.word_wrap = True

para = tf.paragraphs[0]
para.text = '投影片標題'
para.font.bold = True
para.font.size = Pt(40)
para.font.color.rgb = RGBColor(0x1E, 0x27, 0x61)
```

---

## 加入圖片

```python
slide.shapes.add_picture(
    'image.png',
    Inches(7), Inches(1),   # left, top
    Inches(5), Inches(4)    # width, height
)
```

---

## 加入形狀

```python
from pptx.util import Inches
from pptx.enum.shapes import MSO_SHAPE_TYPE
from pptx.dml.color import RGBColor

# 矩形
shape = slide.shapes.add_shape(
    1,  # MSO_SHAPE_TYPE.RECTANGLE
    Inches(1), Inches(1),
    Inches(4), Inches(2)
)
shape.fill.solid()
shape.fill.fore_color.rgb = RGBColor(0x1E, 0x27, 0x61)
shape.line.color.rgb = RGBColor(0xFF, 0xFF, 0xFF)
```

---

## 讀取現有簡報

```python
prs = Presentation('existing.pptx')

for i, slide in enumerate(prs.slides):
    print(f'\n=== Slide {i+1} ===')
    for shape in slide.shapes:
        if shape.has_text_frame:
            for para in shape.text_frame.paragraphs:
                print(para.text)
```

---

## 絕對禁止的設計錯誤

- ❌ 標題下方的裝飾橫線（這是 AI 生成簡報的典型標誌）
- ❌ 純文字投影片——每張都要有圖、圖示、圖表或形狀
- ❌ 所有版面相同——要有變化
- ❌ 內文置中對齊——段落和清單應左對齊
- ❌ 預設藍色——選擇反映主題的顏色
- ❌ 奶油/米色背景——使用白色或品牌色
- ❌ 文字溢出形狀邊界

## When to Use
任何涉及 .pptx 檔案的任務：建立、讀取、編輯投影片時使用。

## Limitations
- 複雜動畫效果需透過 XML 操作
- 視覺品質檢查建議在 PowerPoint 或 LibreOffice 中確認
