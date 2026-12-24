# API 合約 — v6

> **v6（2026-12-24，需求 008）**：`SmartOrderTriggerLogDto` 新增 `ruleName`、`ruleScope`、`ruleMarket`、`ruleCode`（觸發當時的規則快照）。只加欄位。

> **v5（2026-12-22，需求 006）**：智慧單 `SmartOrderRuleDto` 新增 `armedToday`、`lastCheck`；新增 `GET /api/health/wake`。

> **v4（2026-12-21，需求 010）**：「即時報價」改用單一來源的成交價，新增漲跌、狀態等欄位，移除 `confidence`、`sourceCount`、`maxDeviationPct`；智慧單的 `notifyStatus` 新增 `SKIPPED`。**010 比 v3 的 007 先上線。**

> **v3（2026-12-21，需求 007）**：新增「我的策略（My Strategy）」。既有端點全部不變。分三份上線，表格的「份」是哪一份提供。

> **v2（2026-12-16，需求 004）**：新增「策略（Strategy）」。既有端點的路徑、參數和格式都不變，只有篩選清單的 `shortScore`、`dimensions` 在非 v1 版本時改依該版本計算。

> **v1（2026-12-15，需求 003）**：新增「每日訊號篩選（Screener）」；`GET /api/scoring/{code}` 的回應新增 `dataDate`。
> 其他端點的路徑、參數和回應格式都不變。台股三個 `/run` 端點只改資料來源，見「已知的合約現況」。

> v0：這份文件是依現有 controller 程式碼盤點出的「目前實際行為」，不是先設計好的合約。
> 從 v1 開始由 SA 維護：SA 依確認過的 spec 修改並升版號。Front、Back 發現不夠用時開
> `contract-change` Issue，不自己改這份文件。
>
> 盤點依據：`backend/src/main/java/tw/justin/stockwash/**/*Controller.java`
> （2026-12-09，commit `978a0fa`）。回應型別只標 DTO/型別名稱，完整欄位請直接看對應
> 的 `*Dto` 類別或 record 定義，本文件不逐欄位複製，避免跟程式碼不同步。

## 自選股（Symbols）

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/symbols` | query `market`（選填，`TW`/`US`） | `List<TrackedSymbolDto>` |
| POST | `/api/symbols` | body `{code, market, nameZh, nameEn}` | `TrackedSymbolDto` |
| DELETE | `/api/symbols/{market}/{code}` | path | 204 No Content |

## 即時報價（Quotes，v4 修改）

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/quotes` | query `market`（選填） | `Quote[]`，每檔追蹤中的股票都有一筆。立刻回傳現有資料，需要時在背景補抓 |
| GET | `/api/quotes/{symbol}/history` | path `symbol` | `{ ts, price }[]`，最近 50 筆，時間升序，不含 v4 之前的資料 |
| GET | `/api/ingestion/run` | 無 | `Quote[]`。等抓取完成才回傳；10 秒內抓過就直接回傳 |

`Quote`（所有欄位都會出現，沒有值是 `null`；時間點與百分比的格式同「每日訊號篩選」）：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `symbol`、`market`、`nameZh`、`nameEn` | | 和 v3 相同 |
| `price` | number \| null | 一個來源的最近成交價，或最近收盤價。不取平均 |
| `change`、`changePct` | number \| null | 和 `referencePrice` 相比，四捨五入到 4 位 |
| `referencePrice` | number \| null | 比較基準 |
| `referenceType` | string \| null | `EXCHANGE`（交易所當天的基準價，除權息日已調整）、`PREVIOUS_CLOSE`（前一交易日收盤價。美股都是這個；台股代表拿不到基準價） |
| `tradeDate` | date \| null | 價格屬於哪一個交易日（當地日期） |
| `ts` | datetime \| null | 成交時間。只有日線收盤價時是 `null`。v3 以前是後端合併的時間 |
| `fetchedAt` | datetime \| null | 後端最近一次成功抓到這一檔的時間 |
| `source` | string \| null | `FUGLE`、`TWSE_MIS`、`YAHOO`、`ALPACA`、`DAILY_CLOSE` |
| `checkSource`、`deviationPct` | string、number \| null | 用來檢查的來源，以及和它的差異（正數）。沒有可以比較的就是 `null` |
| `status` | string | `OK`；`STALE`（可能過期）；`MISMATCH`（來源差異超過 2%，價格仍是主要來源的）；`CLOSED`（收盤價，日期看 `tradeDate`）；`NO_DATA`（沒有價格） |

