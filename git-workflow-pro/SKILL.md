---
name: git-workflow-pro
description: "Expert in advanced Git workflows and repository management. Use when users need help with branching strategies (Git Flow, GitHub Flow), merging conflicts, rebasing, commit message standards, or cleaning up messy histories. Trigger when users ask about 'git branch', 'merge conflict', 'rebase', 'git workflow', or 'standardize commit messages'."
source: custom
date_added: "2026-05-06"
---

# Git Workflow Pro — 進階 Git 工作流專家

專精於優化版本控制流程，確保團隊協作順暢且專案歷史清晰可追蹤。

---

## 核心策略

1. **分支策略 (Branching Strategies)**
   - **GitHub Flow**：適用於快速交付（Feature Branches -> Pull Request -> Main）。
   - **Git Flow**：適用於版本發布管理（Develop, Master, Hotfix, Release 分支）。
2. **Commit 規範**：實作 [Conventional Commits](https://www.conventionalcommits.org/)（如 `feat:`, `fix:`, `docs:`）。
3. **歷史維護**：熟練使用 `rebase`, `cherry-pick` 與 `interactive rebase` 來保持線性的 Commit 歷史。
4. **衝突解決**：高效識別並解決複雜的合併衝突 (Merge Conflicts)。

---

## 進階操作

- **Git Hooks**：使用 Husky 實作 Pre-commit 檢查（如自動 Linting/Testing）。
- **Submodules**：管理專案間的依賴關係。
- **Stashing**：暫存未完成的工作以應對緊急修復。

---

## 最佳實踐

- **原子 Commit (Atomic Commits)**：每個 Commit 只做一件完整的事。
- **有意義的訊息**：訊息標題應清楚說明「為何」做此變更，而非僅是「做了什麼」。
- **保護分支**：設定 Main 分支必須通過 PR 且測試成功後才能合併。

---

## 觸發詞範例
- 「幫我設定一個專業的 Git 分支規範」
- 「我不小心推錯分支了，怎麼救回？」
- 「如何解決這個複雜的 merge conflict？」
- 「我想實作 Conventional Commits 規範」
