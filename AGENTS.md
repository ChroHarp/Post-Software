# AGENTS.md — Post-Software 專案協作規則

## 重要：Notion 連線方式（必讀，避免誤判未連線）

- **Notion 是透過 MCP Server（`notion`）連線，不會出現在 `<plugins>` 清單中。**
- **嚴禁**因為 `<plugins>` 中沒有 `notion` 就認定 Notion 未連線，也**不要**要求使用者重新連線 Notion。
- 請直接檢查 `<mcp_servers>` 中的 `notion`（並閱讀對應的 schema 檔，例如 `notion-fetch.json`、`notion-update-page.json`），使用 `call_mcp_tool`（`ServerName: "notion"`）存取 Notion：
  - 專案主頁面 ID：`40e18ecbcf8d81ccb375e47d3185ce29`
  - 專案主頁面 URL：`https://app.notion.com/p/40e18ecbcf8d81ccb375e47d3185ce29`
- 只有在實際呼叫 `call_mcp_tool(ServerName="notion", ...)` 確實回傳認證失敗或無法連線錯誤時，才回報錯誤。

## 同步慣例

- 新增觀點、參考資料或課程規劃時，應同步更新：
  1. Notion 主頁面（`40e18ecbcf8d81ccb375e47d3185ce29`）對應段落
  2. 本 Repo 的 `參考資料/` 筆記檔與 `README.md` 索引，並提交推送至 GitHub
