---
name: ship-feature
description: "Implement interactive 'ship-feature' workflow. Triggers when (1) user requests `/ship-feature <short description>` or asks to run the ship-feature prompt, (2) a contributor adds/edits `.github/prompts/ship-feature.prompt.md`, (3) user asks the assistant to plan+ship a small feature (plan → code → verify → PR). Does NOT trigger for unrelated prompt edits."
version: 1.0
---

# Ship Feature (Claude mirror)

此檔為 `.agents/skills/ship-feature/SKILL.md` 的 Claude-compatible 複製，方便 Claude skill 探測與使用。

內容與行為與 Copilot 版本等價：讀取 `AGENTS.md` 與相關 instruction，用 MCP 查 schema（僅 SELECT），產出計畫並等待使用者同意後執行變更、驗證、commit 與建立 PR。
