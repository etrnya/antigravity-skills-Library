---
name: pdf
description: "Use this skill whenever the user wants to do anything with PDF files — reading or extracting text/tables, combining or merging multiple PDFs, splitting PDFs, rotating pages, adding watermarks, creating new PDFs, filling PDF forms, encrypting/decrypting PDFs, extracting images, or OCR on scanned PDFs. If the user mentions a .pdf file or asks to produce one, use this skill."
source: ported-from-claude-skills
date_added: "2026-05-06"
---

# PDF 處理 Skill

## Python 函式庫選擇

| 函式庫 | 適用場景 |
|--------|---------|
| `pypdf` | 基本操作（合併、分割、旋轉、加密） |
| `pdfplumber` | 文字和表格提取（保留排版） |
| `reportlab` | 建立新 PDF |
| `pytesseract` | 掃描 PDF OCR |

---

## 讀取 PDF

```python
from pypdf import PdfReader

reader = PdfReader("document.pdf")
print(f"總頁數：{len(reader.pages)}")

# 提取文字
text = ""
for page in reader.pages:
    text += page.extract_text()
print(text)
```

---

## 提取文字（保留排版）

```python
import pdfplumber

with pdfplumber.open("document.pdf") as pdf:
    for i, page in enumerate(pdf.pages):
        text = page.extract_text()
        print(f"--- 第 {i+1} 頁 ---")
        print(text)
```

---

## 提取表格

```python
import pdfplumber
import pandas as pd

with pdfplumber.open("document.pdf") as pdf:
    all_tables = []
    for page in pdf.pages:
        tables = page.extract_tables()
        for table in tables:
            if table:
                df = pd.DataFrame(table[1:], columns=table[0])
                all_tables.append(df)

# 合併所有表格
if all_tables:
    combined = pd.concat(all_tables, ignore_index=True)
    combined.to_excel("tables.xlsx", index=False)
```

---

## 合併 PDF

```python
from pypdf import PdfWriter, PdfReader

writer = PdfWriter()
for pdf_file in ["doc1.pdf", "doc2.pdf", "doc3.pdf"]:
    reader = PdfReader(pdf_file)
    for page in reader.pages:
        writer.add_page(page)

with open("merged.pdf", "wb") as output:
    writer.write(output)
```

---

## 分割 PDF

```python
from pypdf import PdfReader, PdfWriter

reader = PdfReader("input.pdf")
for i, page in enumerate(reader.pages):
    writer = PdfWriter()
    writer.add_page(page)
    with open(f"page_{i+1}.pdf", "wb") as output:
        writer.write(output)
```

---

## 建立新 PDF

```python
from reportlab.lib.pagesizes import letter
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, PageBreak
from reportlab.lib.styles import getSampleStyleSheet

doc = SimpleDocTemplate("report.pdf", pagesize=letter)
styles = getSampleStyleSheet()
story = []

# 加入內容
story.append(Paragraph("報告標題", styles['Title']))
story.append(Spacer(1, 12))
story.append(Paragraph("這是報告的內文。", styles['Normal']))
story.append(PageBreak())

# 第 2 頁
story.append(Paragraph("第二章", styles['Heading1']))
story.append(Paragraph("第二章內容", styles['Normal']))

doc.build(story)
```

### ⚠️ 下標/上標注意事項
```python
# ❌ 不要使用 Unicode 下/上標字元（在 ReportLab 中會顯示為黑色方塊）
bad = Paragraph("H₂O", styles['Normal'])  # 錯誤

# ✅ 使用 ReportLab XML 標記
water = Paragraph("H<sub>2</sub>O", styles['Normal'])
squared = Paragraph("x<super>2</super>", styles['Normal'])
```

---

## 旋轉頁面

```python
reader = PdfReader("input.pdf")
writer = PdfWriter()

page = reader.pages[0]
page.rotate(90)  # 順時針 90 度
writer.add_page(page)

with open("rotated.pdf", "wb") as output:
    writer.write(output)
```

---

## 加浮水印

```python
from pypdf import PdfReader, PdfWriter

watermark = PdfReader("watermark.pdf").pages[0]
reader = PdfReader("document.pdf")
writer = PdfWriter()

for page in reader.pages:
    page.merge_page(watermark)
    writer.add_page(page)

with open("watermarked.pdf", "wb") as output:
    writer.write(output)
```

---

## 密碼保護

```python
from pypdf import PdfReader, PdfWriter

reader = PdfReader("input.pdf")
writer = PdfWriter()

for page in reader.pages:
    writer.add_page(page)

writer.encrypt("userpassword", "ownerpassword")

with open("encrypted.pdf", "wb") as output:
    writer.write(output)
```

---

## OCR（掃描 PDF）

```python
import pytesseract
from pdf2image import convert_from_path

# 將 PDF 轉為圖片
images = convert_from_path('scanned.pdf')

# OCR 每頁
text = ""
for i, image in enumerate(images):
    text += f"=== 第 {i+1} 頁 ===\n"
    text += pytesseract.image_to_string(image, lang='chi_tra+eng')
    text += "\n\n"

print(text)
```

---

## 快速參考表

| 任務 | 最佳工具 |
|------|---------|
| 合併 PDF | pypdf |
| 分割 PDF | pypdf |
| 提取文字 | pdfplumber |
| 提取表格 | pdfplumber |
| 建立 PDF | reportlab |
| 旋轉頁面 | pypdf |
| OCR 掃描件 | pytesseract |

## When to Use
當用戶需要對 PDF 進行任何操作時使用：讀取、建立、合併、分割、浮水印、加密、OCR。

## Limitations
- 掃描 PDF 的 OCR 需要 tesseract 和對應語言包
- 複雜 PDF 表單填寫建議用 pdf-lib（JavaScript）
