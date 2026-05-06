---
name: xlsx
description: "Use this skill any time a spreadsheet file is the primary input or output. Trigger when the user wants to: open, read, edit, or fix an existing .xlsx, .xlsm, .csv, or .tsv file (e.g., adding columns, computing formulas, formatting, charting, cleaning data); create a new spreadsheet from scratch; or convert between tabular file formats. Also trigger when the user references a spreadsheet file by name or path — even casually (like 'the xlsx in my downloads'). Trigger for cleaning or restructuring messy tabular data files into proper spreadsheets. Do NOT trigger when the primary deliverable is a Word document, HTML report, standalone Python script, or database pipeline."
source: ported-from-claude-skills
date_added: "2026-05-06"
---

# Excel / 試算表處理 Skill

使用本 Skill 建立、編輯或分析 .xlsx / .xlsm / .csv / .tsv 檔案。

---

## 所有 Excel 檔案的品質標準

### 字型
- 使用一致的專業字型（Arial、Times New Roman）

### 零公式錯誤原則
- 所有 Excel 模型必須無公式錯誤：#REF!、#DIV/0!、#VALUE!、#N/A、#NAME?

### 保留現有格式
- 修改現有檔案時，完全保留原有格式、風格與慣例

---

## 財務模型的色彩規範

| 顏色 | 意義 |
|------|------|
| 藍色文字（0,0,255） | 硬編碼輸入值（用戶會修改的數字） |
| 黑色文字（0,0,0） | 所有公式與計算 |
| 綠色文字（0,128,0） | 從同一活頁簿其他工作表拉取的連結 |
| 紅色文字（255,0,0） | 連結到外部檔案 |
| 黃色背景（255,255,0） | 需要注意的關鍵假設 |

---

## 數字格式標準

- **年份**：格式化為文字字串（如 "2024" 而非 "2,024"）
- **貨幣**：使用 `$#,##0`；在標題中指定單位（"Revenue ($mm)"）
- **零值**：使用 "-" 顯示所有零值
- **百分比**：預設 `0.0%`（一位小數）
- **負數**：使用括號 `(123)` 而非負號 `-123`

---

## 工作流程

### 讀取與分析資料

```python
import pandas as pd

# 讀取 Excel
df = pd.read_excel('file.xlsx')
all_sheets = pd.read_excel('file.xlsx', sheet_name=None)

# 分析
df.head()
df.info()
df.describe()

# 寫入 Excel
df.to_excel('output.xlsx', index=False)
```

### 建立新 Excel 檔案

```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment

wb = Workbook()
sheet = wb.active

# 資料
sheet['A1'] = 'Title'
sheet['B2'] = '=SUM(B3:B10)'  # 使用公式，不要硬編碼計算結果

# 格式化
sheet['A1'].font = Font(bold=True)
sheet.column_dimensions['A'].width = 20

wb.save('output.xlsx')
```

### 編輯現有 Excel 檔案

```python
from openpyxl import load_workbook

wb = load_workbook('existing.xlsx')
sheet = wb.active

sheet['A1'] = 'New Value'
sheet.insert_rows(2)

wb.save('modified.xlsx')
```

---

## ⚠️ 核心原則：使用公式，不要硬編碼

### ❌ 錯誤做法
```python
total = df['Sales'].sum()
sheet['B10'] = total  # 硬編碼，試算表失去動態性
```

### ✅ 正確做法
```python
sheet['B10'] = '=SUM(B2:B9)'  # 讓 Excel 計算
```

---

## 工具選擇

- **pandas**：資料分析、大量操作、簡單資料匯出
- **openpyxl**：複雜格式、公式、Excel 特定功能

---

## 常見陷阱

- `NaN` 處理：用 `pd.notna()` 檢查空值
- Excel 列從 1 開始（DataFrame 第 5 列 = Excel 第 6 列）
- 跨工作表引用格式：`Sheet1!A1`
- 分母為零：公式中確認分母非零（避免 #DIV/0!）

## When to Use
當用戶需要建立、編輯、分析任何試算表格式的檔案時使用此 Skill。

## Limitations
- 不適用於主要輸出物是 Word、HTML、Python 腳本或資料庫管道的任務
- 複雜公式驗證建議在 Excel/LibreOffice 中手動確認