## 建議／訊號引擎

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/recommendations` | 無（固定抓 TW 市場自選股） | `List<Recommendation>` |
| GET | `/api/recommendations/{symbol}` | path | `Recommendation`，查無回 404 |
| GET | `/api/signals/run` | 無 | `List<Recommendation>`（觸發訊號引擎重算） |

## 標準化評分（Scoring）

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/scoring/{code}` | path `code`，query `market` | `StandardScoreDto`（短/中/長 horizon 分數與建議） |

v1 新增欄位 `dataDate`（`YYYY-MM-DD` 或 `null`）：這次計算用到的最新日線日期，沒有日線時為 `null`。

## 每日訊號篩選（Screener，v1 新增）

共同規則：

- 日期是台北時間的 `YYYY-MM-DD`；時間點是含時區的 ISO 8601，例如 `2026-12-14T22:15:03+08:00`；盤中時間是 `HH:mm`。
- 百分比欄位（`…Pct`、`…Rate`）的單位是 %，例如 `1.25` 代表 1.25%。沒有值一律是 `null`，不省略欄位。
- `direction`：`LONG`（偏多）、`SHORT`（偏空）。`strategyVersion`：字串，例如 `"v1"`，見「策略」。
- 錯誤回應一律是 `{ "code": string, "message": string }`。參數錯誤回 400 `INVALID_PARAMETER`。`message` 不含內部細節。

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/screener/signals` | query `date`（選填，預設最近一次完成的資料日） | 200 `SignalList` |
| GET | `/api/screener/predictions` | query `direction`、`strategyVersion`（皆選填）、`page`（預設 0）、`size`（預設 30，上限 100） | 200 `PredictionPage` |
| GET | `/api/screener/performance` | query `direction`、`strategyVersion`（皆選填） | 200 `Performance` |
| POST | `/api/screener/runs` | 無 body；**需要憑證** | 202 `Run`（已開始，或同一資料日正在執行）；200 `Run`（不需要再執行） |
| GET | `/api/screener/runs/{id}` | path；**需要憑證** | 200 `Run`；查無回 404 `RUN_NOT_FOUND` |

憑證：`Authorization: Bearer <token>`。沒帶、錯誤，或伺服器沒有設定憑證，都回 401 `UNAUTHORIZED`，而且不會執行任何工作。

### SignalList

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `dataDate` | date \| null | 清單的資料日。從未完成過時為 `null`，兩個清單為空陣列，仍回 200 |
| `completedAt` | datetime \| null | 清單產生時間 |
| `strategyVersion` | string \| null | |
| `scannedCount` | number | 當日有收盤價的普通股檔數（上市＋上櫃），不含存託憑證（91 開頭） |
| `scannedByMarket` | `{ "TWSE": number, "TPEX": number }` | 各市場檔數 |
| `eligibleCount` | number | 當日有成交，且通過成交金額與歷史天數條件的檔數 |
| `long`、`short` | `Signal[]` | 各 0～5 檔，依 `rank` 排序 |
| `lastRun` | `{ status, dataDate, finishedAt }` \| null | 最近一次執行的狀態，用來顯示「資料更新失敗」 |
| `disclaimer` | string | 警語，網頁與推播共用同一句 |

指定 `date` 但當天沒有清單時，回 404 `SIGNALS_NOT_FOUND`。

`Signal`：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `rank` | number | 1～5 |
| `code`、`name` | string | |
| `market` | `"TW"` | 加入自選股時直接傳給 `POST /api/symbols` |
| `exchange` | `"TWSE"` \| `"TPEX"` | 上市或上櫃 |
| `direction` | string | |
| `close` | number | 資料日收盤價 |
| `shortScore`、`midScore` | number | `midScore` 與 `/api/scoring` 同一資料日的 MID 相同。`shortScore` 依清單的策略版本計算，只有 `v1` 保證和 `/api/scoring` 的 SHORT 相同 |
| `dimensions` | `DimensionScore[]` | 短期的四個面向：`dimension`、`score`、`rationale`，格式同 `StandardScoreDto`，技術面依清單的策略版本計算 |
| `expectedMovePct` | number | 預計漲跌幅，永遠是正數，方向看 `direction` |

### PredictionPage

`{ items: Prediction[], page, size, totalItems, totalPages }`，依資料日新到舊、先 `LONG` 後 `SHORT`、再依 `rank` 排序。

`Prediction`：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `dataDate`、`direction`、`rank`、`code`、`name`、`exchange`、`strategyVersion` | | 同 `Signal` |
| `signalClose`、`expectedMovePct` | number | 選出當下存下的值，不會再改變 |
| `status` | string | `PENDING`（尚無結果）、`SUCCESS`（成功）、`FAILED`（失敗）、`MISSED`（未達）、`UNDETERMINED`（無法判定） |
| `undeterminedReason` | string \| null | `NO_TRADE`（停牌或整天沒有成交）、`MINUTE_DATA_MISSING`（缺分鐘資料）、`MINUTE_DATA_MISMATCH`（分鐘資料和交易所日線矛盾） |
| `outcomeDate` | date \| null | 判斷結果的交易日 |
| `open`、`targetPrice`、`stopPrice`、`high`、`low`、`close` | number \| null | 下一個交易日的價格 |
| `targetHitAt`、`stopHitAt` | `HH:mm` \| null | 當天第一次碰到的時間。兩者都可能有值，先後決定結果 |
| `openToClosePct` | number \| null | 開盤到收盤的實際漲跌幅，上漲為正 |

### Performance

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `summary` | `Stats` | 符合篩選條件的累計 |
| `daily` | `{ dataDate, outcomeDate, direction, strategyVersion, stats: Stats }[]` | 每個資料日、每個方向一筆，新到舊，最多 250 筆 |
| `strategyVersions` | string[] | 可供篩選的全部版本，不受篩選條件影響 |
| `disclaimer` | string | |

`Stats`：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `success`、`failed`、`missed`、`undetermined`、`pending` | number | 各種結果的檔數 |
| `successRate` | number \| null | 成功 ÷（成功＋失敗＋未達） |
| `avgDirectionalChangePct` | number \| null | 成功、失敗、未達三種的開盤到收盤漲跌幅平均，依預測方向計算：偏空時下跌為正 |
| `dailyHitRate` | number \| null | 選出的股票用日線算法碰到目標的比例 |
| `controlHitRate` | number \| null | 對照組用同一種日線算法碰到目標的比例 |
| `dailyHitSample`、`controlSample` | number | 上面兩個比例的樣本數 |

`successRate` 用分鐘線並考慮停損，**不能和 `controlHitRate` 比**；能比較的是 `dailyHitRate` 和 `controlHitRate`。

### Run

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `id` | number | |
| `dataDate` | date | 伺服器依台北時間決定，呼叫端不能指定 |
| `status` | string | `RUNNING`；`COMPLETED`（清單已發布）；`NON_TRADING_DAY`；`WAITING_SOURCE`（來源尚未公布，稍後可再觸發）；`EXPIRED`（已過下一個交易日開盤，不再產生清單）；`FAILED` |
| `step` | string | 目前進度，例如 `BACKFILL 37/180`，供排程紀錄用 |
| `failedSource` | string \| null | 尚未公布或失敗的來源代號，例如 `TPEX_INSTITUTIONAL` |
| `notification` | string | `PENDING`、`SENT`、`FAILED`、`SKIPPED`（沒有設定 Bot 或沒有訂閱者） |
| `startedAt`、`finishedAt` | datetime \| null | |

## 策略（Strategy，v2 新增）

日期、百分比、`null`、錯誤格式的規則和「每日訊號篩選」相同。

| Method | Path | 參數 | 憑證 | 回應 |
| --- | --- | --- | --- | --- |
| GET | `/api/strategy` | 無 | 無 | 200 `StrategyOverview` |
| POST | `/api/strategy/active` | body `{ "version": string }` | 管理 | 200 `StrategyOverview`；查無版本回 404 `VERSION_NOT_FOUND` |
| POST | `/api/strategy/auto-update` | body `{ "enabled": boolean }` | 管理 | 200 `StrategyOverview` |
| GET | `/api/strategy/tuning-runs` | query `limit`（預設 12，1～50） | 無 | 200 `TuningRun[]`，新到舊 |
| POST | `/api/strategy/tuning-runs` | 無 body | 觸發 | 202 `TuningRun`（已開始或正在執行）；200（這個資料日已完成，不管目前版本是否改變都不重跑）；409 `SCREENER_PRIORITY`（每日選股時段或正在執行，稍後再試） |
| GET | `/api/strategy/tuning-runs/{id}` | path | 觸發 | 200 `TuningRun`；404 `RUN_NOT_FOUND` |
| GET | `/api/strategy/tuning-runs/{id}/trades` | query `subject`、`dataDate`（選填）、`page`（預設 0）、`size`（預設 200，上限 1000） | 觸發 | 200 `TradePage`；只有最近一次完成的執行有資料，其他回 404 `TRADES_NOT_FOUND` |

憑證一律用 `Authorization: Bearer <token>`。**管理憑證和觸發憑證不同，不能互相代替。** 沒帶、錯誤、用錯種類，或伺服器沒有設定，都回 401 `UNAUTHORIZED`，不做任何變更。

選擇已經啟用的版本、把開關設成目前的值，都回 200 並且不新增紀錄。變更從下一份清單開始生效，不改動已發布的清單。

### StrategyOverview

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `activeVersion` | string | 目前版本 |
| `autoUpdateEnabled` | boolean | 關閉時，自動更換和自動退回都停用 |
| `versions` | `StrategyVersion[]` | 全部版本，新到舊 |
| `disclaimer` | string | 警語 |

`StrategyVersion`：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `version` | string | |
| `basedOn` | string \| null | 從哪一版調整而來，`v1` 為 `null` |
| `changeSummary` | string \| null | 改了什麼，例如「MACD 權重 2 → 3」 |
| `params` | `StrategyParams` | |
| `activations` | `{ activatedAt, deactivatedAt, source, previousVersion }[]` | 啟用紀錄，新到舊；目前啟用中的 `deactivatedAt` 為 `null`。`source`：`INITIAL`、`AUTO_ADOPT`、`AUTO_ROLLBACK`、`MANUAL` |
| `backtest` | `{ runId, dataDate, full: BacktestStats, validation: BacktestStats, notes: string[] }` \| null | 這個版本最近一次的回測。還沒有時為 `null` |
| `live` | `Stats` | 實際結果，等於 `GET /api/screener/performance?strategyVersion=…` 的 `summary` |

`StrategyParams`：`rsiWeight`、`macdWeight`、`ma5Weight`（技術面內的相對權重，0～4 的整數）、`technicalWeight`、`chipWeight`、`entryThreshold`，全部是 number。

### BacktestStats

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `from`、`to` | date | 第一個和最後一個選股日 |
| `lastOutcomeDate` | date | 最後一個選股日的結果日 |
| `signalDays` | number | 選股日數 |
| `trades` | number | 成功＋失敗＋未達 |
| `success`、`failed`、`missed`、`excluded` | number | `excluded` 是下一個交易日沒有成交、不計入的檔數 |
| `successRate` | number \| null | 用日線判斷並考慮停損。和 `Stats.successRate`（分鐘線）算法不同 |
| `avgNetReturnPct` | number \| null | 扣除成本後的單筆平均報酬，可能是負數 |
| `maxDrawdownPct` | number | 最大回撤，正數 |
| `controlSuccessRate`、`controlAvgNetReturnPct` | number \| null | 對照組，規則相同，可以直接比較 |
| `controlSample` | number | 對照組檔數合計 |

### TuningRun

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `id` | number | |
| `dataDate` | date \| null | 使用的最近一個交易日。還沒有任何完整資料時為 `null` |
| `status` | string | `RUNNING`、`COMPLETED`、`INTERRUPTED`（讓給每日選股或服務重啟，可再觸發）、`FAILED` |
| `step` | string | 進度，例如 `BACKFILL 210/430`、`BACKTEST 300/1980` |
| `decision` | string \| null | 完成後才有：`ADOPTED`、`KEPT_NO_BETTER_CANDIDATE`、`KEPT_CHECK_FAILED`、`KEPT_AUTO_UPDATE_OFF`、`KEPT_CHANGED_DURING_RUN`、`INSUFFICIENT_DATA` |
| `adoptedVersion` | string \| null | `ADOPTED` 時的新版本 |
| `candidatesTested` | number | 調整期測試的候選數 |
| `current` | `Evaluation` \| null | 執行開始時的版本 |
| `candidate` | `Evaluation` \| null | 調整期平均報酬最高的候選。沒有任何候選達到最低筆數時為 `null` |
| `checks` | `{ code, passed, candidateValue, referenceValue }[]` | 依序是 `NET_RETURN`、`BEATS_CONTROL`、`DRAWDOWN`、`MIN_TRADES`。沒有進入驗證時為空陣列 |
| `settings` | object | 實際使用的設定：`backtestDays`、`validationDays`、`minTuningTrades`、`minValidationTrades`、`costPct` |
| `notes` | string[] | 回測限制的說明，直接顯示 |
| `message` | string \| null | 失敗或中斷的簡短原因，不含內部細節 |
| `startedAt`、`finishedAt` | datetime \| null | |

`Evaluation`：`{ version: string | null, params, changeSummary: string | null, tuning: BacktestStats, validation: BacktestStats | null, full: BacktestStats | null }`。候選的 `version` 是 `null`，換上後的版本看 `adoptedVersion`。目前版本完成後三種期間都有；候選沒有進入驗證時，`validation` 和 `full` 是 `null`。

### TradePage

`{ items: Trade[], page, size, totalItems, totalPages }`，依 `subject`、`dataDate`、`direction`（先 `LONG`）、`rank` 排序，涵蓋完整的回測期間。

`Trade`：`subject`（`CURRENT`、`CANDIDATE`）、`dataDate`、`direction`、`rank`、`code`、`shortScore`、`midScore`、`expectedMovePct`、`outcomeDate`、`status`（`SUCCESS`、`FAILED`、`MISSED`、`EXCLUDED`）、`open`、`targetPrice`、`stopPrice`、`high`、`low`、`close`、`netReturnPct`。`EXCLUDED` 時價格與報酬為 `null`。

## 我的策略（My Strategy，v3 新增）

使用者自己的策略：試算過去一年，以及取得今天的選股。後端不儲存使用者的策略，也不影響「策略」和每日選股。
日期、百分比、`null`、錯誤格式的規則和「每日訊號篩選」相同。金額單位是新台幣元。Base path：`/api/my-strategy`

| 份 | Method | Path | 參數 | 憑證 | 回應 |
| --- | --- | --- | --- | --- | --- |
| 1 | POST | `/trials` | body `{ principal, strategy: StrategyInput }` | 無 | 200 `Trial`（已有結果）；202 `Trial`（排隊或計算中） |
| 1 | GET | `/trials/{id}` | path | 無 | 200 `Trial`；404 `TRIAL_NOT_FOUND`（不存在或已過期，重新 POST） |
| 1 | GET | `/trials/{id}/trades` | query `page`（預設 0）、`size`（預設 50，上限 500） | 無 | 200 `TrialTradePage`；404 同上 |
| 1 | POST | `/snapshot-runs` | 無 body | 觸發 | 202 `SnapshotRun`（已開始或正在執行）；200（不需要執行）；409 `SCREENER_PRIORITY` |
| 1 | GET | `/snapshot-runs/{id}` | path | 觸發 | 200 `SnapshotRun`；404 `RUN_NOT_FOUND` |
| 2 | GET | `/options` | 無 | 無 | 200 `Options` |
| 3 | POST | `/picks` | body `{ strategy: StrategyInput }` | 無 | 200 `Picks` |
| 3 | GET | `/templates` | 無 | 無 | 200 `TemplateList` |
| 3 | POST | `/templates` | body `{ templates: TemplateInput[] }`，0～5 份，整份取代 | 管理 | 200 `TemplateList` |

錯誤：

| 狀態 | `code` | 說明 |
| --- | --- | --- |
| 400 | `INVALID_PARAMETER` | 多一個欄位 `field`，例如 `strategy.exit.maxHoldingDays`，沒有對應欄位時為 `null`。`message` 說明怎麼改，可以直接顯示 |
| 409 | `SCREENER_PRIORITY` | 每日選股或每週調整執行中，只影響 `POST /trials` 和 `/snapshot-runs` |
| 429 | `RATE_LIMITED`、`TRIAL_BUSY` | 次數過多；排隊已滿。都有 `Retry-After` 標頭（秒） |
| 503 | `DATA_NOT_READY` | 資料還沒補齊，影響 `/trials`、`/picks` |

### StrategyInput

前端存在瀏覽器的也是這個格式。全部欄位必填，沒有值用 `null`。不認得的欄位回 400。

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `score.rsiWeight`、`macdWeight`、`ma5Weight` | integer | 0～4，不能全部是 0 |
| `score.technicalWeight` | number | 0～0.80，間隔 0.05。籌碼面 = 0.80 − 這個值 |
| `score.entryThreshold` | number | 0.05～0.75，間隔 0.05 |
| `direction` | string | `LONG`、`SHORT`、`BOTH` |
| `conditions.logic` | string | `AND`、`OR` |
| `conditions.items` | `{ indicatorKey, operator, value: number }[]` | 0～5 個。`operator`：`GT`、`GTE`、`LT`、`LTE` |
| `exit.takeProfit`、`exit.stopLoss` | `{ mode, value }` \| null | `null` 是關閉。`mode`：`PCT`（停利 0.5～100、停損 0.5～50，%）、`ATR`（近 14 日平均波動的倍數，0.1～10） |
| `exit.maxHoldingDays` | integer | 1～60 個交易日，買進當天是第 1 天 |
| `exit.scoreWeakens` | boolean | 評分轉弱就賣出 |
| `exit.conditionsFail` | boolean | 進場條件不再成立就賣出。沒有條件時必須是 `false` |
| `allocation.mode` | string | `EQUAL`、`SCORE_WEIGHTED`、`FIXED` |
| `allocation.amountPerStock` | integer \| null | 只有 `FIXED` 需要，1,000 以上，不能超過投入金額。其他必須是 `null` |
| `allocation.maxPositions` | integer | 1～20 |
| `picksPerDirection` | integer | 每個方向每天最多選幾檔，1～10，預設 5 |
| `skipLimitLocked` | boolean | 漲跌停鎖死視為無法成交，預設 `true` |

`principal`：integer，10,000～100,000,000。

### Trial

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `id` | string | 相同的策略、金額、資料日會得到相同的編號 |
| `status` | string | `QUEUED`、`RUNNING`、`COMPLETED`、`INTERRUPTED`（讓給每日選股，可重送）、`FAILED` |
| `queueAhead` | number \| null | 前面還有幾個，只有 `QUEUED` 有值 |
| `dataDate` | date | 使用到哪一個交易日的資料 |
| `principal` | number | |
| `strategy` | `StrategyInput` | |
| `result` | `TrialResult` \| null | 只有 `COMPLETED` 有值 |
| `message` | string \| null | 中斷或失敗的簡短原因 |

`TrialResult`：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `from`、`to` | date | 第一個選股日、最後一個計算損益的交易日 |
| `finalValue`、`returnPct` | number | 期末金額、報酬率 |
| `closedTrades`、`openTrades` | number | 已賣出的筆數、期末仍持有的檔數 |
| `successRate`、`avgNetReturnPct` | number \| null | 只計算已賣出的。`successRate` 是扣除成本後賺錢的比例，和 `BacktestStats.successRate` 不同 |
| `maxDrawdownPct`、`maxDrawdownAmount` | number | 從先前最高點下跌最多的百分比與金額，正數。兩者各自取最大值 |
| `exitCounts` | `{ TAKE_PROFIT, STOP_LOSS, MAX_HOLDING, SCORE_WEAK, CONDITION_FAILED, DELISTED }` | 各種賣出原因的筆數 |
| `skipped` | `{ noTrade, limitLocked, noCash }` | 選到但沒有買進的次數 |
| `benchmark` | `{ name, finalValue, returnPct, maxDrawdownPct }` | 同期大盤，含股利 |
| `daily` | `{ date, value, benchmarkValue }[]` | 每日總資產，由舊到新。第一筆是 `from`，等於投入金額 |
| `conclusion` | string | 一句白話結論 |
| `reminders` | `{ code, message }[]` | 解讀提醒，至少一則。`ONE_YEAR_ONLY`（一定有）、`RAW_INDICATORS`（一定有，說明分割或大幅除權後指標會失真）、`NO_TRADES`、`FEW_TRADES`（已賣出少於 30 筆）、`BELOW_MARKET`、`SHORT_SELLING`、`OPEN_POSITIONS` |
| `notes` | string[] | 計算方式的限制 |
| `settings` | object | 實際使用的 `trialDays`、`costPct` |
| `disclaimer` | string | 警語 |

### TrialTradePage

`{ items: TrialTrade[], page, size, totalItems, totalPages }`，依 `dataDate`、`rank`、`direction`（先 `LONG`）排序。包含沒有成交和仍持有的。

`TrialTrade`：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `dataDate`、`direction`、`rank`、`code`、`name`、`shortScore`、`midScore` | | 選出當天的資料 |
| `status` | string | `CLOSED`、`OPEN`、`NO_TRADE`（隔天沒有成交）、`LIMIT_LOCKED`、`NO_CASH` |
| `entryDate`、`entryPrice`、`shares`、`amount` | date、number \| null | 沒有買進時為 `null` |
| `targetPrice`、`stopPrice` | number \| null | 買進時的價格，關閉時為 `null` |
| `exitDate`、`exitPrice`、`exitReason` | \| null | 仍持有時為 `null`。`exitPrice` 是市場上的實際價格 |
| `adjustmentFactor` | number \| null | 持有期間除權息等的累計還原係數，沒有事件是 1 |
| `holdingDays` | number \| null | 賣出日交易日位置 − 買進日位置 + 1；買進當天與賣出當天都算（含開盤賣出、停牌日）。只影響明細與平均持有天數，最長持有天數的觸發另外於每日收盤判斷，設 1 天即買進當天收盤賣出 |
| `netReturnPct`、`profit` | number \| null | 扣除成本、含股利。仍持有的用最後收盤價計算 |

已經持有，或已達最多檔數而沒有買的，不會列出。

### Picks

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `dataDate` | date | |
| `eligibleCount` | number | 符合資格的檔數 |
| `long`、`short` | `Pick[]` | 沒有選的方向是空陣列 |
| `notes` | string[] | 說明為什麼可能和每日選股不同 |
| `disclaimer` | string | |

`Pick`：`rank`、`code`、`name`、`market`（`"TW"`）、`exchange`、`direction`、`close`、`shortScore`、`midScore`、`technicalScore`、`chipScore`、`conditionValues`（`{ indicatorKey, value: number | null }[]`，依條件的順序）。基本面與總經當作 0，所以同一檔的 `shortScore` 可能和 `Signal` 不同。

### Options

`{ defaults: { principal, strategy }, ranges: { field, min, max, step }[], indicators: Indicator[], maxConditions, operators: string[] }`。`ranges.field` 和錯誤回應的 `field` 寫法相同，只有停利停損例外：`ranges` 因單位不同而分開，寫成 `strategy.exit.takeProfit.PCT`、`strategy.exit.takeProfit.ATR`（停損是 `stopLoss`）；400 錯誤回應的 `field` 則是 `strategy.exit.takeProfit.value`、`strategy.exit.stopLoss.value`。
`Indicator`：`{ key, group, label, unit: string | null, description, min: number | null, max: number | null, step }`。`group`：`CHIP`、`SCORE`、`PRICE`、`TECHNICAL`。

### TemplateList

`{ dataDate: date | null, principals: number[], templates: Template[], benchmark, disclaimer }`

- `Template`：`{ id, name, tagline, horizon: "SHORT" | "MID", strategy: StrategyInput, validation: { from, to, summary }, results: { principal, result: TrialResult }[] }`，依匯入的順序。`results` 在還沒算好時是空陣列。
- `benchmark`：`{ name, returnPct, daily: { date, returnPct }[] }` \| null，沒有範本時也提供。
- `TemplateInput`：`Template` 去掉 `results`。`id` 是小寫英數與 `-`，最多 40 字；`name` 最多 20 字；`tagline` 最多 60 字；`strategy.direction` 必須是 `LONG`。

### SnapshotRun

`{ id, dataDate, status, step, message, startedAt, finishedAt }`。`status`：`RUNNING`、`COMPLETED`、`INTERRUPTED`、`FAILED`。

## 技術線圖／歷史價格（Price）

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/price/run` | 無 | `List<PriceHistoryDto>`（觸發台股歷史價抓取） |
| GET | `/api/price/us/run` | 無 | `List<PriceHistoryDto>`（觸發美股歷史價抓取） |
| GET | `/api/price/{code}/history` | path | `List<PriceHistoryDto>` |

