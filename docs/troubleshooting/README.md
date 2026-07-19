# 疑難排解

<a id="custom-connector-repair"></a>

## MCP Server 建置錯誤：以 Custom connector 修復

**這不是正常建置流程。** 只有 MCP Server 無法建置、建立後無法正確使用時，才使用此修復路徑。沿用原本的 MCP Client app、Application (client) ID、Secret Value 與 delegated permissions；不要另建第二組 app。

### 1. General

設定 HTTPS、主機 `mcp.svc.cloud.microsoft` 與基底 URL `/`；完整 `/enterprise` 路徑留給 Definition 的 action。

![Custom connector 一般設定](../../assets/images/media/MCPEnterPriseCustCon1General.png)

Host 不要填入 `https://` 或 `/enterprise`。

### 2. Security

1. 選 **OAuth 2.0**、**Azure Active Directory**，並勾選 **Enable Service Principal support**。
2. 在 Secret options 選 **Use client secret**，填 MCP Client app 的 Application (client) ID 與 Secret Value。
3. Authorization URL 填 `https://login.microsoftonline.com`。
4. **Tenant ID 填此租戶的 Directory (tenant) ID**，不是 `organizations`。
5. 填圖中 Resource URL、Scope，保留 **Enable on-behalf-of login = false**。
6. 複製底部系統產生的 Redirect URL，回填 **Entra ID > App registrations > MCP Client app > Authentication > Web**，然後儲存。

![Custom connector Client Secret 安全性設定](../../assets/images/media/MCPEnterPriseCustCon2Security.png)

### 3. Definition

保留單一 `InvokeServer` action，Verb 為 POST，Request URL 為 `https://mcp.svc.cloud.microsoft/enterprise`，選 **Update connector** 儲存。

![Custom connector Definition 設定](../../assets/images/media/MCPEnterPriseCustCon3Definition.png)

不要為每個 Graph API 個別建立 action；Enterprise MCP Server 以三個 MCP tools 處理建議、欄位查詢與唯讀 GET。

## Client ID 填錯

Copilot Studio 的 Client ID 只能使用 MCP Client app 的 **Application (client) ID**。不要填官方 MCP Server app ID、Object ID 或 Directory (tenant) ID。

![Client ID 與其他識別碼的差異](../../assets/images/media/MCPServerClientID排錯說明.png)

<a id="redirect-uri-not-returned"></a>

## AADSTS50011：Redirect URI 不相符

從 MCP Server 或修復後的 Custom connector 頁複製系統產生的 Redirect URL，於 Entra 的 **Authentication > Web** 逐字貼上並儲存；之後刪除失敗的 Connection、重新建立並登入。

![Redirect URI 不相符的排錯](../../assets/images/media/RedirectURl排錯說明.png)

回到：[文件導覽](../README.md)。
