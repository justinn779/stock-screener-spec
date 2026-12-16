# 004 回測與策略強化：前端

SA 依已確認的 [spec.md](spec.md) 拆出，交給 Front。API 以 [api.md](../../api.md) v2 的「策略」為準。
分支 `req/004-strategy-tuning`，從 `origin/main`（`cf67380`）開。

## 工作項目

- [ ] **FE1**（F8／A6）「預測紀錄」旁新增「策略」分頁：目前版本、參數、回測數字、實際成功率
- [ ] **FE2**（F8／A6）版本歷史：每個版本的啟用日期與原因、改了什麼、參數、回測與實際數字
- [ ] **FE3**（F3、F5）最近一次調整：新舊比較、四個條件各自是否符合、最後決定
- [ ] **FE4**（F6／A4）退回任一舊版本的按鈕、自動更換開關，含輸入管理憑證與確認步驟
- [ ] **FE5**（F1）「今日訊號」顯示使用的策略版本；不是 v1 時加上分數說明
- [ ] **FE6**（A6）桌面與 375px 寬度都不跑版，整頁不能水平捲動
- [ ] **FE7** 元件測試：數字與 API 一致、`null`、各種決定、憑證錯誤、取消操作、憑證沒有被存下

其餘功能屬於 Back，見 [back.md](back.md)。平台需求的手機寬度由 Front 負責，Telegram 由 Back 負責。

## 畫面與狀態

在 `ScreenerPanel` 的 `TABS` 加第三個分頁，內容放新元件。切換到這個分頁才載入，不要跟著首頁的 30 秒更新。

**數字的標示**

- 回測與實際結果分開兩區，標明「歷史回測」「實際結果」，不要放在同一列比較，兩者算法不同。
- 回測要有：期間、筆數、成功率（旁邊是對照組成功率）、扣除成本後平均報酬（旁邊是對照組）、最大回撤。完整一年和驗證期都要標清楚是哪一種。
- 實際結果沿用預測紀錄的 `Stats` 顯示方式：成功率旁邊不要放對照組；`dailyHitRate` 和 `controlHitRate` 放在一起並附樣本數。
- `notes` 的每一句都要顯示在回測數字附近，其中說明了回測沒有使用基本面與總經。文字不要自己改寫。
- 平均報酬是負數時照實顯示，不要只強調「比舊版好」。
- `null` 顯示「—」，不要顯示 0。

| 情況 | 顯示 |
| --- | --- |
| 載入中、失敗、重試 | 和預測紀錄相同：第一次用骨架方塊，失敗時保留上次內容並提供重新載入 |
| 還沒有回測（`backtest` 是 `null`） | 「尚未回測，每週六自動執行」 |
| 還沒有實際結果 | 「尚無實際結果」 |
| `decision` | `ADOPTED` 已換上新版本；`KEPT_NO_BETTER_CANDIDATE` 沒有更好的候選；`KEPT_CHECK_FAILED` 候選沒有通過驗證；`KEPT_AUTO_UPDATE_OFF` 通過驗證，但自動更換已關閉；`KEPT_CHANGED_DURING_RUN` 執行途中設定有變更，這次不更換；`INSUFFICIENT_DATA` 歷史資料不足 |
| 最近一次執行是 `FAILED`、`INTERRUPTED` | 標示「最近一次調整沒有完成」，保留上一次完成的內容 |
| 啟用原因 | `INITIAL` 初始版本、`AUTO_ADOPT` 自動更換、`AUTO_ROLLBACK` 自動退回、`MANUAL` 手動選擇 |

**會改變設定的操作**

1. 按下退回或開關後，先跳出確認：退回要寫明從哪一版換到哪一版、下一次選股生效、之前的清單不變；關閉自動更換要寫明**自動退回也會停用**。
2. 在確認視窗輸入管理憑證。欄位用 `type="password"`、`autocomplete="current-password"`，讓密碼管理員可以填入。
3. 送出期間停用按鈕。成功後用回應更新畫面，不要先假設成功。
4. 回 401 時顯示「管理憑證不正確」，清掉輸入的內容，畫面維持原本的設定。

憑證只放在元件的記憶體，同一次開啟頁面可以沿用，重新整理就消失。**不能**寫進 `localStorage`、`sessionStorage`、網址、log、錯誤訊息、環境變數（`VITE_…` 會被打包進公開的程式）或測試用的真實值。

**今日訊號**：版本不是 `v1` 時，在分數附近說明「依策略 {版本} 計算，可能和個股評分不同」。`/api/scoring` 與評分面板不變。

## 使用的 API

- `GET /api/strategy`、`GET /api/strategy/tuning-runs`
- `POST /api/strategy/active`、`POST /api/strategy/auto-update`（需要管理憑證）
- `GET /api/screener/signals`（現有的 `strategyVersion`）

`POST /api/strategy/tuning-runs`、`GET /api/strategy/tuning-runs/{id}` 和 `…/trades` 只給排程與 QA 使用，前端不要呼叫。

## 平台需求

網頁的桌面與手機寬度（含 375px）。

## 注意事項

- 比較表在 375px 改成上下排列的卡片，欄位不能少。
- 漲跌顏色用 `useColorConvention()`。「符合／不符合」不要只靠顏色區分。
- 警語使用 API 的 `disclaimer`。
- 不要使用 `.watchlist-row`、`.standard-score-panel`、`.global-search-popover`、`.stock-header-code`、`.error-banner`、`.freshness-note` 這些 class，現有 E2E 用它們找元素。
- 「預測紀錄」的策略版本篩選已經會列出全部版本，不用修改。
- 後端休眠後第一次請求可能要一分鐘以上，載入狀態不能提早變成錯誤。