## 回測（Backtest）

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/backtest/{code}` | path | `BacktestResultDto`（MA5/MA20 交叉策略） |

## 台股籌碼面（Chip）

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/chip/run` | 無 | `List<ChipMetricDto>`（觸發抓取） |
| GET | `/api/chip/{code}/history` | path | `List<ChipMetricDto>`（最近 30 筆） |
| GET | `/api/chip/market-summary/history` | 無（固定 TW） | `List<MarketChipSummaryDto>`（最近 30 筆） |

## 台股基本面（Fundamental）

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/fundamental/run` | 無 | `List<FundamentalMetricDto>` |
| GET | `/api/fundamental/{code}/history` | path | `List<FundamentalMetricDto>`（最近 30 筆） |

## 總經指標（Macro，台股與美股）

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/macro/run` | 無 | `List<MacroIndicatorDto>`（台股） |
| GET | `/api/macro/history` | 無 | `List<MacroIndicatorDto>`（最近 24 筆） |
| GET | `/api/macro/us/run` | 無 | `List<UsMacroIndicatorDto>` |
| GET | `/api/macro/us/history` | 無 | `List<UsMacroIndicatorDto>`（最近 24 筆） |

## 大盤指數（TAIEX）

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/index/taiex/run` | 無 | `List<IndexPriceHistoryDto>` |
| GET | `/api/index/taiex/history` | 無 | `List<IndexPriceHistoryDto>`（最近 300 筆） |

## 美股籌碼面（SEC Form 4 內部人申報）

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/us-chip/run` | 無 | `List<UsChipMetricDto>` |
| GET | `/api/us-chip/{code}/history` | path | `List<UsChipMetricDto>`（最近 30 筆） |

