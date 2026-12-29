# Ovata

Ovata is a website and online-shop platform in Taiwan that you run by talking to your AI tool. This plugin connects Codex and Claude to the Ovata MCP server, so your AI can manage products, posts, pages and orders, change your site's code, show the change on a preview, and you put it live yourself.

- MCP server: `https://platform-api.ovata.tw/mcp` (Streamable HTTP, sign-in with OAuth)
- Website: https://ovata.tw · Setup guide: https://ovata.tw/blog/connect-ovata-mcp
- Privacy: https://ovata.tw/privacy · Terms: https://ovata.tw/terms · Support: hello@ovata.tw

The plugin holds the MCP connection and one short skill that sends your AI to it. The steps, the instructions and today's prices are read from the MCP server each time, so an installed copy does not go out of date. Payment keys, refunds and permanent deletion stay in Ovata Console. The plugin is MIT licensed (see [LICENSE](LICENSE)). The rest of this page is in Traditional Chinese, the language Ovata's shop owners use.

讓 AI 開發工具幫 Ovata 網站的擁有者修改網站：管理商品、文章與頁面內容，修改網站程式，先放上預覽給擁有者看，再由擁有者自己按上線。不需要會 Git，也不需要 GitHub 帳號。

這個 plugin 包含：

- Ovata MCP 連線設定：`https://platform-api.ovata.tw/mcp`（Streamable HTTP，OAuth 登入）。
- 一份很短的 skill `ovata-site`：叫 AI 先問 Ovata MCP。

流程、網站程式、SDK 和內容的做法，以及現在的價格，都由 MCP 的 `get_started` 給，每次讀到的都是最新的，裝好後不用為了新內容更新 plugin。

安裝方式見上一層的 [README](../README.md)。第一次使用要登入：瀏覽器會打開 Ovata 的同意頁，確認是自己的帳號後按「允許連線」。

連線不會因為登出 Ovata 而中斷，閒置 90 天才需要重新連線；在 Console「個人設定 › 開發者」可以查看或撤銷。只想要 MCP、不裝 plugin 也可以，AI 讀到的做法一樣。
