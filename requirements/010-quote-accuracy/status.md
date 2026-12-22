# 010 進度

- **階段**：已上線（2026-12-22）
- **下一步**：A6 上線後抽查（台股 12/22 盤中由 QA 跑；美股待台北 22:30 後，時間待定）
- **PR**：前端 justinn779/stock#14、後端 justinn779/stock-backend#6
- **目前的 jar SHA-256**：`60661D4733F353CB705BFCC060B8A8371DDB4652108B6144BFCA87D67BEDF929`（前端 10cd53c、後端 f0ba816）
- **分支**：`req/010-quote-accuracy`

## 紀錄

- 2026-12-22 10:50 QA 第 1 次測試通過（jar `C164CAD6…`，後端 e8170f0）。A1～A5 共 9 項、A7 回歸（003 共 10/10、004 共 6/6、002 共 1/1）都通過；A6 上線後抽查。報告 qa-report.md。中途換 jar 的那一輪作廢，結果全部來自新 jar
- 2026-12-21 16:15 Back 完成並打包，136 項測試與 CI 通過。今天離關機太近，不派 QA，避免測到一半中斷
- 2026-12-21 QA 測試備好（10cd53c），需要 jar 支援 STOCKWASH_FIXED_NOW_TICKS。15 點左右額度用完，16:00 恢復。美股盤中的 A6 只能上線後在台北 22:30 後抽查，待 Josh 決定
- 2026-12-21 Front 完成（stock PR 14，09a2718，CI 通過）。Back 開發中；富果和 Alpaca 的欄位要用金鑰確認，由 Josh 執行 Back 的檢查腳本，不擋開發
- 2026-12-21 14:35 Josh 確認 spec。順序改為：010 報價 → 006 智慧單漏通知 → 團隊設定 v3 → 005 → 007-1
- 2026-12-21 Back 查完（research.md），採方案 B。PM 決定：過期 5 分鐘、差異 2%、補抓 60 秒；除權息日用交易所參考價，和券商畫面一致（Back 原建議用昨收）
- 2026-12-21 Josh 同意先修報價，005 和團隊設定 v3 往後延。派 Back 查原因（只查，不改程式）
- 2026-12-22 QA 第 1 次驗收通過（jar C164CAD6…，後端 e8170f0、前端 f13180f 含測試修正）。後端 CI 一次因下載 Maven 失敗，重跑通過。Josh 同意由 PM 用 Chrome 部署、不備份；並請 PM 補自選股供 A6
- 2026-12-22 10:50 PM 用 Chrome 部署：合併 stock-backend PR 6（abc9308）、stock PR 14（略過審核要求）、Render 部署 Live、前端 workflow 成功。線上 /api/quotes 回傳 source、status、referenceType 等新欄位，/api/strategy、/api/screener/signals 200。自選股補到台股 5 檔、美股 5 檔。觀察：網頁新增股票後短時間仍顯示昨天的報價（標示過期），重新整理後正確，請 QA 確認
