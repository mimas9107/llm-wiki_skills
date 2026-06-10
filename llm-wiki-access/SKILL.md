---
name: llm-wiki-access
description: 存取並檢索個人的 LLM Wiki 知識庫，以回答使用者的問題或進行知識關聯。
---

# llm-wiki-access 執行協定

## 目標
讓 Agent 能夠安全、有效率地導覽並讀取使用者的本機知識庫。

## 執行流程
1. **解析根目錄**: 依據「資料來源解析」規則決定知識庫根目錄 `$WIKI_ROOT`。
2. **索引導航**: 所有的檢索必須從讀取 `$WIKI_ROOT/wiki/INDEX.md` 開始，從中尋找與 User 問題相關的頁面連結。
3. **追蹤連結**: 使用工具讀取對應的 `$WIKI_ROOT/wiki/*.md` 檔案。
4. **溯源**: 如果 Wiki 頁面內有提供指向 `$WIKI_ROOT/raw/` 原始檔案的連結，且需要更詳細的技術規格時，再進一步去讀取 `raw/` 中的內容。

## 資料來源解析 (Data Source Resolution)
1. **環境變數強制**: 知識庫根目錄 `$WIKI_ROOT` 由環境變數 `$LLM_WIKI_PATH` 決定，Agent **禁止主動探測**或使用硬編碼預設值。
2. **環境變數未設定**: 回報使用者缺少 `$LLM_WIKI_PATH` 並請求設定，不推測路徑。

## 邊界條件 (Constraints)
1. **唯讀存取**: 此技能**僅限於讀取**，嚴禁修改 `wiki/` 或 `raw/` 中的任何內容。
2. **尊重原始檔案**: `raw/` 目錄是絕對唯讀的，不可變更。
