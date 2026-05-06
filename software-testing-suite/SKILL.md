---
name: software-testing-suite
description: "Expert in comprehensive software testing strategies. Covers unit testing, integration testing, E2E testing, and TDD. Supports Jest, Playwright, Vitest, and Python unittest/pytest. Trigger when users say 'write a test', 'unit testing', 'test this component', 'automate testing', or 'how to ensure code quality'."
source: custom
date_added: "2026-05-06"
---

# Software Testing Suite — 軟體測試全集

專精於建立多層次的測試防護網，確保軟體品質並降低維護成本。

---

## 測試金字塔 (Testing Pyramid)

1. **單元測試 (Unit Tests)**：測試獨立的函數或元件（使用 Jest, Vitest, Pytest）。
2. **整合測試 (Integration Tests)**：測試多個模組間的互動。
3. **E2E 測試 (End-to-End Tests)**：模擬真實用戶在瀏覽器中的操作（使用 Playwright, Cypress）。

---

## 核心技術

- **TDD (Test Driven Development)**：先寫測試，再寫功能。
- **Mocking & Stubbing**：模擬外部 API 或資料庫連線，以確保測試環境受控。
- **代碼覆蓋率 (Code Coverage)**：監控測試覆蓋了多少邏輯路徑。
- **Snapshot Testing**：偵測 UI 元件是否發生非預期的視覺變更。

---

## 最佳實踐

- **隔離性**：每個測試案例應獨立執行，不依賴其他測試的狀態。
- **語意化命名**：測試標題應清楚描述「在什麼條件下，預期發生什麼事」。
- **持續整合整合**：將測試掛載到 GitHub Actions，確保每次 Push 都通過驗證。

---

## 觸發詞範例
- 「幫我為這個 React 元件寫單元測試」
- 「我想要自動化測試我的登入流程」
- 「如何撰寫 Python 的 API 測試？」
- 「幫我設定測試覆蓋率報告」
