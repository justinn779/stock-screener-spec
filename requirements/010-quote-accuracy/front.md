# 010 報價正確性：前端

SA 依已確認的 [spec.md](spec.md) 拆出，交給 Front。API 以 [api.md](../../api.md) v4 的「即時報價」為準。
分支 `req/010-quote-accuracy`，從最新的 `origin/main` 開。**不用等 Back**，先用下面的假資料開發。
只改報價相關的顯示，不動版面、不改名，005 之後會再整理。

## 工作項目

- [ ] **FE1**（F3／A2）更新型別；自選股和個股標題都直接用 API 的 `price`、`change`、`changePct`，刪掉兩邊各自用日線計算的程式
- [ ] **FE2**（F6、F7／A4）顯示報價時間和狀態
- [ ] **FE3**（F6）頁首拿掉「更新於 14:15」，只留「每 30 秒自動更新」
- [ ] **FE4**（F8／A4）智慧單觸發歷史支援 `SKIPPED`
- [ ] **FE5** 元件測試：五種狀態、`null`、兩個地方數字相同、連線中斷

## 畫面與狀態

| `status` | 自選股（小字） | 個股標題 |
| --- | --- | --- |
| `OK` | 報價時間 `10:32` | `報價時間 10:32:05・富果` |
| `STALE` | `過期 10:20` | `報價可能過期・10:20:11`，警示色 |
| `MISMATCH` | `來源不一致` | `來源不一致（差 3.2%）・10:32:05・富果`，警示色 |
| `CLOSED` | `收盤 12/18` | `收盤價・2026-12-18` |
| `NO_DATA` | `無報價` | `目前沒有報價`，價格和漲跌顯示「—」 |

- 時間顯示台北時間，美股也是。`ts` 是 `null` 時改顯示 `tradeDate`。
- 沒有顏色也要看得懂，不能只靠警示色。
- 台股的 `referenceType` 是 `PREVIOUS_CLOSE` 時，在個股標題加「漲跌以昨收計算」。美股本來就是昨收，不用標示。
- 漲跌是 0 或 `null` 時用中性色，不加「+」。現在 0 會顯示成上漲。
- `source` 顯示名稱：`FUGLE` 富果、`TWSE_MIS` 證交所、`YAHOO` Yahoo、`ALPACA` Alpaca、`DAILY_CLOSE` 日線。
- 個股標題不要再退回日線的收盤價，後端已經處理。報價還沒載入時顯示「—」。
- **連線中斷**：超過 5 分鐘沒有成功讀到 `/api/quotes`，把 `OK` 當成 `STALE` 顯示，否則舊價格看起來會像最新的。
- 自選股的小字不能讓列高變得不一致，或和走勢圖重疊；375px 與 1366px 都要看。
- 觸發歷史：`SKIPPED` 顯示「未判斷：」加上 `errorMessage`，用中性色，不要顯示成「通知失敗」。

後端收到讀取後才在背景抓新報價，所以第一次打開可能先看到舊價格，下一次自動更新（30 秒後）才會變新，這是預期行為。

## 使用的 API

- `GET /api/quotes`、`GET /api/quotes/{symbol}/history`：回應改變，走勢圖的備用折線只用到 `ts`、`price`
- `GET /api/ingestion/run`：呼叫方式不變
- `GET /api/smart-order/triggers`：`notifyStatus` 多一個值

## 假資料

涵蓋五種狀態，數字可以直接用在測試：

```json
[
  {"symbol":"2330","market":"TW","nameZh":"台積電","nameEn":null,"price":2195,"change":70,"changePct":3.2941,"referencePrice":2125,"referenceType":"EXCHANGE","tradeDate":"2026-12-21","ts":"2026-12-21T10:32:05+08:00","fetchedAt":"2026-12-21T10:32:20+08:00","source":"FUGLE","checkSource":"TWSE_MIS","deviationPct":0.2278,"status":"OK"},
  {"symbol":"0050","market":"TW","nameZh":"元大台灣50","nameEn":null,"price":93,"change":3,"changePct":3.3333,"referencePrice":90,"referenceType":"PREVIOUS_CLOSE","tradeDate":"2026-12-21","ts":"2026-12-21T10:20:11+08:00","fetchedAt":"2026-12-21T10:20:30+08:00","source":"TWSE_MIS","checkSource":null,"deviationPct":null,"status":"STALE"},
  {"symbol":"6488","market":"TW","nameZh":"環球晶","nameEn":null,"price":569,"change":40,"changePct":7.5614,"referencePrice":529,"referenceType":"EXCHANGE","tradeDate":"2026-12-21","ts":"2026-12-21T10:32:01+08:00","fetchedAt":"2026-12-21T10:32:20+08:00","source":"FUGLE","checkSource":"TWSE_MIS","deviationPct":3.1634,"status":"MISMATCH"},
  {"symbol":"AAPL","market":"US","nameZh":"蘋果","nameEn":"Apple","price":337.76,"change":9.03,"changePct":2.7469,"referencePrice":328.73,"referenceType":"PREVIOUS_CLOSE","tradeDate":"2026-12-18","ts":"2026-12-19T05:00:00+08:00","fetchedAt":"2026-12-21T11:49:00+08:00","source":"YAHOO","checkSource":"ALPACA","deviationPct":0.1,"status":"CLOSED"},
  {"symbol":"9999","market":"TW","nameZh":"測試","nameEn":null,"price":null,"change":null,"changePct":null,"referencePrice":null,"referenceType":null,"tradeDate":null,"ts":null,"fetchedAt":null,"source":null,"checkSource":null,"deviationPct":null,"status":"NO_DATA"}
]
```

## 平台需求

無。

## 注意事項

- 前端和後端分開部署，中間幾分鐘可能遇到舊格式。`status` 不存在時照常顯示價格，漲跌顯示「—」，不能整頁出錯。
- 保留既有的 class 名稱，QA 的測試會用到。
