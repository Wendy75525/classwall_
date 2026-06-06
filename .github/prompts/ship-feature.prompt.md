---
description: "把「加一個小功能」從規劃到 PR 一條龍打包"
---

# 📦 Ship Feature — 一鍵打包小功能流程

## ✨ 用途
這個 prompt 用於把「加一個小功能」的完整流程包成一個互動式指令（使用者輸入 `/ship-feature <一句話描述>`），涵蓋從計畫 (plan)、實作 (code)、驗證 (verify)、commit 到建立 PR 的步驟。

## 🧾 前置閱讀
- #file:AGENTS.md
- #file:.github/prompts/add-skill.prompt.md
- #file:.github/prompts/add-page.prompt.md
- #file:.github/prompts/add-feature-likes-rank.prompt.md

## 🚀 使用方式（範例）
- `/ship-feature 在首頁新增依讚數排序按鈕`  — 在首頁 UI 上加一個切換排序的按鈕
- `/ship-feature 顯示問題卡的 created_at`  — 在問題卡上顯示建立時間
- `/ship-feature 新增 /about 頁面`  — 建立一個簡單的靜態 About 頁

## 🧭 步驟（必須依序、禁止跳步）
1. 🔍 讀規範：讀取 `AGENTS.md` 全文，並讀取與本任務有關的 `.github/instructions/*.instructions.md`，列出 3-5 條最相關的規則（例如 Supabase、Tailwind、Server/Client component 規範）。
2. 🗄️ 查 Schema：用 Supabase MCP 查詢 schema 與資料量（**只允許 SELECT**，禁止 INSERT/UPDATE/DELETE）。若無 MCP，提示使用者安裝或貼上 schema。
3. 📝 提計畫（暫停等待使用者確認 OK 開始動作）：列出要修改或新增的檔案清單、任何要變更的 schema patch（若需）、風險評估、建議的 branch 名稱與 commit message 範例、PR title。**在使用者回覆「OK 開始動」之前停下不動。**
4. 🛠️ 動手實作（在使用者允許後）：
   - 建新分支：`git checkout -b feat/<slug>`（或 `fix/<slug>`、`chore/<slug>` 視情況而定`）
   - 依計畫修改檔案；遵守專案規範：Tailwind v4 用 `bg-linear-*`（不要用 `bg-gradient-*`）；若改 schema，僅修改 `supabase/migrations/0001_init.sql`（保持冪等）；按讚相關改動只能呼叫 `increment_question_like` RPC。
   - 不要在 `main` 直接 commit。
5. ✅ 驗證流程（依序執行，任一失敗停下）：
   - `pnpm lint`
   - `pnpm format:check`
   - `pnpm build`
   若任何步驟失敗，印出錯誤訊息並詢問使用者是要修錯或回頭改計畫。
6. 📤 Commit 與 PR：
   - `git add` / `git commit -m "<type>: <short summary>"`
   - `git push -u origin HEAD`
   - 建 PR（範例）：
```
gh pr create --title "<PR title>" --body "Summary:\n- <bullet summary>\n\nTest plan:\n- [ ] pnpm lint\n- [ ] pnpm format:check\n- [ ] pnpm build"
```

## 📏 規範（強制）
- 絕不跳過 Plan 步驟。
- 絕不在 `main` 直接 commit。
- 驗證失敗時不得使用 `--no-verify` 或 `--force`。
- 不要 commit `node_modules` / `.next` / `.env*`。

## ⚠️ 常見卡關與應對（短列）
- Supabase MCP 未安裝 → 提示使用者安裝 MCP 或貼上 schema。
- `gh` 未登入 → 提醒使用者執行 `gh auth login`。
- lint 或 build 失敗 → 印出錯誤，詢問「要我修還是回頭改計畫？」。

## 🧾 風格與備註
- 內容與其他 prompt 保持同風格：繁體中文、bullet 為主、必要處以 code block 顯示指令。
- 第 3 步（提計畫）一定停下來等使用者確認。

---

請解析使用者輸入為 `slug`（kebab-case）與更詳細的變更說明，然後依上述流程互動。
