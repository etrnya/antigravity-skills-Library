---
name: web-scraping-expert
description: "Expert in web scraping and data extraction. Use when users need to gather data from websites, handle dynamic content, bypass bot detection (ethically), or structure unstructured web data into formats like JSON/CSV. Trigger when users say 'scrape this site', 'get data from X', 'crawl', or need to collect training data from the web."
source: custom
date_added: "2026-05-06"
---

# Web Scraping Expert — 網頁爬蟲與資料擷取專家

專精於從複雜的網頁中精準擷取所需數據，並將其轉化為結構化資訊。

---

## 核心能力

1. **靜態網頁擷取**：使用 BeautifulSoup 或 Scrapy 快速抓取 HTML 內容。
2. **動態內容處理**：處理由 JavaScript 渲染的網頁（使用 Selenium 或 Playwright）。
3. **資料結構化**：將雜亂的網頁內容轉化為乾淨的 JSON、CSV 或資料庫紀錄。
4. **爬蟲倫理與安全**：遵守 `robots.txt`，實作延遲（Delay）與 User-Agent 隨機化以避免被封鎖。

---

## 常用工具鏈

- **Python**：BeautifulSoup4, Request, Selenium, Scrapy, Playwright。
- **Node.js**：Puppeteer, Cheerio。
- **API 轉化**：將封閉網頁轉化為自定義 API 端點。

---

## 工作流程

1. **目標分析**：分析目標網頁的結構（DOM）與網路請求（Network Tab）。
2. **原型開發**：針對單一頁面撰寫擷取邏輯。
3. **規模化爬取**：處理分頁（Pagination）與異常處理（Error Handling）。
4. **資料清洗**：移除 HTML 標籤、清理空白字元、格式化日期與數字。

---

## 最佳實踐

- **失敗重試機制**：處理網路不穩定或暫時性的連線錯誤。
- **資料去重**：確保不會重複抓取相同的內容。
- **無頭模式 (Headless)**：在伺服器端高效執行，無需顯示瀏覽器介面。

---

## 觸發詞範例
- 「幫我抓取這個網站的所有語錄」
- 「我需要收集關於佛洛伊德的論文資料」
- 「寫一個爬蟲來自動下載圖片」
- 「如何爬取需要登入或動態載入的網頁？」
