# 002 補齊測試基礎：後端

SA 依已確認的 [spec.md](spec.md) 拆出，交給 Back。API 以 [api.md](../../api.md) v0 為準（本需求不改 API）。

## 工作項目

產品程式碼本次無工作。只有打包：

- [ ] **BE1**（A3～A7 的受測對象）打包含 React 的 jar 給 QA：`package.ps1 -Stage jar -Id 002`，把 SHA-256 回報 PM。

F1／A1 沿用 [stock-backend PR 2](https://github.com/justinn779/stock-backend/pull/2)，沒有新工作。

## 資料需求

無新增。QA 環境每次 `up` 都是全新資料庫，內建 4 檔自選股（來自現有 migration）。

## 使用的 API

無。

## 平台需求

無。桌面版 Chromium 的驗證由 QA 負責。

## 注意事項

- `package.ps1` 使用旁邊的 `stock` checkout 打包，`frontend/` 和整個 `stock-backend` 都不能有未提交的變更。這個 checkout 是多個角色共用的，切分支前先確認沒有別人的變更。
- jar 裡的前端和 `main` 相同（PR 7 的內容不搬到 `req/` 分支）。
- QA 環境排程器是關閉的、沒有外部資料金鑰，評分卡沒有資料是預期情況。
- 本需求沒有 migration。
