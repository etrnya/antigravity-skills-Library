---
name: pdf-reading
description: "Use this skill when you need to intelligently read, inspect, or extract content from PDF files. Covers content inventory, choosing between text extraction vs visual inspection, table extraction, image extraction, embedded attachments, and form field reading. Use when a user uploads or provides a PDF and wants its content analyzed, summarized, or extracted. Do NOT use for creating, merging, splitting, or watermarking PDFs — use the pdf skill instead."
source: ported-from-claude-skills
date_added: "2026-05-06"
---

# PDF 智慧讀取 Skill

在處理 PDF 之前，先了解正在處理什麼類型的文件。

---

## 第一步：內容盤點

```python
from pypdf import PdfReader

reader = PdfReader("document.pdf")
num_pages = len(reader.pages)
print(f"總頁數：{num_pages}")

# 快速檢查第一頁是否有可提取的文字
first_page_text = reader.pages[0].extract_text()
print(f"文字可提取：{'是' if first_page_text.strip() else '否（可能是掃描件）'}")
print(first_page_text[:500])
```

---

## 選擇讀取策略

| 文件類型 | 策略 |
|---------|------|
| 文字型文件（報告、文章）| 文字提取為主，特定圖表才視覺化 |
| 掃描件（沒有可提取文字）| 轉為圖片後用 OCR 或視覺辨識 |
| 投影片 PDF（出口的 PPT）| 每頁都是視覺為主，逐頁視覺化 |
| 表單 PDF | 先程式化提取欄位值 |
| 含大量表格/圖表 | pdfplumber 提取表格，視覺化圖表頁 |

---

## 文字提取

```python
# 方法一：pypdf（快速）
from pypdf import PdfReader
reader = PdfReader("document.pdf")
text = "\n".join(page.extract_text() for page in reader.pages)

# 方法二：pdfplumber（保留排版，適合多欄）
import pdfplumber
with pdfplumber.open("document.pdf") as pdf:
    for i, page in enumerate(pdf.pages):
        print(f"--- 第 {i+1} 頁 ---")
        print(page.extract_text())
```

---

## 表格提取

```python
import pdfplumber
import pandas as pd

with pdfplumber.open("document.pdf") as pdf:
    for i, page in enumerate(pdf.pages):
        tables = page.extract_tables()
        for j, table in enumerate(tables):
            print(f"第 {i+1} 頁，表格 {j+1}：")
            df = pd.DataFrame(table[1:], columns=table[0])
            print(df)
```

---

## 掃描件 OCR

```python
import pytesseract
from pdf2image import convert_from_path

images = convert_from_path('scanned.pdf', dpi=300)
for i, image in enumerate(images):
    text = pytesseract.image_to_string(image, lang='chi_tra+eng')
    print(f"=== 第 {i+1} 頁 ===")
    print(text)
```

---

## 提取嵌入圖片

```python
from pypdf import PdfReader

reader = PdfReader("document.pdf")
for page_num, page in enumerate(reader.pages):
    for img_name, img_obj in page.images:
        with open(f"img_p{page_num}_{img_name}", "wb") as f:
            f.write(img_obj.data)
```

---

## 讀取表單欄位

```python
from pypdf import PdfReader

reader = PdfReader("form.pdf")

# 所有欄位類型（含核取方塊、下拉選單）
all_fields = reader.get_fields() or {}
for name, field in all_fields.items():
    value = field.get('/V', '')
    field_type = field.get('/FT', '')
    print(f"{name}: {value} (類型: {field_type})")
```

---

## 快速參考

| 任務 | 最佳方法 |
|------|---------|
| 快速文字提取 | pypdf `extract_text()` |
| 多欄排版提取 | pdfplumber |
| 表格提取 | pdfplumber `extract_tables()` |
| 掃描件 OCR | pytesseract + pdf2image |
| 嵌入圖片 | pypdf `page.images` |
| 表單欄位 | pypdf `get_fields()` |

---

## Token 成本提醒

- 文字提取：每頁約 200-400 tokens
- 視覺化（轉圖片）：每頁約 1,600 tokens
- 兩者結合：每頁約 2,000-2,400 tokens

100 頁文件若全部視覺化約需 160K tokens。只視覺化與問題相關的頁面。

## When to Use
當用戶需要讀取、分析或提取 PDF 內容時使用。

## Limitations
- 此 Skill 專注於讀取。建立、合併、分割 PDF 請用 `pdf` Skill
- 掃描件 OCR 需要 tesseract 安裝
