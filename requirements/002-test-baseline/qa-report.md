# 002 補齊測試基礎：測試報告

## 合併後確認（2026-12-15）：通過

三個 PR（stock-backend 2、stock 7、stock 10）合併後，在最新 `main` 上用獨立 clone 重跑。

- 前端 commit：`9789ec9`　後端 commit：`043d7ed`

| 驗收條件 | 結果 | 說明 |
| --- | --- | --- |
| A1 | 通過 | `./mvnw.cmd test`：12 個測試全部通過（`ScoringServiceTest` 5、`QuoteWashingServiceTest` 6、context 載入 1） |
| A2 | 通過 | `npm ci`、`npm run lint`（8 個 warning、沒有 error）、`npm run build`、`npm test`（2 個檔案、4 個案例）全部 exit 0；`pr-check.yml` 執行 `npm test` |
| A3～A7 | 未重跑 | 產品程式碼沒有變，沿用第 1 次測試的結果（見下） |

**E2E 不重跑的依據**（相對第 1 次測試的 `3bfe06f`／`738b85c`）：

- 後端只新增兩個測試檔。
- 前端新增測試檔、`tests/e2e/`、測試用 devDependencies，並改了 `vite.config.ts`（`test` 設定）、`tsconfig.app.json`（型別）、`pr-check.yml`。
- 新舊兩版各自執行 `npm run build` 和 `npm run build:jar`（打包進 jar 用的），產出逐檔比對完全相同。

## 第 1 次測試（2026-12-15）：通過

- jar SHA-256：`CB41C63A2E17257EF36C263EB2890EA5FD9B7EB74D2A1BFC89835E40C5E40DA2`
- 前端 commit：`3bfe06f`　後端 commit：`738b85c`
- E2E：`stock` 分支 `req/002-test-baseline`（`43d9654`），[stock PR 10](https://github.com/justinn779/stock/pull/10)
- A1 測的 commit：`f88e7be`（[stock-backend PR 2](https://github.com/justinn779/stock-backend/pull/2)）
- A2 測的 commit：`e166240`（[stock PR 7](https://github.com/justinn779/stock/pull/7)）

| 驗收條件 | 結果 | 說明 |
| --- | --- | --- |
| A1 | 通過 | PR 2 分支的獨立 clone 執行 `./mvnw.cmd test`（JDK 17）：12 個測試全部通過。`ScoringServiceTest` 5 個（邊界：資料全空、只有一根 K 棒）；`QuoteWashingServiceTest` 6 個（邊界：單一來源、報價全部過期、價格為 null） |
| A2 | 通過 | PR 7 分支的獨立 clone 依序 `npm ci`、`npm run lint`、`npm run build`、`npm test`，全部 exit 0（lint 有 warning、沒有 error）；`WatchlistPanel`、`SmartOrderPanel` 各 2 個案例，共 4 個通過；`pr-check.yml` 有 `npm test`，PR 7 的 CI 為通過 |
| A3 | 通過 | 全新環境開首頁，標題「台美股儀表板」，清單剛好 4 檔：2330、2317、AAPL、TSLA |
| A4 | 通過 | 搜尋 2454 並點選聯發科，清單變 5 檔，原 4 檔都在 |
| A5 | 通過 | `GET /api/scoring/2454?market=TW` 回 200；標頭與清單選取項目為 2454，評分卡內容與回應一致，沒有 skeleton、`.error-banner`、`.freshness-note`。**實際顯示：分數 `+0.00`（中性），四個面向都是「尚無…資料」**（日線價格、籌碼面、基本面、總經指標）。點選後約 1.3 秒完成。截圖 [a5-score-card.png](evidence/a5-score-card.png) |
| A6 | 通過 | A3～A5 過程中 console error 與 pageerror 皆為 0 |
| A7 | 通過 | `E2E_BASE_URL=http://localhost:18080 npx playwright test`：1 passed，Playwright 回報 10.9 秒。在兩次全新環境上各跑一次，都通過 |
| 既有功能 | 通過（抽查） | 切換到 AAPL、短／中／長期分頁、「計算方式」、台股／美股篩選、移除 2454、搜尋顯示「追蹤中」、按「更新」後評分更新（AAPL 短期 `-0.78`），沒有錯誤橫幅。智慧單新增規則與回測內容未測（本需求沒有改產品程式碼） |
| console／後端 log | 通過 | 抽查過程 console error 0、沒有 HTTP 400 以上的回應。後端 log 沒有 ERROR 或 Exception；有 WARN：未設定 `FUGLE_API_KEY`、`ALPACA_API_KEY_ID`、T86 當日尚無資料，屬測試環境沒有金鑰或外部資料 |

### 備註（不影響通過）

- A1、A2 依 spec 在 PR 分支上驗。兩個 PR 合併到最新 `main` 之後的結果沒有測，PR 7 的分支落後 `main`。
- 「`npm test` 失敗就不能合併」要靠 GitHub 分支保護設定，不在本次驗收條件內，沒有驗。
- E2E 會把 2454 寫進資料庫，重跑前要重新 `qa-env.ps1 -Action up`（已寫在 `tests/e2e/README.md`）。
