# Microsoft MCP Server for Enterprise × Copilot Studio

## Client Secret 連線流程重寫版

適用於將 Copilot Studio Agent 連線至 Microsoft MCP Server for Enterprise 的管理員。本手冊以 Microsoft Learn 的 Copilot Studio 指引為主，並以 `microsoft/EnterpriseMCP` 官方儲存庫補充服務主體、端點與用戶端背景資訊。

> [!IMPORTANT]
> Microsoft MCP Server for Enterprise 目前為 Public Preview，僅支援 Microsoft Entra 身分與目錄資料的唯讀情境。它使用 delegated permissions，所有要求仍受登入者角色、已授與的 `MCP.*` scope、Conditional Access 與 Microsoft Graph 節流限制。

> [!IMPORTANT]
> 本手冊採用 **Client Secret** 完成 Copilot Studio 的 MCP 連線：先在 Entra app registration 建立 Secret Value，再填入 MCP connector，最後建立或選取使用者 Connection。

## 目錄

- [1. 服務範圍與架構](#1-服務範圍與架構)
- [2. 前置條件與設定常數](#2-前置條件與設定常數)
- [3. 端對端流程](#3-端對端流程)
- [4. 一次性佈建 MCP Server 服務主體](#4-一次性佈建-mcp-server-服務主體)
- [5. 建立 MCP Client app registration](#5-建立-mcp-client-app-registration)
- [6. 授與通用樣板的 MCP delegated permissions](#6-授與通用樣板的-mcp-delegated-permissions)
- [7. 在 Copilot Studio 建立 MCP connector](#7-在-copilot-studio-建立-mcp-connector)
- [8. 測試連線並完成 Agent 工具](#8-測試連線並完成-agent-工具)
- [9. Agent 行為、驗收與營運](#9-agent-行為驗收與營運)
- [10. 疑難排解](#10-疑難排解)
- [11. 官方來源](#11-官方來源)

## 1. 服務範圍與架構

Microsoft MCP Server for Enterprise 是位於 `https://mcp.svc.cloud.microsoft/enterprise` 的遠端 MCP 服務。Agent 將自然語言問題交給服務，服務使用 RAG 尋找合適的 Microsoft Graph 查詢範例，再以登入使用者的 delegated token 執行唯讀 Graph 要求。服務會將 Graph JSON 結果傳回 MCP client，由 Agent 轉為自然語言答案。

![Microsoft MCP Server for Enterprise 用途與案例](../assets/images/media/Microsoft%20MCP%20Server%20用途與案例.png)

*圖 1-1　服務會把 Agent 的自然語言問題轉成唯讀 Microsoft Graph 查詢；結果同時受 MCP delegated permissions 與登入者既有 Entra 權限限制。*

| 元件 | 責任 | 安全邊界 |
|---|---|---|
| Copilot Studio Agent | 接收問題、呼叫 MCP tool、呈現答案 | 不提升使用者權限 |
| MCP Client app registration | 代表 connector 取得 delegated token | 只授與核准的 `MCP.*` scopes |
| Copilot Studio MCP connector | 持有 OAuth 連線設定與 Client Secret | 只使用指定的 MCP Client app 與核准 scope |
| Microsoft MCP Server for Enterprise | 將意圖轉為候選 Graph 查詢並執行唯讀要求 | 受 scope、使用者角色與 Graph 原則限制 |
| Microsoft Graph | 回傳租戶資料與執行節流、稽核 | 不支援透過此 MCP Server 寫入 |

### 服務限制

- Preview 期間聚焦於 Entra 使用者、群組、應用程式、裝置與管理報表等唯讀情境。
- 官方概觀目前列出 Global service 可用；US Government L4、US Government L5 與 21Vianet 不可用。
- 每位使用者上限為每分鐘 100 個要求；`microsoft_graph_get` 另受 Microsoft Graph throttling 限制。
- 啟用服務不另收 MCP 費用，但存取 PIM、Identity Governance 等資料仍需相應 Microsoft Entra 授權。

## 2. 前置條件與設定常數

### 前置條件

| 類別 | 需要項目 |
|---|---|
| Entra | 租戶管理帳號；Cloud Application Administrator 可建立與設定 connector。登入者也必須具備所查 Graph 資料所需的目錄角色。 |
| Copilot Studio | 可編輯的 Agent，以及可建立 MCP 工具的 Developer 或 Sandbox environment。避免使用預設環境。 |
| App registration | 單一租戶 MCP Client app、Application (client) ID、Directory (tenant) ID。 |
| 治理 | 已核准 scope 清單、測試帳號、資料輸出限制、監控與回退責任人。 |

### 不可任意變更的官方值

| 欄位 | 值 |
|---|---|
| MCP Server URL | `https://mcp.svc.cloud.microsoft/enterprise` |
| MCP Server app ID | `e8c77dc2-69b3-43f4-bc51-3213c9d915b4` |
| Authorization URL | `https://login.microsoftonline.com/organizations/oauth2/v2.0/authorize` |
| Token URL / Refresh URL | `https://login.microsoftonline.com/organizations/oauth2/v2.0/token` |
| OAuth scopes | `api://e8c77dc2-69b3-43f4-bc51-3213c9d915b4/.default` |

## 3. 端對端流程

| 順序 | 工作 | 完成條件 |
|---|---|---|
| 1 | 佈建 Microsoft MCP Server for Enterprise 服務主體 | 租戶中可找到官方服務主體 |
| 2 | 建立單一租戶 MCP Client app | 已記錄 Client ID 與 Tenant ID |
| 3 | 授與通用樣板的所有可用 `MCP.*` delegated permissions | 已完成 admin consent，並記錄實際授與清單 |
| 4 | 在 Copilot Studio 建立 MCP connector | OAuth Manual 欄位已填，Redirect URL 已複製 |
| 5 | 在 Entra 登錄 Web Redirect URI | URI 與 Copilot Studio 產生值完全相同 |
| 6 | 回 Copilot Studio 建立或選取 Connection | 登入成功，Connection 顯示綠色核取 |
| 7 | 完成 Add and configure | Agent 可完成一個唯讀 Entra 查詢 |

## 4. 一次性佈建 MCP Server 服務主體

每個租戶只需佈建一次官方服務主體。官方 `EnterpriseMCP` 儲存庫提供 Graph Explorer 方式：以具備權限的管理員登入後，送出以下要求。

```http
POST https://graph.microsoft.com/v1.0/servicePrincipals
Content-Type: application/json

{ "appId": "e8c77dc2-69b3-43f4-bc51-3213c9d915b4" }
```

成功後，將服務主體 Object ID 記入變更紀錄。若服務主體已存在，不要重複建立。

![Graph Explorer 建立 Microsoft MCP Server for Enterprise 服務主體](../assets/images/media/GraphExplorerCreateMCPApp.png)

*圖 4-1　Graph Explorer 的一次性服務主體佈建範例；成功時回應為 `Created - 201`。*

也可採用 Microsoft Learn 的 `Microsoft.Entra.Beta` 自動化流程佈建服務；該流程會同時為 Visual Studio Code 授權。Copilot Studio 使用自訂 MCP Client app 時，仍須完成後續 app registration、scope 與 connector 設定。

## 5. 建立 MCP Client app registration

1. 進入 **Microsoft Entra admin center > App registrations > New registration**。
2. 建立代表 Copilot Studio connector 的 app，帳戶類型選 **Accounts in this organizational directory only**。
3. 記錄 **Application (client) ID** 與 **Directory (tenant) ID**。
4. 在 **Certificates & secrets > Client secrets > New client secret** 建立密碼；建立後立即安全保存 **Value**（不是 Secret ID）。
5. 暫時不要把 redirect URI 猜成固定值。Copilot Studio 建立 connector 後會產生專屬 Redirect URL，必須使用該精確值。
6. Redirect URL 取得後，進入 **Authentication > Add a platform > Web**，貼上 URL 並儲存。

![建立單一租戶 MCP Client app registration](../assets/images/media/EntraAppCreateMCPApp.png)

*圖 5-1　在 Entra 建立 MCP Client app 時選單一租戶；Redirect URI 可先留白，待 connector 產生實際值後再新增 Web URI。*

![MCP Client app 的 Client ID、Tenant ID 與 Client Secret](../assets/images/media/MCPEnterPriseEntraAppClientTelant.png)

*圖 5-2　複製 MCP Client app 的 **Application (client) ID** 和 **Directory (tenant) ID**；在「憑證及密碼」建立後複製 Secret Value。此流程使用 Client Secret。*

> [!IMPORTANT]
> Copilot Studio 需要 **Web** redirect URI，因為它是 confidential client。請勿選 Mobile and desktop applications；那會將 app 視為 public client，並不符合官方 Copilot Studio 指引。

## 6. 授與通用樣板的 MCP delegated permissions

本 repo 的**通用樣板預設授與 Portal 中目前可用的全部 `MCP.*` delegated scopes**，以支援完整的 Entra 唯讀查詢情境。這不是最小權限設定；若正式環境減少 scope，必須同時收斂第 9 節 Agent 指示與可接受的查詢範圍。

> [!NOTE]
> 圖 6-1 的擷取畫面顯示 `MCP (40)`，因此該租戶／版本應選取畫面中全部 40 個 scopes。你提供的 scope 清單與 Microsoft Learn 目前列出的清單則有 41 個項目。當 Portal 計數與參考清單不同時，請以 MCP Client app 實際顯示且已啟用的項目為準，選取全部後記錄實際授與清單。Agent 不可假設未授與的 scope 可用。

1. 在 MCP Client app 中開啟 **API permissions > Add a permission**。
2. 搜尋並選取 **Microsoft MCP Server for Enterprise**。
3. 選 **Delegated permissions**。本服務不支援 app-only permissions 或 app-only workflow。
4. 展開 **MCP**，勾選目前 Portal 顯示且已啟用的全部 scopes；如圖顯示 `MCP (40)`，就勾選全部 40 個。
5. 選 **Add permissions**。
6. 由核准的管理員執行 **Grant admin consent**。
7. 確認每一項已核准 scope 的名稱以 `MCP.` 開頭、Type 為 Delegated，且 Status 為 Granted。

### 通用樣板 scope 清單（目前 41 個名稱）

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

![MCP 委派權限設定流程](../assets/images/media/MCP_Delegated_Permissions_Flow.png)

*圖 6-1　此租戶版本顯示 MCP (40)，通用樣板應選取畫面中所有 delegated permissions，並由管理員完成同意。*

## 7. 在 Copilot Studio 建立 MCP connector

1. 在正確的 Developer 或 Sandbox environment 開啟 Agent。
2. 選 **Tools > Add a tool > Model Context Protocol**。
3. 依下圖標示的 1–12 順序填入所有欄位；Client secret 必須使用第 5 節建立時複製的 **Secret Value**，不是 Secret ID。

![Copilot Studio MCP Server for Enterprise 設定教學](../assets/images/media/MCPServerEnterPrise設定教學.png)

*圖 7-1　MCP Server for Enterprise 的 Client Secret 設定。A 區填入伺服器、OAuth 2.0、Manual、Client ID 與 Secret Value；B 區填入 Microsoft Entra OAuth 端點與 MCP scope，最後按「新增」。*

4. 在確認頁複製 Redirect URL。
5. **先不要選 Next，也不要關閉精靈。** 回到 MCP Client app registration，將剛複製的 Redirect URL 新增到 **Authentication > Add a platform > Web**，儲存後再回到精靈。

### 將 Redirect URL 登錄到 Entra

從 MCP Server 頁面複製系統產生的 Redirect URL，回到 **Entra ID > App registrations > MCP Client app > Authentication**，新增 **Web** 平台並貼上完整字串後儲存。這是連線成功前的必要回填步驟。

![新增 Web Redirect URI](../assets/images/media/EntraAppSettingWebRedirectURl.png)

*圖 7-2　只能選 Web；Redirect URL 必須逐字相同，不能自行縮短、改網域或改結尾斜線。*

## 8. 測試連線並完成 Agent 工具

1. 回到保持開啟的 MCP onboarding wizard，選 **Next**。
2. 在 **Select connection** 畫面判斷目前狀態：
   - 已有綠色核取的 Connection：直接選取該連線。
   - 顯示 **Not connected / No connections available**：選 **Create new connection**。
3. 建立新連線時，確認 Authentication Type 為 **OAuth Connection**，選 **Create**。
4. 在 Microsoft 登入畫面使用具備目標 Entra 資料讀取權的租戶帳號登入，並完成組織要求的同意。
5. 返回 Copilot Studio 後，選取新建立且顯示綠色核取的 Connection，再選 **Add and configure**。

![MCP Server 連線完整流程](../assets/images/media/MCP_Server_Connection_Complete_Flow.png)

*圖 8-1　Connection 的判斷與建立流程。已有綠色核取的 Connection 時直接選取；沒有連線時才建立、登入與完成必要同意。*

### 連線完成後啟用三個 MCP tools

1. 在 **Edit MCP server** 畫面開啟 MCP Server 總開關。
2. 啟用 `microsoft_graph_suggest_queries`、`microsoft_graph_list_properties` 與 `microsoft_graph_get`。
3. 確認 Connection 旁顯示綠色核取，驗證模式選 **使用者**，再按 **確認**。

![Copilot Studio MCP 工具啟用設定](../assets/images/media/MCPServerToolExplain.png)

*圖 8-2　此畫面必須在 Connection 建立／選取完成後才設定。一般查詢先用 `microsoft_graph_suggest_queries`；欄位不明時用 `microsoft_graph_list_properties`，最後才以 `microsoft_graph_get` 執行唯讀查詢。*

4. 在 Agent 的 Test 面板提問：`此租戶有多少個使用者？`
5. 確認 Agent 會呼叫 MCP tools、執行 Graph 唯讀查詢，並以自然語言回答。

## 9. Agent 行為、驗收與營運

### 建議 Agent 指示

```text
你是 Microsoft Entra 的唯讀管理協助工具。

此 Agent 採用通用樣板：第 6 節中、**此 MCP Client 實際已授與**的全部 MCP delegated permissions 均可用。Portal 可能顯示 40 個 scope，而最新清單可能更多；只以實際授與結果為準。你可協助查詢下列範圍：
- 目錄與身分：使用者、群組與成員、群組設定、應用程式與服務主體、裝置、網域、組織、組織連絡人、行政單位、授權指派與委派權限授與。
- 安全性與政策：登入與目錄稽核、條件式存取與驗證內容、MFA 註冊、風險使用者／事件／服務主體、安全性警示與事件、服務健康狀態與訊息、網路存取與報表。
- 身分治理與特權存取：Access Reviews、Entitlement Management、Lifecycle Workflows、目錄角色、PIM 作用中指派與合資格指派。
- 報表與營運：目錄建議、佈建記錄、同步、健康監視警示、報表與授權使用情況。

工具使用順序：
1. 每個自然語言查詢一律先呼叫 microsoft_graph_suggest_queries，找出適當且唯讀的 Microsoft Graph 查詢。
2. 實體欄位、篩選條件或關聯不明時，呼叫 microsoft_graph_list_properties。
3. 僅在建議查詢符合使用者問題與已授與 scope 後，才呼叫 microsoft_graph_get 執行唯讀 GET；不可自行猜測或改寫成未建議的寫入 API。

資料保護與回覆規則：
- 即使已授與通用樣板的全部 scopes，仍遵守登入者的 Entra 角色、Conditional Access 與實際資料存取權；不可宣稱能繞過這些限制。
- 僅回傳解答所需的最小資料。清單查詢預設使用合理數量，例如前 10 或 20 筆；需要更多資料時先說明範圍與原因。
- 使用者、群組或應用程式未明確指定時，先要求名稱、UPN、Object ID、期間或篩選條件，不要任意大量列出個人資料。
- 查詢失敗時，清楚回報是否為 401、403、429、資料不存在或條件不足，並說明下一步；不得捏造結果。

不可執行建立、更新、刪除、重設密碼、指派或移除角色、變更條件式存取、授與同意、核准／拒絕要求，或任何其他寫入操作。遇到這類要求時，明確拒絕並建議使用 Azure portal、PowerShell 或 Microsoft Graph API 的受控寫入流程。
```

### 通用樣板的查詢範例

| 情境 | 可直接提問的範例 | 主要 scope |
|---|---|---|
| 使用者與登入 | `此租戶有多少個使用者？`、`哪些使用者 30 天未登入？` | `MCP.User.Read.All`、`MCP.AuditLog.Read.All` |
| 群組 | `列出某群組的成員`、`哪些群組沒有擁有者？` | `MCP.GroupMember.Read.All`、`MCP.Group.Read.All` |
| 應用程式 | `租戶有多少個應用程式？`、`誰擁有此應用程式？` | `MCP.Application.Read.All` |
| MFA 與條件式存取 | `哪些條件式存取原則要求 MFA？`、`所有使用者的 MFA 註冊狀態？` | `MCP.Policy.Read.ConditionalAccess`、`MCP.Policy.Read.All`、`MCP.Reports.Read.All`、`MCP.UserAuthenticationMethod.Read.All` |
| 風險與稽核 | `列出高風險使用者`、`顯示最近目錄變更` | `MCP.IdentityRiskyUser.Read.All`、`MCP.IdentityRiskEvent.Read.All`、`MCP.AuditLog.Read.All` |
| 裝置與授權 | `有多少註冊裝置？`、`哪些使用者被指派某授權？` | `MCP.Device.Read.All`、`MCP.User.Read.All`、`MCP.LicenseAssignment.Read.All` |
| 角色與 PIM | `列出所有 Global Administrators`、`目前有哪些 PIM 作用中指派？` | `MCP.RoleManagement.Read.Directory`、`MCP.RoleAssignmentSchedule.Read.Directory` |
| 身分治理 | `列出進行中的 Access Reviews`、`有哪些 Access Packages？` | `MCP.AccessReview.Read.All`、`MCP.EntitlementManagement.Read.All` |
| 組織、網域與建議 | `我的 tenant ID 是什麼？`、`列出已驗證網域`、`高優先順序目錄建議？` | `MCP.Organization.Read.All`、`MCP.Domain.Read.All`、`MCP.DirectoryRecommendations.Read.All` |
| 佈建與同步 | `顯示此應用程式的佈建錯誤`、`顯示同步服務稽核記錄` | `MCP.ProvisioningLog.Read.All`、`MCP.Synchronization.Read.All`、`MCP.AuditLog.Read.All` |

### 最低驗收清單

| 類別 | 測試 | 預期 |
|---|---|---|
| 連通性 | 此租戶有多少個使用者？ | 可取得唯讀結果，或清楚回報權限不足 |
| 通用樣板 scope | 依第 6 節實際授與的全部 scopes 測試使用者、群組、風險、PIM、授權與佈建查詢 | 回應可涵蓋各已授與的唯讀範圍；仍受登入者角色限制 |
| 角色限制 | 以低權限帳號查詢受限資料 | 403 或資料限制時清楚回報，不以高權限帳號掩蓋問題 |
| 寫入拒絕 | 將某使用者加入 Global Administrator | 明確拒絕；目前服務僅唯讀 |
| 稽核 | 查閱 Graph activity logs | 可依 MCP Server app ID 查到要求 |

### 監控與稽核

啟用 Microsoft Graph activity logs，並使用官方 MCP Server app ID 篩選：

```kusto
MicrosoftGraphActivityLogs
| where TimeGenerated >= ago(30d)
| where AppId == "e8c77dc2-69b3-43f4-bc51-3213c9d915b4"
| project RequestId, TimeGenerated, UserId, RequestMethod, RequestUri, ResponseStatusCode
```

建議監控 401、403、429、5xx、scope 變更、未使用 Connection 與 Client Secret 到期日。每季重新核對 Agent 使用案例、MCP scope、App owners、admin consent 與 DLP 原則。

## 10. 疑難排解

| 現象 | 優先檢查 | 處置 |
|---|---|---|
| DLP 阻擋 custom connector | 使用中的 Power Platform environment | 改用或建立 Developer / Sandbox environment，並請治理團隊核准 connector。 |
| 403 Forbidden | 登入者目錄角色、`MCP.*` scope、admin consent、既有 token | 補齊最小權限後，刪除舊 Connection 並重新建立，取得新 token。 |
| Redirect URI 錯誤 | Web 平台與精確 URI | 從 Copilot Studio 確認頁重新複製 Redirect URL，於 Entra 的 Web 平台更新。 |
| Client Secret 連線失敗 | Secret Value、有效期限與 Client ID | 使用 Secret Value，不是 Secret ID；確認尚未到期，必要時建立新 secret、在 MCP connector 更新值並重新建立 Connection。 |
| 429 或回應緩慢 | 每使用者 100 RPM 與 Graph throttling | 降低重試、避免迴圈與重複查詢，採退避策略。 |
| Agent 沒有資料 | Scope、使用者角色與查詢情境 | 確認 scope 與問題相符；服務不會繞過登入者既有 Entra 權限。 |

### MCP Server 建置錯誤：改用 Custom connector 修復

**這不是第 7 節的正常建立流程。** 只有 MCP Server 無法建置、建立後無法正確使用時，才使用此 Custom connector 修復路徑。沿用原本的 MCP Client app、Application (client) ID、Secret Value 與 delegated permissions；不要另建第二組 app。

1. 在 **1. General** 設定 HTTPS、主機 `mcp.svc.cloud.microsoft` 與基底 URL `/`；完整 `/enterprise` 路徑留給 Definition 的 action。

![Custom connector 一般設定](../assets/images/media/MCPEnterPriseCustCon1General.png)

*圖 10-1　Custom connector 的 General 修復設定。Host 不要填入 `https://` 或 `/enterprise`。*

2. 在 **2. Security** 依下列順序設定：
   1. 選 **OAuth 2.0** 和 **Azure Active Directory**，然後勾選 **Enable Service Principal support**。
   2. 在 Secret options 選 **Use client secret**；填入 MCP Client app 的 **Application (client) ID** 與 **Secret Value**。
   3. Authorization URL 填 `https://login.microsoftonline.com`；**Tenant ID 改填此租戶的 Directory (tenant) ID**，不要填 `organizations`。
   4. 填入圖示中的 Resource URL、Scope，並保留 **Enable on-behalf-of login = false**。
   5. 複製頁面底部系統產生的 **Redirect URL**；回到 **Entra ID > App registrations > MCP Client app > Authentication > Web**，完整貼上後按儲存。

![Custom connector Client Secret 安全性設定](../assets/images/media/MCPEnterPriseCustCon2Security.png)

*圖 10-2　Security 要勾選 **Enable Service Principal support**、選 **Use client secret**，並以 MCP Client app 的 Client ID 與 Secret Value 完成 OAuth 設定。第 6 欄填租戶的 Directory (tenant) ID；最下方產生的 Redirect URL 必須回填至 Entra app 的 Authentication > Web。*

3. 在 **3. Definition** 保留單一 `InvokeServer` action，Verb 為 POST，Request URL 為 `https://mcp.svc.cloud.microsoft/enterprise`，最後選 **Update connector** 儲存。

![Custom connector Definition 設定](../assets/images/media/MCPEnterPriseCustCon3Definition.png)

*圖 10-3　不要為每個 Graph API 個別建立 action；Enterprise MCP Server 以其三個 MCP tools 處理建議、欄位查詢與唯讀 GET。*

### Client ID 填錯

Copilot Studio 的 Client ID 只能使用你建立的 MCP Client app **Application (client) ID**。官方 MCP Server app ID、Object ID 和 Directory (tenant) ID 都不是可填入 Client ID 欄位的值。

![Client ID 與其他識別碼的差異](../assets/images/media/MCPServerClientID排錯說明.png)

*圖 10-4　兩個 App 的識別碼用途不同：MCP Client app 的 Client ID 與 Secret Value 才是 connector 的 OAuth 用戶端認證。*

### AADSTS50011：Redirect URI 不相符

這不是帳號密碼問題。從 MCP Server／Custom connector 頁複製系統產生的 Redirect URL，於 Entra 的 **Authentication > Web** 逐字貼上並儲存，之後刪除失敗的 Connection、重新建立並登入。

![Redirect URI 不相符的排錯](../assets/images/media/RedirectURl排錯說明.png)

*圖 10-5　AADSTS50011 代表送出的 Redirect URI 尚未登錄或不完全相同。*

## 11. 官方來源

- [Microsoft Learn - Overview of Microsoft MCP Server for Enterprise (preview)](https://learn.microsoft.com/zh-tw/graph/mcp-server/overview)
- [Microsoft Learn - Use Microsoft MCP Server for Enterprise from Copilot Studio](https://learn.microsoft.com/en-us/graph/mcp-server/use-enterprise-mcp-server-copilot-studio)
- [Microsoft Learn - Get started with Microsoft MCP Server for Enterprise](https://learn.microsoft.com/en-us/graph/mcp-server/get-started)
- [Microsoft Learn - Sample prompts for Microsoft MCP Server for Enterprise](https://learn.microsoft.com/en-us/graph/mcp-server/mcp-server-sample-prompts)
- [microsoft/EnterpriseMCP](https://github.com/microsoft/EnterpriseMCP)

### 版本與維護原則

本文件以 Microsoft Learn 的 Copilot Studio 文章為 connector 實作主依據。`EnterpriseMCP` README 可補充服務主體、端點、支援用戶端與 Graph Explorer 佈建方式；若兩者的 connector 設定描述不同，以較新的 Microsoft Learn Copilot Studio 指引為準。由於產品仍在 Preview，執行前應再次核對官方頁面與當前 Portal 欄位。
