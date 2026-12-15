# API 合約 — v1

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

## 即時報價（Quotes）／洗價

| Method | Path | 參數 | 回應 |
| --- | --- | --- | --- |
| GET | `/api/quotes` | query `market`（選填） | `List<QuoteSummaryDto>` |
| GET | `/api/quotes/{symbol}/history` | path `symbol` | `List<QuoteSummaryDto>`（最近 50 筆，時間升序） |
| GET | `/api/ingestion/run` | 無 | `IngestResult`（觸發多來源洗價抓取） |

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
- `direction`：`LONG`（偏多）、`SHORT`（偏空）。`strategyVersion`：字串，003 固定為 `"v1"`。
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
| `shortScore`、`midScore` | number | 與 `/api/scoring` 同一資料日的 SHORT、MID 分數相同 |
| `dimensions` | `DimensionScore[]` | 短期的四個面向：`dimension`、`score`、`rationale`，格式同 `StandardScoreDto` |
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

`SaveRuleRequest` 欄位：`name`、`scope`、`market`、`code`、`active`、`eodConditions`（隔日條件陣列）、`intradayConditions`（即時條件陣列）、`conditionLogic`（AND/OR）、`maxNotificationsPerDay`。

## 已知的合約現況（刻意記錄，供 v1 改善時參考）

- 大部分 `/api/*/run` 端點是「觸發抓取並回傳結果」，語義上更像 POST，但目前全部用 GET 實作（方便瀏覽器直接呼叫測試）。v1 如果要改成語義正確的 POST，屬於破壞性變更，需要走合約變更流程並同步改前端 `api.ts`。
- `/api/recommendations`、`/api/signals/run` 目前寫死只抓 TW 市場，沒有 market 參數；美股目前靠 `/api/scoring/{code}?market=US` 走評分引擎取得建議，沒有走 `Recommendation`/訊號引擎這條路徑。
- 003 起，台股的 `/api/price/run`、`/api/chip/run`、`/api/fundamental/run` 和每日篩選共用同一份「指定日期」的全市場資料。回應仍只包含自選股，格式不變。
- 沒有統一的錯誤回應格式（`/api/screener/*` 除外）（大部分端點直接丟例外由 Spring 預設處理，少數用 `ResponseEntity.notFound()`），v1 可以考慮統一成一致的錯誤 DTO。
