# 003 每日全市場訊號篩選：退回修正

## 第 1 次退回（2026-12-16，jar 1AB8D9E3884E）

### 1-1 → Back：讀取來源回應途中斷線時拋出 NullPointerException，沒有重試就整個失敗

- **驗收條件**：A1（F1 第一次啟用時自動補齊歷史）
- **重現步驟**：
  1. 一般 QA 環境、空資料庫、連真實來源，觸發一次並等補歷史。
  2. 櫃買中心的回應在讀取途中變慢或中斷（本次在 23:40:16，補到第 67／180 天）。3 次執行遇到 1 次，不是每次都發生。
- **預期**：視為來源失敗，和其他連線錯誤一樣重試；重試仍失敗時 `failedSource` 記下來源。
- **實際**：沒有重試，執行直接 `FAILED`，`failedSource` 是 `null`，後端 log 出現 ERROR。GitHub 排程的錯誤訊息會顯示「來源：無」。
- **證據**：
  - `screener_run` 編號 2：`step = BACKFILL 67/180`、`error_detail = java.lang.NullPointerException: Inflater has been closed`
  - 呼叫順序：`GZIPInputStream.read` ← `JdkClientHttpResponse.close` ← `MarketHttpClient.request`（72 行）← `MarketHttpClient.tpex`
  - `MarketHttpClient.get()` 只攔 `RestClientException`，所以這個例外跳過了重試
- **推測（未證實）**：距離上一次完成約 17 秒，接近 15 秒的讀取逾時，可能是逾時關閉連線時，壓縮串流也已經關閉。

### 1-2 → Back：四碼的存託憑證（TDR）被當成普通股

- **驗收條件**：A1（F1 的範圍是普通股）
- **重現步驟**：
  1. 2026-12-15 的資料完成後，查 `price_history` 裡的 9103、9105、9110、9136。
- **預期**：不列入掃描。`back.md` 和 `TwCodes.isCommonStock` 的說明都寫要排除 TDR。
- **實際**：「TDR 是六位數」的前提不成立。證交所當天有 4 檔四碼 TDR：9103 美德醫療-DR、9105 泰金寶-DR、9110 越南控-DR、9136 巨騰-DR，全部算進上市 1,080 檔（排除後是 1,076 檔）。其中 9105 通過成交金額與歷史天數條件，**有機會入選**；當天分數 -0.45，沒有入選。
- **證據**：證交所 `MI_INDEX`（2026-12-15，`ALLBUT0999`）的證券名稱；`price_history` 有這 4 檔當天的收盤價。
- **配合事項**：QA 的固定測試資料用了 9105 當一般股票，QA 會在重測前改掉。`back.md` 第 40 行的說明也要由 SA 更正。
