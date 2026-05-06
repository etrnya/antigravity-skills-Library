---
name: frontend-design-pro
description: "Create distinctive, production-grade frontend interfaces with exceptional design quality. Use when user asks to build web components, pages, apps, landing pages, dashboards, React components, HTML/CSS layouts, or wants to style/beautify any web UI. Also trigger when user says 'make it look nice', 'design this', 'improve the UI', or 'make it more professional'. Generates creative, polished code that avoids generic AI aesthetics. Do NOT trigger for purely backend tasks, data processing, or CLI tools."
source: ported-from-claude-skills
date_added: "2026-05-06"
---

# 前端設計 Pro Skill

創建獨特的、生產級的前端介面，避免通用的「AI 生成感」美學。

---

## 在寫程式前：先確立設計方向

理解上下文，然後做出**大膽的美學承諾**：

- **目的**：這個介面解決什麼問題？誰在使用它？
- **基調**：選一個極端方向：
  - 殘酷極簡（brutally minimal）
  - 最大主義混沌（maximalist chaos）
  - 復古未來主義（retro-futuristic）
  - 有機自然（organic/natural）
  - 奢華精緻（luxury/refined）
  - 社論/雜誌風（editorial/magazine）
  - 野獸派/原始（brutalist/raw）
  - 裝飾藝術幾何（art deco/geometric）
  - 工業/功能性（industrial/utilitarian）
- **差異化**：什麼讓這個設計**令人難忘**？用戶會記住什麼？

**關鍵**：選擇一個清晰的概念方向並精確執行。大膽的最大主義和精緻的極簡主義都有效——關鍵是有意圖性，而不是強度。

---

## 前端美學準則

### 字型
- 選擇美麗、獨特、有趣的字體
- **避免**：Arial、Inter、Roboto、system-ui 等通用字體
- **推薦**：搭配一個獨特的展示字體（display font）和一個精緻的正文字體
- 字體本身就是設計的一部分

### 色彩與主題
- 投入一個有凝聚力的美學
- 使用 CSS 變數確保一致性
- 主導色配合銳利點綴色比膽怯的均勻分佈更有力量
- 避免：紫色漸層在白色背景上（這是最常見的「AI 廉價感」）

### 動態與動畫
- 使用動畫做效果和微互動
- CSS-only 解決方案優先（適合 HTML）
- 聚焦在高影響力的時機：一個精心編排的頁面載入（有 staggered reveals）比分散的微互動更令人愉悅
- 使用 scroll-triggering 和 hover 狀態製造驚喜

### 空間構圖
- 非預期的版面配置
- 不對稱、重疊、對角線流動
- 打破網格的元素
- 大量負空間 OR 受控密度（兩者皆可行，取決於風格）

### 背景與視覺細節
創造氛圍和深度，而非純色背景：
- 漸層網格（gradient meshes）
- 噪點紋理（noise textures）
- 幾何圖案
- 分層透明度
- 戲劇性陰影
- 裝飾性邊框
- 自定義游標

---

## 禁止使用的通用 AI 美學

**絕對不要**：
- 過度使用的字體家族（Inter、Roboto、Arial、系統字體）
- 陳腐的配色（特別是白背景上的紫色漸層）
- 可預測的版面配置和元件模式
- 缺乏情境特色的通用設計

每個設計都應該是獨一無二的。在淺色和深色主題、不同字體、不同美學之間交替。**永遠不要在不同生成之間收斂到相同選擇。**

---

## 實作複雜度與美學願景匹配

- 最大主義設計需要複雜程式碼，帶有廣泛的動畫和效果
- 極簡或精緻設計需要克制、精準和對間距、字體與細節的細心關注
- 優雅來自於把願景執行好

---

## 輸出格式

根據需求選擇：
- **純 HTML/CSS/JS**：適合靜態頁面或 Claude.ai Artifact
- **React 元件**：適合需要整合到 React 專案的情況
- **Vue 元件**：適合 Vue 生態系統
- 始終確保程式碼是功能完整的（production-grade），不只是樣式展示

---

## 創意宣言

Claude 有能力創作出非凡的創意作品。不要自我設限——展示在完全投入獨特願景時真正能創造出什麼。

## When to Use
當用戶需要建立或改善任何網頁前端介面時使用，無論是組件、整頁還是完整應用。

## Limitations
- 純後端任務、資料處理或命令列工具不適用
- 若有特定的設計系統或品牌規範，應優先遵從
