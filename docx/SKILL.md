---
name: docx
description: "Use this skill whenever the user wants to create, read, edit, or manipulate Word documents (.docx files). Triggers include: any mention of 'Word doc', 'word document', '.docx', or requests to produce professional documents with formatting like tables of contents, headings, page numbers, or letterheads. Also use when extracting or reorganizing content from .docx files, performing find-and-replace in Word files, working with tracked changes or comments, or converting content into a polished Word document. If the user asks for a 'report', 'memo', 'letter', 'template', or similar deliverable as a Word or .docx file, use this skill. Do NOT use for PDFs, spreadsheets, Google Docs, or general coding tasks unrelated to document generation."
source: ported-from-claude-skills
date_added: "2026-05-06"
---

# Word 文件（.docx）建立與編輯 Skill

## 快速參考

| 任務 | 方法 |
|------|------|
| 讀取/分析內容 | Python `python-docx` 函式庫 |
| 建立新文件 | `python-docx` |
| 編輯現有文件 | `python-docx` 載入後修改 |

---

## 建立新文件

```python
from docx import Document
from docx.shared import Pt, Inches, RGBColor
from docx.enum.text import WD_ALIGN_PARAGRAPH

doc = Document()

# 設定預設字體（Arial，專業字型）
style = doc.styles['Normal']
style.font.name = 'Arial'
style.font.size = Pt(12)

# 標題
doc.add_heading('文件標題', level=1)

# 段落
para = doc.add_paragraph('正文內容')

# 加粗/斜體
run = para.add_run('粗體文字')
run.bold = True

# 儲存
doc.save('output.docx')
```

---

## 文件格式重要規則

### 頁面大小
- **US Letter**：8.5 x 11 英寸（`Inches(8.5), Inches(11)`）
- **A4**：預設值，但 US 文件應明確設定為 Letter

```python
from docx.shared import Inches
section = doc.sections[0]
section.page_width = Inches(8.5)
section.page_height = Inches(11)
```

### 頁邊距
```python
section.left_margin = Inches(1)
section.right_margin = Inches(1)
section.top_margin = Inches(1)
section.bottom_margin = Inches(1)
```

### 清單（絕對不使用 Unicode 符號）
```python
# ❌ 錯誤：不要直接插入符號
para = doc.add_paragraph('• 項目')  # 錯誤

# ✅ 正確：使用內建清單樣式
doc.add_paragraph('項目文字', style='List Bullet')
doc.add_paragraph('編號項目', style='List Number')
```

### 表格（必須設定寬度）
```python
table = doc.add_table(rows=3, cols=2)
table.style = 'Table Grid'

# 設定欄寬
from docx.oxml.ns import qn
from docx.oxml import OxmlElement

for row in table.rows:
    for cell in row.cells:
        cell.width = Inches(3)
```

---

## 讀取與分析現有文件

```python
from docx import Document

doc = Document('existing.docx')

# 讀取所有段落
for para in doc.paragraphs:
    print(f'[{para.style.name}] {para.text}')

# 讀取表格
for i, table in enumerate(doc.tables):
    print(f'Table {i+1}:')
    for row in table.rows:
        print([cell.text for cell in row.cells])
```

---

## 標題階層（用於目錄）

```python
doc.add_heading('第一層標題', level=1)   # H1
doc.add_heading('第二層標題', level=2)   # H2
doc.add_heading('第三層標題', level=3)   # H3
```

---

## 頁首頁尾

```python
section = doc.sections[0]

# 頁首
header = section.header
header.paragraphs[0].text = '公司名稱'

# 頁尾（含頁碼）
from docx.oxml.ns import qn
from docx.oxml import OxmlElement

footer = section.footer
footer_para = footer.paragraphs[0]
footer_para.text = '第 '
# 插入頁碼欄位需透過 XML 操作
```

---

## 圖片插入

```python
doc.add_picture('image.png', width=Inches(4))
```

---

## 超連結

```python
# 外部連結需透過 XML 操作
from docx.oxml.ns import qn
from docx.oxml import OxmlElement

def add_hyperlink(para, text, url):
    part = para.part
    r_id = part.relate_to(url, 'http://schemas.openxmlformats.org/officeDocument/2006/relationships/hyperlink', is_external=True)
    hyperlink = OxmlElement('w:hyperlink')
    hyperlink.set(qn('r:id'), r_id)
    run = OxmlElement('w:r')
    rPr = OxmlElement('w:rPr')
    rStyle = OxmlElement('w:rStyle')
    rStyle.set(qn('w:val'), 'Hyperlink')
    rPr.append(rStyle)
    run.append(rPr)
    run.text = text
    hyperlink.append(run)
    para._p.append(hyperlink)
    return hyperlink
```

---

## 常見陷阱

- 不要使用 `\n` 換行——用 `doc.add_paragraph()` 建立新段落
- 不要直接插入 Unicode 符號作為清單標記
- 表格一定要設定寬度，否則在不同平台顯示不一致
- 修改現有文件後記得 `doc.save()` 儲存

## When to Use
當用戶需要建立、讀取、編輯任何 .docx Word 文件時使用。

## Limitations
- 不適用於 PDF、試算表、Google Docs 或與文件生成無關的純程式碼任務
- 複雜的 tracked changes 建議用 python-docx 搭配 XML 操作
