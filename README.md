# Post-Software｜後軟體時代（教師研習專案）

本專案用於規劃「後軟體時代」教師研習。目前主要內容與進度紀錄位於 Notion 的「後軟體時代」頁面。

## 資源總表

| 資源 | 類型 | 位置 / 連結 | 說明 | 狀態 |
| --- | --- | --- | --- | --- |
| 後軟體時代：人人都能開發自己的工具｜研習專案 | Notion 頁面 | https://app.notion.com/p/40e18ecbcf8d81ccb375e47d3185ce29 | 教師研習的主要內容、規劃與目前進展 | 使用中（已同步） |
| Post-Software | GitHub Repository | https://github.com/ChroHarp/Post-Software | 專案檔案、資源索引與協作文件 | 使用中 |
| 教師需求調查回覆 | Google Sheets | https://docs.google.com/spreadsheets/d/11FUQLKHB_8tKtzrVYleI7DxI_WxBu2Zgwx-YBx1Ot7U/edit?usp=drivesdk | 研習前教師需求問卷（截至 2026-12 已收到 7 份回覆） | 使用中 |

## 參考資料索引

- [軟體正變得完全短暫、即時生成且完全個人化（Pieter Levels / @levelsio，2026-12-27）](參考資料/levelsio-ephemeral-personal-software.md) — 已同步至 Notion（含完整子頁面）
- [AI 時代不會讓過去的功力沒有意義：先讓 AI 帶你把「一」建立起來（2026-12-30）](參考資料/build-the-one-first-in-ai-era.md) — 已同步至 Notion（含完整子頁面）
- [開發專案目錄新增案例（2026-12-31）](參考資料/2026-12-31-project-catalog.md) — 已同步至 Notion，僅收錄講師確認的 10 個案例
- [教師案例指南｜從讀資料、討論到試作（2026-12-31）](參考資料/2026-12-31-case-study-prompts.md) — 已同步至 Notion，10 個案例，含數學式與動態幾何、作品集建站、Word 講義排版與校樣
- [不用追逐「精準提示詞」：把 Agent 當成真正的工作夥伴來溝通（2027-01-02）](參考資料/agent-as-work-partner-not-prompt-chasing.md) — 已同步至 Notion（含完整子頁面）
- [《後軟體時代》課程內容與剪裁規劃書 v5 三循環定案版（2027-01-02）](參考資料/2027-01-02-v5-curriculum-and-pruning-plan.md) — 已同步至 Notion（含完整子頁面；TSRS 午餐實例開場、三循環問題→解法→實作 ≤20 分、ManimGX-Edu Skill 發展與自裝、InteractionOffice 逛展＋點菜 QA）
- [1 小時自製注音與繁中語音輸入法：從「找軟體」到「說出你要什麼」（蔡依澄 FB 貼文，2027-01-02）](參考資料/tsai-icheng-custom-input-method.md) — 已同步至 Notion（含完整子頁面）

## 給接手 Agent 的說明

1. 接手前請先閱讀本 Repo 的 [`AGENTS.md`](AGENTS.md)。
2. **Notion 是透過 MCP Server（`ServerName: "notion"`）連線，不會出現在 `<plugins>` 清單中**；請直接使用 `call_mcp_tool` 呼叫 `notion-fetch` 讀取主頁面（ID：`40e18ecbcf8d81ccb375e47d3185ce29`），不要因為 `<plugins>` 裡沒有 Notion 就要求使用者重新連線。
3. 目前此 Repository 同時作為資源索引與專案筆記庫；若 `參考資料/` 中有標註「Notion 待同步」的檔案，請優先補寫進 Notion 主頁對應段落。
