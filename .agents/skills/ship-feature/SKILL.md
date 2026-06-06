---
name: ship-feature
description: "Implement interactive 'ship-feature' workflow. Triggers when (1) user requests `/ship-feature <short description>` or asks to run the ship-feature prompt, (2) a contributor adds/edits `.github/prompts/ship-feature.prompt.md`, (3) user asks the assistant to plan+ship a small feature (plan → code → verify → PR). Does NOT trigger for unrelated prompt edits."
version: 1.0
---

# Ship Feature Skill

這個 skill 用於協助使用者把「加一個小功能」從計畫一路做到 PR，採互動式問答引導。

主要內容（簡短）：

- 讀取 `AGENTS.md` 與相關 `.github/instructions/*.instructions.md`，列出 3–5 條相關規則。
- 使用 Supabase MCP 查 schema 與資料量（僅 SELECT）。
- 產出詳細計畫（檔案清單、schema patch、風險、branch/commit/PR 建議），並停在等待使用者確認「OK 開始動」。
- 在使用者允許後建立分支、修改檔案、跑 `pnpm lint` / `pnpm format:check` / `pnpm build`，任一失敗停下並回報錯誤。
- 最後 commit、push、建立 PR，PR body 包含 Summary 與 Test plan checklist。

規則要點（短列）：

- 絕不跳過 Plan 步驟；不得在 `main` 直接 commit；驗證失敗不得用 `--no-verify` 或 `--force`。
- Tailwind v4 要用 `bg-linear-*`；改 schema 一律改 `supabase/migrations/0001_init.sql`（保持冪等）；按讚走 `increment_question_like` RPC。

使用時的注意事項與限制：

- 若系統無法存取 Supabase MCP，請提示使用者安裝 MCP 或貼 schema。
- 若 `gh` 尚未登入，請要求使用者先 `gh auth login`。

短範例（互動摘要）：

1. 我會先讀 `AGENTS.md`，列出 3 條最重要規範。
2. 我會嘗試用 MCP 查 schema（只做 SELECT），並回報表、資料量。
3. 我會提計畫並等待使用者回覆 `OK 開始動`。