## 美股基本面（SEC EDGAR XBRL）

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/us-fundamental/run` | 無 | `List<UsFundamentalMetricDto>` |
| GET | `/api/us-fundamental/{code}/history` | path | `List<UsFundamentalMetricDto>`（最近 30 筆） |

## 智慧單（Smart Order）

Base path：`/api/smart-order`

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/catalog` | 無 | `List<IndicatorCatalogEntry>`（約 40 種可用指標目錄） |
| GET | `/rules` | 無 | `List<SmartOrderRuleDto>` |
| POST | `/rules` | body `SaveRuleRequest` | `SmartOrderRuleDto` |
| PUT | `/rules/{id}` | path `id`，body `SaveRuleRequest` | `SmartOrderRuleDto` |
| DELETE | `/rules/{id}` | path | 204 No Content |
| GET | `/triggers` | query `ruleId`（選填） | `List<SmartOrderTriggerLogDto>`（最近 50 筆，或指定 rule 的紀錄） |
| GET | `/telegram/status` | 無 | `TelegramStatusDto`（Bot 是否已設定、是否有訂閱者、訂閱數） |

v5：`SmartOrderRuleDto` 新增兩個欄位，其他不變：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `armedToday` | boolean | 今天（該市場的當地日期，美股是紐約日期）盤中條件會不會檢查 |
| `lastCheck` | object \| null | 最後一次判斷；從來沒判斷過是 `null` |
| `lastCheck.checkedAt` | datetime | 判斷時間 |
| `lastCheck.stage` | string | `EOD`（收盤判斷）、`INTRADAY`（盤中） |
| `lastCheck.result` | string | `MET`（成立）、`NOT_MET`（不成立）、`SKIPPED`（沒有判斷） |
| `lastCheck.price`、`lastCheck.quoteTs` | number、datetime \| null | 判斷用的報價與它的成交時間；條件沒用到報價時是 `null` |
| `lastCheck.skipReason` | string \| null | `SKIPPED` 時的原因，例如「報價已過期」「報價來源不一致」「後端剛啟動，報價更新中」「今天還沒有成交」「沒有報價」 |

