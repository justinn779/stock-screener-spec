# 002 補齊測試基礎：前端

SA 依已確認的 [spec.md](spec.md) 拆出，交給 Front。API 以 [api.md](../../api.md) v0 為準（本需求不改 API）。

## 工作項目

本次無工作

## 不屬於 Front 的項目（讓每條需求都有人負責）

| 需求／驗收條件 | 歸屬 | 說明 |
| --- | --- | --- |
| F1／A1 | 無新工作，QA 驗收 | 沿用 [stock-backend PR 2](https://github.com/justinn779/stock-backend/pull/2)，在該 PR 分支上驗 |
| F2／A2 | 無新工作，QA 驗收 | 沿用 [stock PR 7](https://github.com/justinn779/stock/pull/7)（含 `WatchlistPanel`、`SmartOrderPanel` 兩個元件測試），在該 PR 分支上驗 |
| F3／A3～A7 | QA（`tests/e2e/`） | 在 `stock` 的 `req/002-test-baseline` 分支寫 Playwright 測試 |
| A3 的測試環境前提 | Back | 見 [back.md](back.md) 的 BE2 |
| 平台：桌面版 Chromium | QA | E2E 只跑桌面版 Chromium |

## 畫面與狀態

不改畫面。以下是寫 E2E（QA）時要知道的現況：

- 清單是空的時候，自選股區塊顯示「還沒有追蹤任何標的」，另有熱門標的快速加入按鈕和第二個搜尋框。用頂部那個 `aria-label` 為「搜尋代碼或名稱」的搜尋框。
- 評分卡在首次載入後、評分回來前，顯示的是「點選一個標的」，不是骨架方塊。「結束載入」要以分數出現來判斷，不能只看骨架消失。
- 沒有外部資料時，評分 API 仍回 200：卡片顯示分數（`+0.00`、中性），各面向的說明文字是「尚無…資料」。A5 的報告照實際看到的寫。
- 評分第一次就失敗時不會出現錯誤橫幅，卡片只會停在「點選一個標的」。測試要求分數出現，才抓得到這種失敗；另外也要確認沒有錯誤橫幅（`.error-banner`）。
- 搜尋結果若標示「追蹤中」，點下去只會切換選取，不會新增。

## 使用的 API

無新增。流程用到 [api.md](../../api.md) 的自選股、評分等現有端點。

## 平台需求

無（Front 本次無工作）。

## 注意事項

- 分支 `qa/5-e2e-smoke` 的測試可沿用（QA），但它是寫給 mock server 與有資料的情況：分數只接受數字格式，也沒檢查錯誤橫幅。A7 只要求對 `E2E_BASE_URL=http://localhost:18080` 通過且 2 分鐘內跑完。
- PR 7 的分支落後 `main`，GitHub 顯示可合併；A2 依 spec 在 PR 分支上驗即可。
