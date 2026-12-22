# 005 前端頁面整理：後端

SA 依已確認的 [spec.md](spec.md) 拆出，交給 Back。只改顯示文字，[api.md](../../api.md) 的路徑、欄位和格式都不變。
**等 PM 派工後才開工**，分支 `req/005-ui-cleanup` 從 010 合併後的 `origin/main` 開。名稱以 [front.md](front.md) 的改名對照表為準。

## 工作項目

- [ ] **BE1**（F3／A2）改 Telegram 推播文字：

| 檔案 | 現在 | 改成 |
| --- | --- | --- |
| `ScreenerNotifier` | 【今日訊號】 | 【今日清單】 |
| `ScreenerNotifier` | 分數 | 評分 |
| `ScreenerNotifier` | 預計 +1.23% | 目標幅度 +1.23%（正負號照舊） |
| `StrategyTexts.adopted` | 成功率： | 回測成功率：（`對照組成功率` 不變） |
| `StrategyTexts.adopted` | 可以在網頁的「策略」分頁退回 | 可以在網頁的「每日選股 → 選股策略」退回 |
| `SmartOrderSchedulerService.buildMessage` | [智慧單] | [條件通知] |
| `SmartOrderSchedulerService.buildMessage` | 階段：隔日／即時 | 階段：盤後條件／盤中條件 |
| `TelegramNotifierService` | 之後智慧單條件成立時會從這裡通知你 | 之後條件通知的條件成立時會從這裡通知你 |

- [ ] **BE5**（F8／A7）`ScreenerNotifier` 的每日清單推播，在【今日清單】那一行的下一行加上固定文字「過去一年回測為虧損，僅供觀察」，放在掃描檔數之前。不加 API，也不依回測結果切換
  - 縮短理由時不能把這一行刪掉
  - 「來源更新失敗」等既有的 `warning` 照舊放在最後，兩者不要合併
- [ ] **BE2**（F3／A2）改網頁直接顯示的後端文字：
  - `IndicatorKey` 的 12 個「綜合評分：…」改成「本檔評分：…」。列舉名稱（例如 `SCORE_TECHNICAL_SHORT`）不能改，已存的規則用它對應
  - `CandidateGenerator` 的「進榜門檻」改成「入選最低分數」
- [ ] **BE3**（F3／A2）已經存進資料庫的「進榜門檻」在讀取時換成新名稱。位置是 `strategy_version.change_summary` 和調整紀錄的 `candidate_change`，分別由 `StrategyStore`、`TuningRunStore` 讀出。在這兩處替換，網頁和 Telegram 就會一起生效，不需要 migration
- [ ] **BE4**（A2）更新和新增測試：
  - `ScreenerNotifierTest`：推播全文，含成績警示；最長的情況下警示仍在
  - `TuningRulesTest`：5 處「進榜門檻」
  - 新增：舊的 `change_summary`、`candidate_change` 讀出來是新名稱
  - 新增：條件通知訊息的標題與兩種階段名稱。目前沒有這部分的測試

`[智慧單]` 和「階段：隔日／即時」兩列，006 會先改（見 [006 back.md](../006-alert-reliability/back.md) BE6），005 開工時確認已經是新名稱即可。

以上以 `origin/req/004-strategy-tuning` 搜尋得到。開工時請用舊名稱再搜尋一次 `src/main` 和 `src/test`，004 之後的修正可能有新增。

## 不用改的

- 【前次預測結果】【選股策略更換】【選股策略退回】、回測的 `notes`：沒有用到舊名稱。
- log、註解、類別名稱、資料表名稱、API 路徑（`smart-order` 等）：使用者看不到。
- 條件通知漏檢查或重複通知：另開需求，這次不要順手修改判斷邏輯。

## 資料需求

無。成績警示是固定文字。不加 migration，也不改寫既有資料。

## 使用的 API

沒有新增或修改。`IndicatorCatalog` 的 `label` 和 `changeSummary` 只有內容文字改變。

## 平台需求

Telegram 文字。

## 注意事項

- 選股推播會依長度縮短理由。新名稱比較長，確認最多 10 檔時仍在 Telegram 的長度上限內。
- 除了文字，選股、評分、回測和通知判斷的結果都不能改變。

## 人力安排建議（給 PM）

**建議維持 Front、Back 兩個角色，但 Back 只派工一次**：Front 完成後，Back 一次做完改文字、跑測試和包 jar。

- 改由一個角色全做，省不了多少：不論誰改文字，都還是要啟動 Back 來包 jar 和打包部署檔。
- 後端約 7 個程式檔，都是文字或簡單替換。跨角色修改還要另外放寬「只改自己 repo」的規則，不划算。
- 兩邊沒有先後相依。想縮短時間也可以同時做，代價是 Back 要派工兩次。