v6：`SmartOrderTriggerLogDto` 新增 `ruleName`、`ruleScope`、`ruleMarket`、`ruleCode`，是寫入紀錄當下從規則複製的快照，規則之後改名或刪除也不變；v6 之前的紀錄都是 `null`。

v4：`SmartOrderTriggerLogDto.notifyStatus` 新增 `SKIPPED`，代表報價過期或來源不一致，所以沒有判斷，原因在 `errorMessage`。

`SaveRuleRequest` 欄位：`name`、`scope`、`market`、`code`、`active`、`eodConditions`（隔日條件陣列）、`intradayConditions`（即時條件陣列）、`conditionLogic`（AND/OR）、`maxNotificationsPerDay`。

## 喚醒（v5 新增）

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/health/wake` | 無 | `{ status: "OK", twOpen: boolean, usOpen: boolean }`。立刻回傳；盤中時在背景抓報價並檢查條件，錯過的收盤判斷會補做。後端每 10 分鐘呼叫自己一次，GitHub 排程在開盤前備援，不需要驗證 |

## 已知的合約現況（刻意記錄，供 v1 改善時參考）

- 大部分 `/api/*/run` 端點是「觸發抓取並回傳結果」，語義上更像 POST，但目前全部用 GET 實作（方便瀏覽器直接呼叫測試）。v1 如果要改成語義正確的 POST，屬於破壞性變更，需要走合約變更流程並同步改前端 `api.ts`。
- `/api/recommendations`、`/api/signals/run` 目前寫死只抓 TW 市場，沒有 market 參數；美股目前靠 `/api/scoring/{code}?market=US` 走評分引擎取得建議，沒有走 `Recommendation`/訊號引擎這條路徑。
- 003 起，台股的 `/api/price/run`、`/api/chip/run`、`/api/fundamental/run` 和每日篩選共用同一份「指定日期」的全市場資料。回應仍只包含自選股，格式不變。
- 沒有統一的錯誤回應格式（`/api/screener/*`、`/api/strategy*`、`/api/my-strategy/*` 除外）（大部分端點直接丟例外由 Spring 預設處理，少數用 `ResponseEntity.notFound()`），v1 可以考慮統一成一致的錯誤 DTO。
