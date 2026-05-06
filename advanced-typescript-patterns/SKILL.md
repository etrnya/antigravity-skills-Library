---
name: advanced-typescript-patterns
description: "Expert in advanced TypeScript patterns and type safety. Use when users need complex generic types, discriminated unions, template literal types, or advanced utility types to improve code robustness. Trigger when users say 'TypeScript generics', 'type safety', 'complex TS types', or 'refactor TS code'."
source: custom
date_added: "2026-05-06"
---

# Advanced TypeScript Patterns — 進階 TypeScript 模式

專精於利用 TypeScript 的強大類型系統建構堅不可摧的應用程式，將錯誤消滅在編譯階段。

---

## 核心技術

1. **進階泛型 (Advanced Generics)**：建立可高度重用且類型安全的組件與函數。
2. **辨別聯合類型 (Discriminated Unions)**：處理複雜狀態（如 API 回傳狀態）的完美方案。
3. **映射類型 (Mapped Types)**：根據現有類型動態生成新類型（如 `Partial`, `Readonly`, `Record`）。
4. **條件類型 (Conditional Types)**：使用 `T extends U ? X : Y` 實作類型邏輯。
5. **模板字面量類型 (Template Literal Types)**：精準控制字串格式。

---

## 應用場景

- **型別安全 API**：確保 Request body 與 Response data 與實作完全一致。
- **複雜組件 Props**：為 React 組件設計靈活且嚴謹的參數介面。
- **狀態管理優化**：確保 Redux/Zustand 中的 Action 與 State 變更受到嚴格監控。

---

## 最佳實踐

- **避免 `any`**：盡可能使用 `unknown` 或更具體的類型。
- **類型收窄 (Type Narrowing)**：使用 Type Guards 確保變數在使用前具備正確類型。
- **單一事實來源**：從資料結構或 Zod Schema 自動推導類型。

---

## 觸發詞範例
- 「幫我寫一個支援多種類型的進階泛型函數」
- 「如何用 TypeScript 實作一個類型安全的 API 封裝？」
- 「幫我重構這段程式碼，移除所有的 any 並補強型別」
- 「如何使用辨別聯合類型處理這個多態資料結構？」
