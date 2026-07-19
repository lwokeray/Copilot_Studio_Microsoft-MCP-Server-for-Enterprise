# Security Policy

## 請勿提交的內容

- Client Secret Value、Access Token、Refresh Token、Cookie 或任何憑證。
- 實際 Tenant ID、Object ID、使用者帳號、電子郵件、Graph 回應資料、Request ID 或 Correlation ID。
- 未遮罩的 Redirect URI（若其中含有可識別租戶或環境的資訊）。

請使用範例值、假帳號與完整遮罩的秘密欄位。

## 回報安全性問題

請勿在公開 Issue 張貼秘密或弱點重現資料。請在 GitHub 上聯絡 repository owner，提供最小且已去識別化的重現步驟；收到回覆前請勿公開揭露。

## 支援範圍

此 repo 是文件與教學素材。Microsoft MCP Server for Enterprise 的產品問題、服務可用性與 Microsoft Graph 權限問題，請依 Microsoft 官方支援管道處理。
