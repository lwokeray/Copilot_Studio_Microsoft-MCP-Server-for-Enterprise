# 1. Entra App 與權限

本頁完成 MCP Server 服務主體、MCP Client app registration 與通用 delegated permissions 樣板。

![Microsoft MCP Server for Enterprise 用途與案例](../../assets/images/media/Microsoft%20MCP%20Server%20用途與案例.png)

Microsoft MCP Server for Enterprise 將自然語言問題轉成唯讀 Microsoft Graph 查詢。結果仍受登入者角色、Conditional Access 與已授與 delegated permissions 限制。

## 前置條件與固定值

| 項目 | 值 |
|---|---|
| MCP Server URL | `https://mcp.svc.cloud.microsoft/enterprise` |
| MCP Server app ID | `e8c77dc2-69b3-43f4-bc51-3213c9d915b4` |
| Authorization URL | `https://login.microsoftonline.com/organizations/oauth2/v2.0/authorize` |
| Token / Refresh URL | `https://login.microsoftonline.com/organizations/oauth2/v2.0/token` |
| OAuth scope | `api://e8c77dc2-69b3-43f4-bc51-3213c9d915b4/.default` |

需要可建立 app registration 的 Entra 管理角色、可編輯的 Copilot Studio Agent，以及可使用 custom connector 的 Developer 或 Sandbox environment。

## 1.1 一次性佈建 MCP Server 服務主體

每個租戶只需一次。以具備權限的管理員登入 Graph Explorer 後執行：

```http
POST https://graph.microsoft.com/v1.0/servicePrincipals
Content-Type: application/json

{ "appId": "e8c77dc2-69b3-43f4-bc51-3213c9d915b4" }
```

![Graph Explorer 建立 Microsoft MCP Server for Enterprise 服務主體](../../assets/images/media/GraphExplorerCreateMCPApp.png)

成功時會回傳 `Created - 201`。若服務主體已存在，不要重複建立。

## 1.2 建立 MCP Client app registration

1. 進入 **Microsoft Entra admin center > App registrations > New registration**。
2. 建立代表 Copilot Studio connector 的 app，帳戶類型選 **Accounts in this organizational directory only**。
3. 在 **Certificates & secrets > Client secrets** 建立 secret，立即安全保存 **Secret Value**，不是 Secret ID。
4. 記錄 **Application (client) ID** 與 **Directory (tenant) ID**。
5. Redirect URI 先留白；完成 Copilot Studio 設定後才在 **Authentication > Add a platform > Web** 新增系統產生的 URL。

![建立單一租戶 MCP Client app registration](../../assets/images/media/EntraAppCreateMCPApp.png)

![MCP Client app 的 Client ID、Tenant ID 與 Client Secret](../../assets/images/media/MCPEnterPriseEntraAppClientTelant.png)

> [!IMPORTANT]
> Copilot Studio 的 Client ID 必須填 MCP Client app 的 **Application (client) ID**；不要填 MCP Server app ID、Object ID 或 Directory (tenant) ID。

## 1.3 授與通用 MCP delegated permissions

通用樣板選取 MCP Client app 實際顯示且已啟用的所有 `MCP.*` delegated permissions，接著由管理員執行 **Grant admin consent**。

1. 開啟 **API permissions > Add a permission**。
2. 選 **Microsoft MCP Server for Enterprise > Delegated permissions**。
3. 展開 **MCP**，勾選目前 Portal 顯示且可用的所有 scopes。
4. 選 **Add permissions**，再執行 **Grant admin consent**。

![MCP 委派權限設定流程](../../assets/images/media/MCP_Delegated_Permissions_Flow.png)

圖中顯示 `MCP (40)`；當 Portal 與參考清單的項目數不同時，以 MCP Client app 實際顯示且已啟用的 scopes 為準，並記錄授與結果。

<details>
<summary>目前官方清單的 41 個 MCP scope 名稱</summary>

```text
MCP.AccessReview.Read.All
MCP.AdministrativeUnit.Read.All
MCP.Application.Read.All
MCP.AuditLog.Read.All
MCP.AuthenticationContext.Read.All
MCP.DelegatedPermissionGrant.Read.All
MCP.Device.Read.All
MCP.DirectoryRecommendations.Read.All
MCP.Domain.Read.All
MCP.EntitlementManagement.Read.All
MCP.Group.Read.All
MCP.GroupMember.Read.All
MCP.GroupSettings.Read.All
MCP.HealthMonitoringAlert.Read.All
MCP.IdentityRiskEvent.Read.All
MCP.IdentityRiskyServicePrincipal.Read.All
MCP.IdentityRiskyUser.Read.All
MCP.LicenseAssignment.Read.All
MCP.LifecycleWorkflows.Read.All
MCP.LifecycleWorkflows-CustomExt.Read.All
MCP.LifecycleWorkflows-Reports.Read.All
MCP.LifecycleWorkflows-Workflow.Read.All
MCP.LifecycleWorkflows-Workflow.ReadBasic.All
MCP.NetworkAccess.Read.All
MCP.NetworkAccess-Reports.Read.All
MCP.Organization.Read.All
MCP.OrgContact.Read.All
MCP.Policy.Read.All
MCP.Policy.Read.ConditionalAccess
MCP.ProvisioningLog.Read.All
MCP.Reports.Read.All
MCP.RoleAssignmentSchedule.Read.Directory
MCP.RoleEligibilitySchedule.Read.Directory
MCP.RoleManagement.Read.Directory
MCP.SecurityAlert.Read.All
MCP.SecurityIncident.Read.All
MCP.ServiceHealth.Read.All
MCP.ServiceMessage.Read.All
MCP.Synchronization.Read.All
MCP.User.Read.All
MCP.UserAuthenticationMethod.Read.All
```

</details>

下一步：[Copilot Studio 連線](02-copilot-studio-connection.md)。
