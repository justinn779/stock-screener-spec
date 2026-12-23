# 005 前端頁面整理：進度

<!-- PM 寫。每次換階段、退回、換模型都更新；斷線後從這裡接續。 -->

- **階段**：已上線
- **下一步**：無（結案）
- **退回次數**：0／3
- **分支**：`req/005-ui-cleanup`（從含 010、006 的 main 開）
- **PR**：前端 https://github.com/justinn779/stock/pull/18 、後端 https://github.com/justinn779/stock-backend/pull/8
- **目前的 jar SHA-256**：5B5C250CB023D64D8284D0BFB2E59122143EF4BD6C092658BEE179C75E6513FA（前端 9e6fd2f、後端 c3b0e4c）
- **部署檔**：無

## 模型

| 日期 | 角色 | 模型 | 理由 |
| --- | --- | --- | --- |
| 2026-12-21 | SA | opus | 要重新設計資訊架構，並維持 003、004 的顯示規則 |
| 2026-12-22 | Front | sonnet | 照 front.md 重排畫面；團隊設定 v3 第一份，Front 開新對話並讀專案簡介 |

## 紀錄

- 2026-12-21 SA 定稿（a712468）。PM 決定：(1)「今日已武裝」改成「盤後條件已成立」，原本的「今日盤中監看中」會和實際行為不符；(2) 資料庫裡的「進榜門檻」在讀取時換成新名稱，不加 migration；(3) Telegram 直接顯示條件代碼的問題，和智慧單漏檢查一起另外處理
- 2026-12-21 Josh 同意 spec：三個主分頁、理由點開才看、「智慧單」連同 Telegram 改名為「條件通知」。PM 另外加入平板寬度左右捲動的修正（QA 在 004 驗收時發現，003 就有）
- 2026-12-22 派 Front 開工（團隊設定 v3 第一份需求：清空 Front 對話、先讀 docs/frontend-brief.md）
- 2026-12-22 Josh 看過畫面同意。Front、Back 完成，Back 打包後直接交給 QA（v3 直接交接）
- 2026-12-22 16:50 收工：QA 到目前沒發現產品問題（A1～A5、A7、003 回歸通過，004 回歸 11/12，失敗 1 案是測試沒先切分頁，已改未重跑）。evidence/preview/ 的截圖是 Front 產生、尚未 commit
- 2026-12-23 QA 第 1 次通過（qa-report 17dfd2f），Josh 同意上線，授權 PM 用 Chrome 部署
- 2026-12-23 12:24 已上線：stock-backend PR 8（493c8f9）、stock PR 18（e7f3428）合併；Render Live；前端 workflow 51245369728 成功。線上檢查：三個主分頁、每日選股子分頁與成績警示正常，wake／quotes／screener／smart-order API 都 200
