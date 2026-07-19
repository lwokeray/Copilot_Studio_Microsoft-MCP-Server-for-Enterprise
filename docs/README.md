# 文件導覽

依照以下順序完成 Client Secret 設定；每份文件只處理一個主題，避免把建置、Agent 設定與排錯混在同一篇長文中。

| 順序 | 文件 | 用途 |
|---|---|---|
| 1 | [Entra App 與權限](setup/01-entra-app-and-permissions.md) | 佈建 MCP Server、建立 MCP Client app，以及授與通用 scope 樣板。 |
| 2 | [Copilot Studio 連線](setup/02-copilot-studio-connection.md) | 設定 MCP Server、Web Redirect URI、Connection 與 MCP tools。 |
| 3 | [Agent 指示與常用開場提示詞](agent/instructions-and-starter-prompts.md) | 貼入 Agent 指示，並使用常用的開場提示詞。 |
| 4 | [官方情境開場提示詞目錄](agent/official-sample-prompts.md) | 依官方全部 sample prompt 情境整理的標頭／內容目錄。 |
| 5 | [疑難排解](troubleshooting/README.md) | 處理 Custom connector 修復、Client ID 與 Redirect URI 問題。 |

## 重要界線

- 此 repo 使用 Client Secret 路徑。
- Microsoft MCP Server for Enterprise 只支援唯讀 Microsoft Graph 查詢。
- Custom connector 是 MCP Server 建置失敗時的修復路徑，不是正常建置流程。
- 截圖均為註記教學素材；請勿提交未遮罩的 Secret、Token 或租戶資料。

## 官方來源

- [Microsoft MCP Server for Enterprise overview](https://learn.microsoft.com/zh-tw/graph/mcp-server/overview)
- [Get started with Microsoft MCP Server for Enterprise](https://learn.microsoft.com/en-us/graph/mcp-server/get-started)
- [Use Microsoft MCP Server for Enterprise from Copilot Studio](https://learn.microsoft.com/en-us/graph/mcp-server/use-enterprise-mcp-server-copilot-studio)
- [Sample prompts for Microsoft MCP Server for Enterprise](https://learn.microsoft.com/en-us/graph/mcp-server/mcp-server-sample-prompts)
- [microsoft/EnterpriseMCP](https://github.com/microsoft/EnterpriseMCP)
