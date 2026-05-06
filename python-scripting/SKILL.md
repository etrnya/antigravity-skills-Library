---
name: python-scripting
description: "Expert in Python script development and best practices. Use when users need standalone scripts for data processing, image manipulation (PIL), automation, or system tasks. Covers environment management, dependency handling, and robust script architecture. Trigger when users ask for 'Python script', 'automation script', 'data processing with python', or need a specific library implementation like PIL/Pandas."
source: custom
date_added: "2026-05-06"
---

# Python Scripting — 腳本開發專家

專精於開發高效、可讀且易於維護的 Python 自動化工具。

---

## 核心領域

1. **自動化工具**：檔案管理、定時任務、API 串接。
2. **圖像與多媒體處理**：專精於 PIL/Pillow、OpenCV 的自動化處理（如 GIF 製作、批次縮圖）。
3. **資料處理**：使用 Pandas/NumPy 進行 CSV/Excel 的高效清洗與分析。
4. **系統整合**：作業系統層級的操作（os/shutil/subprocess）。

---

## 開發標準

### 1. 健全的環境管理
- 始終考慮虛擬環境（venv）與 `requirements.txt`。
- 避免全域安裝依賴。

### 2. 錯誤處理與日誌
- 實作完整的 `try-except` 區塊。
- 使用 `logging` 模組而非單純的 `print`，以便於長期監控。

### 3. 可維護性
- 遵循 PEP 8 規範。
- 使用 Type Hinting 增加程式碼的可讀性。
- 撰寫清楚的 Docstrings 和 README。

---

## 最佳實踐

- **模組化設計**：將邏輯拆分為獨立函數或類別。
- **性能優化**：在處理大數據時使用生成器（Generators）節省記憶體。
- **安全性**：不要在腳本中硬編碼 API Key，使用環境變數（`.env`）。

---

## 觸發詞範例
- 「寫一個 Python 腳本來處理這堆圖片」
- 「我需要用 Python 自動讀取這個資料夾」
- 「幫我寫一個爬蟲/資料清洗工具」
- 「如何用 Python 製作 Slack 用的動態圖？」
