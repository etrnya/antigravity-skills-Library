---
name: github-actions
description: "Expert in GitHub Actions CI/CD workflows. Use when users want to automate deployments (like GitHub Pages), set up build pipelines, handle secrets, or create custom automation for their repositories. Trigger when users mention 'CI/CD', 'GitHub Actions', 'automate deployment', 'build on push', or '.github/workflows'."
source: custom
date_added: "2026-05-06"
---

# GitHub Actions — CI/CD 自動化專家

專精於為專案建立穩定、高效的自動化工作流程。

---

## 核心能力

1. **GitHub Pages 自動化部署**：建立專門的工作流程來建置專案（如 React/Vite/Static HTML）並推送到 `gh-pages` 分支。
2. **CI/CD 管線設計**：設計包含測試、Linting 和建置的完整流水線。
3. **Secrets 與安全管理**：正確設定 GitHub Secrets 以處理 API Key、Token 等敏感資訊。
4. **自定義 Action 整合**：根據專案需求選擇最佳的現成 Action（如 `actions/checkout`, `actions/setup-node`）。

---

## 工作流程

### 1. 識別需求
- 專案類型是什麼？（靜態網頁、Node.js 應用、Python 腳本？）
- 觸發條件是什麼？（Push 到 main、建立 Pull Request、定時運行？）

### 2. 撰寫 YAML 配置
- 檔案路徑必須位於：`.github/workflows/<name>.yml`
- 結構包含 `name`, `on` (觸發器), `jobs`, `steps`。

### 3. 環境設定
- 設定正確的 `runs-on`（通常是 `ubuntu-latest`）。
- 使用正確的 Node/Python 版本。

### 4. 權限與安全
- 確保 `GITHUB_TOKEN` 有足夠的權限進行部署。
- 引導用戶在 Repo Settings 建立 Secrets。

---

## 最佳實踐

- **快取依賴**：使用 `actions/cache` 來加速建置過程（尤其是 `node_modules`）。
- **失敗通知**：在關鍵流程失敗時加入警報機制。
- **環境隔離**：區分 `production` 與 `staging` 環境的部署邏輯。
- **模組化**：對於複雜流程，考慮拆分多個 job 以利於平行運行。

---

## 觸發詞範例
- 「幫我做 GitHub Pages 自動部署」
- 「我想要 Push 之後自動執行測試」
- 「怎麼設定 GitHub Actions 的 Secret？」
- 「自動化我的專案建置流程」
