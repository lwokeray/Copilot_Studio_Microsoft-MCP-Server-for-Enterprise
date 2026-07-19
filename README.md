# Copilot Studio × Microsoft MCP Server for Enterprise

以 **Client Secret** 將 Copilot Studio Agent 連線到 Microsoft MCP Server for Enterprise 的公開操作指南、Agent 指示、開場提示詞與原始教學截圖。

> [!IMPORTANT]
> Microsoft MCP Server for Enterprise 目前為 Public Preview。本 repo 提供設定指南與素材，不包含 Microsoft MCP Server 的原始碼，也不會提供可公開使用的 Client Secret、Tenant ID 或個人資料。

## 你可以在這裡找到什麼

- 模組化 Client Secret 連線流程：Entra app、delegated permissions、MCP connector、Web Redirect URI、Connection 與 tools。
- 完整 Agent 指示，以及依 Microsoft 官方 sample prompts 優化的使用者開場提示詞。
- 14 張逐步註記的原始操作畫面，所有圖片均由文件直接引用。
- Client ID 與 AADSTS50011 Redirect URI 的排錯說明。
- Microsoft MCP Server for Enterprise 的唯讀能力、MCP tools 與限制。

## 快速開始

1. 開啟 [文件導覽](docs/README.md)。
2. 依序建立 MCP Server 服務主體與單一租戶 MCP Client app。
3. 依通用樣板選取 MCP Client app 實際顯示且已啟用的全部 `MCP.*` delegated permissions，並完成管理員同意。
4. 用 Client Secret 設定 Copilot Studio MCP connector；把系統產生的 Redirect URL 登錄到 Entra 的 **Web** 平台。
5. 建立或選取綠色核取的 Connection，最後啟用三個 MCP tools 並測試。

## Repository 結構

```text
.
├── README.md                       # 公開 repo 入口與快速開始
├── LICENSE                         # MIT License
├── CONTRIBUTING.md                 # 文件與圖片貢獻規則
├── SECURITY.md                     # 安全揭露與去識別規範
├── docs/
│   ├── README.md                   # 文件導覽
│   ├── setup/                      # Entra App、權限與 Copilot Studio 連線
│   ├── agent/                      # Agent 指示與使用者開場提示詞
│   └── troubleshooting/            # 修復與錯誤排解
├── assets/
│   └── images/media/               # 手冊使用的 14 張註記截圖
└── .github/
    └── ISSUE_TEMPLATE/             # 公開回報範本
```

## 安全與公開前檢查

- 絕不提交 Client Secret **Value**、存取權杖、Tenant 資料、Redirect URL 中的租戶識別值、使用者名稱、電子郵件或 Graph 回應資料。
- 截圖中的 ID、帳號與 URI 必須去識別化；Secret 欄位只能顯示遮罩。
- 服務只支援唯讀 Graph 查詢；通用樣板授與 Portal 中實際可用的全部 `MCP.*` delegated permissions。
- 若遇到 AADSTS50011，請依手冊以系統產生的完整 Redirect URL 覆蓋 Entra Web Redirect URI，再建立新的 Connection。

完整規範請見 [SECURITY.md](SECURITY.md)。

## 官方來源

- [Microsoft MCP Server for Enterprise overview](https://learn.microsoft.com/zh-tw/graph/mcp-server/overview)
- [Use Microsoft MCP Server for Enterprise from Copilot Studio](https://learn.microsoft.com/en-us/graph/mcp-server/use-enterprise-mcp-server-copilot-studio)
- [microsoft/EnterpriseMCP](https://github.com/microsoft/EnterpriseMCP)

## 貢獻

歡迎改善文件、截圖註記、可重現步驟與排錯內容。提交前請遵守 [CONTRIBUTING.md](CONTRIBUTING.md) 的去識別與驗證規則。
