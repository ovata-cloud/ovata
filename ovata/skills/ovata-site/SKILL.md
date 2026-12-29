---
name: ovata-site
description: 用 Ovata 做新網站，或修改、上線、管理自己的 Ovata 網站（商品、文章、頁面、版面、功能、網域、費用、遇到問題）時先讀：它帶你從 Ovata MCP 拿最新的做法和價格。
---

# Ovata 網站

做法、網站現況和價格都在 Ovata MCP，隨時會更新。這份檔案只說從哪裡開始，其他都以 MCP 回的為準。

1. 呼叫 `get_started`：已有網站帶 `site_id`（不知道就先 `list_sites`），還沒有網站不帶參數。
2. 照它回的 `guide` 和 `next_steps` 做。開始一種工作前，用 `get_started` 帶 `topic` 讀那份說明；哪種工作讀哪一份，看 `skill_routes`。
3. 流程、費用和 API 不要憑記憶回答。MCP 沒寫的，就說不知道。

沒有 `get_started` 這個工具，或它要求登入時，不要自己猜做法。Ovata 的連線網址是 https://platform-api.ovata.tw/mcp ，請使用者先登入它，再繼續：

- Claude Code：輸入 `/mcp`，選那條連線（plugin 裝的叫 ovata）登入。
- Codex：在 App 的 MCP 設定登入，或在終端機執行 `codex mcp login ovata`，再開新的對話。
