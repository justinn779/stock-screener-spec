# 002 補齊測試基礎：後端

SA 依已確認的 [spec.md](spec.md) 拆出，交給 Back。API 以 [api.md](../../api.md) v0 為準（本需求不改 API）。

## 工作項目

產品程式碼本次無工作。只有下面兩項：

- [ ] **BE1**（A3～A7 的受測對象）打包含 React 的 jar 給 QA：`package.ps1 -Stage jar -Id 002`，把 SHA-256 回報 PM。
- [ ] **BE2**（F3／A3、A4）讓 `qa-env.ps1 -Action up` 完成後，QA 環境裡**沒有任何追蹤中的標的**。只改 QA 環境的腳本或設定，在 `stock-backend` 的 `req/002-test-baseline` 分支做，走 PR。

F1／A1 沿用 [stock-backend PR 2](https://github.com/justinn779/stock-backend/pull/2)，沒有新工作。

### 為什麼需要 BE2

`V2__tracked_symbol.sql` 會寫入 4 檔預設自選股（2330、2317、AAPL、TSLA），所以全新的資料庫一定有追蹤標的：A3 的「沒有追蹤任何標的」看不到，A4 搜尋 2330 也只會是「追蹤中」、不會新增。

限制：

- **不要改或新增 migration**。預設自選股是產品現況，正式環境的資料不能動。
- 清除要在 migration 跑完（服務就緒）之後；`up` 回報就緒時必須已經清乾淨，清除失敗要讓 `up` 失敗。
- 只能作用在 QA 的 compose 專案（`stock-qa`）。

## 資料需求

無新增。QA 環境每次 `up` 都是全新資料庫。

## 使用的 API

無新增。若用現有 API 清除，是 `GET /api/symbols` 加 `DELETE /api/symbols/{market}/{code}`（見 [api.md](../../api.md)）。

## 平台需求

無。桌面版 Chromium 的驗證由 QA 負責。

## 注意事項

- `qa-env.ps1` 含中文，要保持 UTF-8 with BOM。
- `package.ps1` 使用旁邊的 `stock` checkout 打包，`frontend/` 和整個 `stock-backend` 都不能有未提交的變更。這個 checkout 是多個角色共用的，切分支前先確認沒有別人的變更。
- jar 裡的前端和 `main` 相同（PR 7 的內容不搬到 `req/` 分支）。
- QA 環境排程器是關閉的、沒有外部資料金鑰，評分卡沒有資料是預期情況。
- 本需求沒有 migration。
