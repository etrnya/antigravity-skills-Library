---
name: i18n-localization
description: "Expert in internationalization (i18n) and localization (l10n). Use when users want to make their apps or documents multi-language. Covers translation management, i18next, React-intl, and handling RTL or date/number formats. Trigger when users say 'multi-language support', 'i18n', 'translate my app', 'add support for English/Chinese', or 'localization'."
source: custom
date_added: "2026-05-06"
---

# i18n & Localization — 國際化支援專家

專精於將應用程式轉化為全球通用的多語言系統，處理翻譯、在地化格式與使用者語系偏好。

---

## 核心功能

1. **翻譯架構 (Translation Frameworks)**：整合 i18next, react-i18next 或 Vue I18n。
2. **在地化格式 (Localization)**：自動調整日期、貨幣、數字格式（Intl API）。
3. **語系切換 (Language Switching)**：偵測瀏覽器語系、儲存使用者偏好（LocalStorage/Cookie）。
4. **靜態內容管理**：管理 JSON 翻譯字典檔案（Locales）。

---

## 技術挑戰處理

- **複數處理 (Pluralization)**：處理不同語言的單複數規則。
- **參數注入**：在翻譯字串中動態注入變數（如 `你好, {{name}}`）。
- **RTL 支援**：支援由右至左書寫的語言（如阿拉伯語）。
- **SEO 國際化**：正確設定 `hreflang` 標籤與路由（如 `/en`, `/zh-TW`）。

---

## 最佳實踐

- **Key 的命名規範**：使用語義化的命名（如 `header.nav.about_us`）。
- **回退語系 (Fallback)**：當某個翻譯缺失時，自動顯示預設語系（通常是英文）。
- **延遲載入**：僅載入當前語系的翻譯檔案，以優化載入效能。

---

## 觸發詞範例
- 「幫我幫網站加上中英文切換功能」
- 「如何用 i18next 處理 React 的翻譯？」
- 「我想讓日期格式能根據地區自動調整」
- 「建立一個多語言的翻譯字典檔案結構」
