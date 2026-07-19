# 2. Copilot Studio 連線

完成 [Entra App 與權限](01-entra-app-and-permissions.md) 後，依本頁設定 MCP Server、Redirect URI、Connection 與三個 MCP tools。

## 2.1 建立 MCP Server

1. 在正確的 Developer 或 Sandbox environment 開啟 Agent。
2. 選 **Tools > Add a tool > Model Context Protocol**。
3. 依下圖標示的 1–12 順序填入欄位；Client secret 使用 MCP Client app 的 **Secret Value**，不是 Secret ID。

![Copilot Studio MCP Server for Enterprise 設定教學](../../assets/images/media/MCPServerEnterPrise設定教學.png)

4. 按 **新增** 後，在確認頁複製系統產生的 Redirect URL。
5. 暫時不要選 Next，也不要關閉精靈。

## 2.2 回填 Web Redirect URI

回到 **Entra ID > App registrations > MCP Client app > Authentication > Add a platform > Web**，貼上完整 Redirect URL 後儲存。Redirect URL 必須逐字相同。

![新增 Web Redirect URI](../../assets/images/media/EntraAppSettingWebRedirectURl.png)

只選 **Web**；不要選 Mobile and desktop applications 或 SPA。

## 2.3 建立或選取 Connection

1. 回到 MCP onboarding wizard，選 **Next**。
2. 在 **Select connection**：已有綠色核取的 Connection 時直接選取；顯示 **Not connected / No connections available** 時才選 **Create new connection**。
3. 建立時確認 Authentication Type 是 **OAuth Connection**，按 **Create**，再使用具備目標 Entra 資料讀取權的租戶帳號登入。
4. 選取綠色核取的 Connection，按 **Add and configure**。

![MCP Server 連線完整流程](../../assets/images/media/MCP_Server_Connection_Complete_Flow.png)

## 2.4 啟用 MCP tools

Connection 完成後才設定 tools：

1. 在 **Edit MCP server** 開啟 MCP Server 總開關。
2. 啟用 `microsoft_graph_suggest_queries`、`microsoft_graph_list_properties` 與 `microsoft_graph_get`。
3. 確認 Connection 為綠色核取、驗證模式選 **使用者**，再按 **確認**。

![Copilot Studio MCP 工具啟用設定](../../assets/images/media/MCPServerToolExplain.png)

工具使用順序為：先 `microsoft_graph_suggest_queries`，欄位或關聯不明時用 `microsoft_graph_list_properties`，最後才用 `microsoft_graph_get` 執行唯讀 GET。

下一步：[Agent 指示與開場提示詞](../agent/instructions-and-starter-prompts.md)。
