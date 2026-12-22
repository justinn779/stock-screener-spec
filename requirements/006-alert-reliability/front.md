# 006 條件通知漏通知：前端

SA 依已確認的 [spec.md](spec.md) 拆出，交給 Front。API 以 [api.md](../../api.md) v5 的「智慧單」為準。
**010 合併後才開工**，分支 `req/006-alert-reliability` 從那時的 `origin/main` 開。只改條件通知清單的狀態文字，不動版面（005 會整理）。

## 工作項目

- [ ] **FE1**（F7／A7）規則清單每條規則多一行「最後檢查」小字
- [ ] **FE2** 「今日已武裝」改用後端的 `armedToday`
- [ ] **FE3** 元件測試：下表每一種情況、欄位是 `null`、舊格式（沒有 `lastCheck`）

## 最後檢查（FE1）

讀 `SmartOrderRuleDto.lastCheck`，放在現有的「每日上限…今日已發…」那一行下面：

| `lastCheck` | 顯示 |
| --- | --- |
| `null` | 尚未檢查 |
| `result` 是 `MET` 或 `NOT_MET`，有 `price` | 最後檢查 09:31，價格 2160 |
| 同上，沒有 `price`（條件沒用到報價） | 最後檢查 09:31 |
| `stage` 是 `EOD` | 最後檢查 12/21 15:15（收盤判斷） |
| `result` 是 `SKIPPED` | 09:31 未判斷：報價已過期（文字用 `skipReason`），警示色 |

- 時間都顯示台北時間。`checkedAt` 不是今天時加上日期（`12/21 09:31`），避免看起來像今天有檢查。
- 盤中規則在盤中超過 5 分鐘沒有新的檢查時間，代表後端可能沒有在跑。這次**不另外判斷**，看時間即可（A4 的抽查也是看這個時間）。
- 價格的小數位數照自選股的寫法。
- 不能只靠顏色，`未判斷：` 的字要留著。375px 要能換行，不能撐寬清單。

## 今日已武裝（FE2）

現在用瀏覽器的今天和 `armedDate` 比較，美股過了台北 00:00 會顯示錯。改用 `armedToday`；欄位不存在時（後端還沒更新）照舊用 `armedDate` 比較。

## 使用的 API

- `GET /api/smart-order/rules`：新增 `armedToday`、`lastCheck`
- `GET /api/health/wake`：前端不使用

## 假資料

```json
[
  {"id":1,"market":"TW","armedToday":true,"lastCheck":{"checkedAt":"2026-12-23T09:31:05+08:00","stage":"INTRADAY","result":"NOT_MET","price":2160,"quoteTs":"2026-12-23T09:30:58+08:00","skipReason":null}},
  {"id":2,"market":"TW","armedToday":true,"lastCheck":{"checkedAt":"2026-12-23T09:31:05+08:00","stage":"INTRADAY","result":"SKIPPED","price":null,"quoteTs":null,"skipReason":"報價已過期"}},
  {"id":3,"market":"US","armedToday":false,"lastCheck":{"checkedAt":"2026-12-22T15:15:02+08:00","stage":"EOD","result":"NOT_MET","price":null,"quoteTs":null,"skipReason":null}},
  {"id":4,"market":"US","armedToday":false,"lastCheck":null}
]
```

（只列新欄位，其他欄位照現有的 `SmartOrderRuleDto`。）

## 平台需求

網頁的桌面與手機寬度（含 375px）。

## 注意事項

- 保留 `.smart-order-rule-item` 等既有 class；新的一行加 `.smart-order-last-check`，QA 用它檢查。
- 觸發紀錄的 `SKIPPED` 已在 010 處理，不用改。
