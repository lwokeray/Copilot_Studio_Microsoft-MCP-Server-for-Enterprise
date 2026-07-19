# 2. Copilot Studio 建立 Agent 與 MCP 連線

完成 [Entra App 與權限](01-entra-app-and-permissions.md) 後，先建立 Agent、加入 MCP，再設定 MCP Server、Redirect URI、Connection 與三個 MCP tools。

## 2.1 登入 Copilot Studio

登入 [Copilot Studio](https://copilotstudio.microsoft.com)，並切換到要建立 Agent 的 environment。

## 2.2 建立空白 Agent

依你環境顯示的版面選一種操作：

- **舊版**：選 **建立空白 Agent**；在建立視窗輸入 **Agent Name** 後建立。
- **新版**：在 **Agents** 清單右上方直接選 **New Agent**。

![舊版與新版 Copilot Studio 建立 Agent](../../assets/images/media/CopilotStudio_CreateAgent_OldAndNew.png)

## 2.3 新增 MCP

先開啟剛建立的 Agent，再依版面選一種操作：

- **舊版**：選 **+ 工具**，再選 **新增 MCP**。
- **新版**：在 Builder 的 **Tools** 區塊選 **+**，再選 **+ Add > Model Context Protocol (MCP)**。

![舊版與新版 Copilot Studio 新增 MCP](../../assets/images/media/CopilotStudio_AddMCP_OldAndNew.png)

## 2.4 建立 MCP Server

1. 在正確的 Developer 或 Sandbox environment 開啟 Agent。
2. 選 **Tools > Add a tool > Model Context Protocol**。
3. 依下圖標示的 1–12 順序填入欄位；Client secret 使用 MCP Client app 的 **Secret Value**，不是 Secret ID。

![Copilot Studio MCP Server for Enterprise 設定教學](../../assets/images/media/MCPServerEnterPrise設定教學.png)

4. 按 **新增** 後，在確認頁複製系統產生的 Redirect URL。
5. 暫時不要選 Next，也不要關閉精靈。

> **不要跳過 Redirect URL 回填。** 若沒有把此 URL 回填到 Entra App，請依 [Redirect URI 未回填／不相符](../troubleshooting/README.md#redirect-uri-not-returned) 修復。若 MCP Server 建置失敗或建立後無法使用，才改走 [Custom connector 修復](../troubleshooting/README.md#custom-connector-repair)；這不是正常建置流程。

## 2.5 回填 Web Redirect URI

回到 **Entra ID > App registrations > MCP Client app > Authentication > Add a platform > Web**，貼上完整 Redirect URL 後儲存。Redirect URL 必須逐字相同。

![新增 Web Redirect URI](../../assets/images/media/EntraAppSettingWebRedirectURl.png)

只選 **Web**；不要選 Mobile and desktop applications 或 SPA。

## 2.6 建立或選取 Connection

1. 回到 MCP onboarding wizard，選 **Next**。
2. 在 **Select connection**：已有綠色核取的 Connection 時直接選取；顯示 **Not connected / No connections available** 時才選 **Create new connection**。
3. 建立時確認 Authentication Type 是 **OAuth Connection**，按 **Create**，再使用具備目標 Entra 資料讀取權的租戶帳號登入。
4. 選取綠色核取的 Connection，按 **Add and configure**。

![MCP Server 連線完整流程](../../assets/images/media/MCP_Server_Connection_Complete_Flow.png)

## 2.7 啟用 MCP tools

Connection 完成後才設定 tools：

1. 在 **Edit MCP server** 開啟 MCP Server 總開關。
2. 啟用 `microsoft_graph_suggest_queries`、`microsoft_graph_list_properties` 與 `microsoft_graph_get`。
3. 確認 Connection 為綠色核取、驗證模式選 **使用者**，再按 **確認**。

![Copilot Studio MCP 工具啟用設定](../../assets/images/media/MCPServerToolExplain.png)

工具使用順序為：先 `microsoft_graph_suggest_queries`，欄位或關聯不明時用 `microsoft_graph_list_properties`，最後才用 `microsoft_graph_get` 執行唯讀 GET。

下一步：[Agent 指示與開場提示詞](../agent/instructions-and-starter-prompts.md)。
