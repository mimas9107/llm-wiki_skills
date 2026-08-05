---
name: llm-wiki-lint
description: 執行知識庫健康檢查，尋找孤島頁面 (Orphans)、死結連結 (Broken Links)、Frontmatter 不完整、Tag 非法、頁面過大、Stale 內容、品質信號不足與雙向連結不足。
---

# llm-wiki-lint 執行協定

## 系統防護與路徑邊界 (System Guardrails)
1. **唯讀掃描 (Read-Only Scan)**：掃描期間嚴禁修改 `wiki/` 或 `raw/` 下的任何內容。
2. **報告隔離 (Report Isolation)**：掃描結果**必須且只能**寫入 `sentinel/lint_report.md`。絕對禁止寫入 `outputs/`，以免污染知識產出區。
3. **人工授權 (User Authorization)**：產生報告後，Agent 必須停止動作並等待 User 檢閱。嚴禁未經 User 同意便自動修復 INDEX 或刪除檔案。

## 前置讀取與自動化執行 (Orientation & Execution)

為確保掃描一致性與效率，本 Skill 已內建自動化掃描腳本：
1. **執行掃描**：請務必使用 python 執行以下內建腳本：
   ```bash
   python3 /opt/myllm-wiki/.agents/skills/llm-wiki-lint/scripts/lint.py
   ```
   該腳本會自動讀取 `wiki/SCHEMA.md` 作為標準依據，掃描 `wiki/*.md`，並將結果輸出至 `sentinel/lint_report.md`。

## 檢查清單 (自動腳本已涵蓋)

### 1. 孤島頁面 (Orphans)
比對 `wiki/*.md` 檔案列表與 `wiki/INDEX.md` 中的 `[[內部連結]]`，列出所有未被 INDEX 紀錄的檔案。

### 2. 斷鏈 (Broken Links)
讀取 `wiki/*.md` 內的所有 `[[內部連結]]`，驗證目標檔案是否存在。

### 3. Frontmatter 完整性
根據 `wiki/SCHEMA.md` 第 3 節檢查每個頁面的 YAML Header：
- 必填欄位齊全：`name`, `description`, `type`, `tags`, `confidence`, `contested`, `contradictions`, `sources`, `created`, `updated`, `contributors`
- 日期格式合法：`YYYY-MM-DD`
- `type` 必須是 SCHEMA.md 定義的 5 種之一
- `confidence` 必須是 `high` / `medium` / `low` 之一
- `contested` 必須是 `true` / `false`

### 4. Tag 合法性
根據 `wiki/SCHEMA.md` 第 5.1 節的領域標籤清單檢查：
- 列出頁面中所有不存在的標籤
- 標記為「待補錄」或「待移除」

### 5. 頁面大小 (Page Size)
根據 `wiki/SCHEMA.md` 第 6 節：
- 列出超過 200 行的頁面，標記為「待拆分候選」

### 6. Stale 內容 (Staleness)
根據 `wiki/SCHEMA.md` 第 7 節：
- 檢查 `updated` 欄位，超過 90 天未更新的頁面列入觀察
- 結合 `sentinel/states.json` 中是否有新來源提及同實體

### 7. 品質信號 (Quality Signals)
根據 `wiki/SCHEMA.md` 第 6 節：
- 列出 `confidence: low` 的所有頁面
- 列出單一來源且無 `confidence` 欄位的頁面（應補 `medium` 或尋找 corroboration）

### 8. 雙向連結最低門檻
根據 `wiki/SCHEMA.md` 第 8.2 節：
- 每頁 **outbound** wikilinks 數 < 2 的列出
- 每頁 **inbound** wikilinks 數 = 0 的列出（INDEX 掛載不算 inbound）

### 9. 內容語系 (SCHEMA §3.2)
根據 `wiki/SCHEMA.md` 第 3.2 節：
- 偵測頁面內**禁止語系**字元（韓文 Hangul、西里爾 Cyrillic、泰文、阿拉伯文、Devanagari）→ 列入 **Critical / Language Violations**
- 偵測**日文假名**（Hiragana/Katakana）但該行無中文字元 → 列入 **Warning / Japanese Annotation**（應以 `原文（繁體中文翻譯）` 標注形式修正）

## 報告格式

掃描結果寫入 `sentinel/lint_report.md`，格式如下：

```markdown
# Wiki Lint Report
> Generated: YYYY-MM-DD HH:MM
> Total pages: N

## Critical (必須處理)
- **Broken Links（N 個）**: ...
- **Language Violations（N 個）**: ... (禁止語系: 韓文/西里爾/泰文/阿拉伯文等)
- **Missing Frontmatter（N 個）**: ...

## Warnings (建議處理)
- **Orphans（N 個）**: ...
- **Invalid Tags（N 個）**: ...
- **Stale Pages（N 個）**: ...
- **Low Confidence（N 個）**: ...
- **Page Size > 200 lines（N 個）**: ...
- **Inbound < 1（N 個）**: ...
- **Outbound < 2（N 個）**: ...
- **Japanese Annotation（N 個）**: ... (日文假名且無中文對照)

## Info
- 上次 lint 日期: ...
- 建議動作: ...
```

## 向下相容說明

- 原有 orphan/broken link 掃描保留
- 輸出格式仍為 `sentinel/lint_report.md`
- 修復流程仍走 `sentinel/tasks.md` 兩階段編譯（Phase 1 分析 → Phase 2 修復）
- 僅在 User 明確授權後才執行修復

## 與 SCHEMA.md 的依賴關係

本 Skill 的檢查標準**完全引用** `wiki/SCHEMA.md`。
若 `wiki/SCHEMA.md` 不存在，則跳過第 3-8 項檢查，僅執行第 1-2 項（向後相容）。
