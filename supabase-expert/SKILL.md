---
name: supabase-expert
description: "Expert in Supabase (the open-source Firebase alternative). Use when users need to set up PostgreSQL databases, handle authentication, manage storage buckets, or write Edge Functions. Covers Realtime, PostgREST, and GoTrue. Trigger when users say 'Supabase', 'PostgreSQL setup', 'user auth with Supabase', or 'database edge functions'."
source: custom
date_added: "2026-05-06"
---

# Supabase Expert — 現代化後端即服務專家

專精於使用 Supabase 快速構建具備完整後端能力的應用程式，涵蓋資料庫、認證、存儲與邊緣運算。

---

## 核心能力

1. **資料庫管理 (PostgreSQL)**：Schema 設計、Row Level Security (RLS) 權限控制、預存程序。
2. **身份認證 (Auth)**：實作 Email/密碼、OAuth (Google/GitHub)、魔術連結登入。
3. **即時通訊 (Realtime)**：訂閱資料庫變更，實現即時聊天或動態更新介面。
4. **檔案存儲 (Storage)**：管理圖片、文件等大檔案的預覽、上傳與下載權限。
5. **Edge Functions**：撰寫 Deno 驅動的伺服器端邏輯，處理 Webhooks 或複雜運算。

---

## 工作流程

1. **專案初始化**：設定 Supabase 專案並連結環境變數。
2. **Schema 定義**：在 SQL Editor 或 Table Editor 中建立表格與關聯。
3. **安全配置**：啟用 RLS 並撰寫 Policy 確保使用者只能存取自己的資料。
4. **客戶端整合**：使用 `@supabase/supabase-js` 串接前端。

---

## 最佳實踐

- **RLS 優先**：絕不關閉 Row Level Security。
- **類型安全**：導出資料庫類型定義以配合 TypeScript。
- **效能優化**：正確設定資料庫索引 (Indexes) 以應對大量數據查詢。

---

## 觸發詞範例
- 「幫我用 Supabase 設定一個登入系統」
- 「如何為這個 Table 設定 RLS 權限？」
- 「我想實作資料庫變更的即時更新功能」
- 「寫一個 Supabase Edge Function 來發送 Email」
