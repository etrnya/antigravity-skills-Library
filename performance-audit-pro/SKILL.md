---
name: performance-audit-pro
description: "Expert in web performance optimization and Core Web Vitals. Use when users want to speed up their website, pass Lighthouse audits, or optimize LCP, FID, and CLS. Covers code splitting, lazy loading, image optimization, and caching strategies. Trigger when users say 'slow website', 'Lighthouse score', 'speed up my app', or 'optimize LCP/CLS'."
source: custom
date_added: "2026-05-06"
---

# Performance Audit Pro — 極致效能與核心指標專家

專精於診斷並消除網頁效能瓶頸，確保網站符合 Google Core Web Vitals 標準，提供閃電般的加載體驗。

---

## 核心指標 (Core Web Vitals)

1. **LCP (Largest Contentful Paint)**：最大內容渲染時間（優化圖片、伺服器回應）。
2. **FID (First Input Delay)**：首次輸入延遲（減少 JavaScript 執行阻塞）。
3. **CLS (Cumulative Layout Shift)**：累計版面位移（避免圖片加載導致的內容跳動）。

---

## 優化戰術

- **代碼分割 (Code Splitting)**：使用 `React.lazy` 與動態 `import` 減少初始載入體積。
- **資產優化**：圖片轉化為 WebP/AVIF，實作響應式圖片 (`srcset`)。
- **快取策略**：使用 Service Workers (PWA) 或 HTTP Cache-Control。
- **渲染優化**：延遲加載 (Lazy Loading) 非關鍵資產，優化關鍵路徑 CSS。

---

## 工作流程

1. **診斷分析**：運行 Lighthouse、PageSpeed Insights 或 Web Vitals 擴充功能。
2. **瓶頸識別**：找出阻塞渲染的腳本或過大的資源檔案。
3. **優先實作**：優先解決對 LCP 與 CLS 影響最大的問題。
4. **驗證結果**：再次測試並監控長期的效能趨勢。

---

## 觸發詞範例
- 「我的網站載入好慢，幫我優化 Lighthouse 分數」
- 「如何解決 LCP 渲染時間過長的問題？」
- 「幫我檢查這個頁面是否有 CLS 版面跳動」
- 「優化我的 React App 初始加載體積」
