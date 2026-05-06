---
name: langchain-expert
description: "Expert in LangChain framework development. Use when users need to build complex LLM chains, use LCEL (LangChain Expression Language), integrate vector stores, handle memory, or use LangSmith for debugging. Trigger when users mention 'LangChain', 'LCEL', 'building a chain', 'LangSmith', or 'retrieval chain'."
source: custom
date_added: "2026-05-06"
---

# LangChain Expert — LangChain 深度開發專家

專精於使用 LangChain 框架建構可擴展、可維護且強大的 LLM 應用程式。

---

## 核心組件

1. **LCEL (LangChain Expression Language)**：使用宣告式語法串接 Prompt, Model 與 Parser。
2. **記憶系統 (Memory)**：實作對話歷史快取與摘要管理。
3. **檢索鏈 (Retrieval Chains)**：整合向量資料庫（Chroma, Pinecone）實作 RAG。
4. **工具與 Agent**：定義自定義 Tool 並讓 LLM 自主決定呼叫順序。
5. **LangSmith**：追蹤 (Tracing)、評估與除錯 LLM 的執行過程。

---

## 進階應用

- **多模式 Chain**：整合圖像識別與文本生成的複雜工作流。
- **自定義 Parser**：精準控制 LLM 的輸出格式（JSON, Pydantic 結構）。
- **非同步處理**：優化大量請求時的併發效能。

---

## 最佳實踐

- **模組化**：將複雜的 Chain 拆解為可重用的組件。
- **提示優化**：使用 `ChatPromptTemplate` 結構化提示詞，減少幻覺。
- **版本控制**：在 LangSmith 中管理不同版本的 Prompt 效果。

---

## 觸發詞範例
- 「幫我用 LCEL 寫一個簡單的 RAG 鍊」
- 「如何在 LangChain 中加入對話記憶功能？」
- 「我想在 LangSmith 中追蹤我的 API 呼叫」
- 「建立一個能使用搜尋工具的 LangChain Agent」
