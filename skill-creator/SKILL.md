---
name: skill-creator
description: "Create new skills, modify and improve existing skills for the Antigravity system. Use when users want to: create a skill from scratch for a new workflow or capability, edit or optimize an existing SKILL.md, design skill descriptions for better trigger accuracy, or structure complex instructions into a reusable skill package. Trigger even when user says 'turn this into a skill', 'save this workflow', 'make this reusable', or 'help me write a skill'."
source: ported-from-claude-skills
date_added: "2026-05-06"
---

# Skill Creator — Antigravity 版

幫助用戶從零建立新的 Antigravity Skill，或改善現有 Skill 的品質。

---

## 核心流程

```
了解意圖 → 研究訪談 → 撰寫 SKILL.md → 測試驗證 → 迭代改進
```

---

## 步驟一：理解意圖

從對話中捕捉用戶想要的 Skill。若對話中已有工作流程，先從歷史中提取：
- 用到了哪些工具？
- 步驟順序是什麼？
- 用戶做了哪些修正？
- 輸入/輸出格式是什麼？

需要釐清的四個問題：
1. 這個 Skill 應該讓 AI 做什麼？
2. 什麼時候應該觸發？（用戶會說什麼詞/情境）
3. 預期的輸出格式是什麼？
4. 是否需要設計測試案例來驗證效果？

---

## 步驟二：研究與訪談

主動詢問：
- 邊緣案例
- 輸入/輸出格式範例
- 成功標準
- 依賴工具或資源

---

## 步驟三：撰寫 SKILL.md

### Antigravity Skill 結構

```
skill-name/
├── SKILL.md（必要）
│   ├── YAML frontmatter（name、description 必填）
│   └── Markdown 指令
└── 附加資源（選用）
    ├── scripts/     - 可執行腳本
    ├── references/  - 參考文件
    └── assets/      - 模板、圖示等
```

### YAML Frontmatter 欄位

```yaml
---
name: skill-name-in-kebab-case
description: "何時觸發 + 做什麼的完整說明"
source: custom / ported-from-claude-skills / community
date_added: "YYYY-MM-DD"
---
```

### 三層載入結構

| 層級 | 內容 | 何時載入 |
|------|------|---------|
| Layer 1 | name + description | 永遠在 context |
| Layer 2 | SKILL.md 主體 | 觸發時載入（建議 < 500 行）|
| Layer 3 | scripts/、references/ | 按需載入 |

---

## Description 黃金法則

Description 是 Skill **最重要的觸發機制**。

### ✅ 好的 Description 特點
- 同時說明「做什麼」AND「何時觸發」
- 包含用戶可能說的自然語言（包含模糊說法）
- 稍微積極，避免 undertrigger
- 包含反向說明（何時不應觸發）

### ❌ 壞的 Description
```
description: "處理 Excel 檔案"
```

### ✅ 好的 Description
```
description: "任何時候試算表是主要輸入或輸出就觸發。用戶想要：讀取、編輯、修復 .xlsx/.csv 檔案，甚至只是說『downloads 裡的那個 xlsx』也要觸發。不適用於：輸出是 Word 文件、HTML 報告、Python 腳本的任務。"
```

---

## Skill 撰寫風格

### 解釋「為什麼」比強制命令更有效

❌ 避免：
```
你必須永遠使用公式，不能硬編碼值。
```

✅ 更好：
```
使用 Excel 公式而非 Python 計算後硬編碼，這樣試算表才能在源數據改變時動態更新——這是讓用戶的試算表真正有用的關鍵。
```

### 其他原則
- 用指令語氣（imperative form）撰寫指令
- 避免過度具體的範例（容易 overfit 到範例，而非泛化）
- 為多種變體的任務，按變體組織（而非線性流程）
- 避免 ALWAYS/NEVER 大寫（除非真的有必要）

---

## 步驟四：測試

設計 2-3 個真實測試提示，讓 AI 使用 Skill 完成任務，評估輸出：

**測試提示設計原則**：
- 要像真實用戶會說的話（有脈絡、有細節、有時有錯字）
- 不要太明顯（「用 xlsx skill 幫我處理這個 Excel」這種不算好測試）
- 涵蓋邊緣案例

**好的測試提示範例**：
```
「我老闆剛傳給我一個 xlsx（好像叫 Q4 sales final FINAL v2.xlsx 在 downloads 裡），
她要我加一欄顯示利潤率百分比。收入在 C 欄，成本在 D 欄我想。」
```

---

## 步驟五：Description 優化

Skill 完成後，優化 description 以提高觸發率：

1. 生成 20 個測試查詢（10 個應觸發、10 個不應觸發）
2. 用 AI 模擬觸發決策，評估準確率
3. 根據失敗案例改寫 description
4. 重複直到準確率令人滿意

**應觸發查詢的特點**：
- 不同措辭的相同意圖
- 用戶不一定說出 Skill 名稱
- 包含不常見用例

**不應觸發查詢的特點**：
- 最有價值的是「接近誤判」的情況（有相似關鍵字但需要不同工具）
- 避免太明顯不相關的查詢

---

## 完成後

將 Skill 資料夾放到 Antigravity skills 目錄：
```
C:\Users\etrny\.gemini\antigravity\skills\<skill-name>\SKILL.md
```

## When to Use
當用戶想從零建立新 Skill、改善現有 Skill 描述、或將對話中的工作流程「技能化」時使用。

## Limitations
- Skill 的測試需要手動評估，無自動化 eval 框架（Antigravity 版）
- 複雜 Skill 可能需要多次迭代才能達到高觸發準確率
