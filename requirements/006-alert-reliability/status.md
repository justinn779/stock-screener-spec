# 006 條件通知漏通知：進度

<!-- PM 寫。每次換階段、退回、換模型都更新；斷線後從這裡接續。 -->

- **階段**：已上線（2026-12-22）
- **下一步**：A4 上線後抽查（線上目前沒有條件規則，要 Josh 建一條才看得到最後檢查時間）；一週後看 Render 使用時數
- **退回次數**：0／3
- **分支**：`req/006-alert-reliability`（尚未建立，010 合併後從 main 開）
- **PR**：前端 https://github.com/justinn779/stock/pull/15 、後端 https://github.com/justinn779/stock-backend/pull/7
- **目前的 jar SHA-256**：9FD27146080C25F76DF7B3909918C702172CE245945C4BC18F0FF6F0FF918F1D（後端 3de17d3、前端 e92a426）
- **部署檔**：無

## 模型

| 日期 | 角色 | 模型 | 理由 |
| --- | --- | --- | --- |

## 紀錄

- 2026-12-22 14:00 QA 第 1 次測試通過（jar `9FD27146…`）。A1～A3、A5～A7、PM 追加項目（新增後立刻抓、新規則下一次喚醒判斷、GitHub 喚醒排程）都通過；A8：003、004、002 通過，010 有 3 項依 006 的新行為更新測試寫法。A4 上線後抽查。報告 qa-report.md
- 2026-12-22 PM 寫 spec 草稿，原因整理自 2026-12-21 的調查。程式開發等 010 合併後開始，避免和 010 改的報價、通知程式衝突
- 2026-12-22 Josh 確認 spec（照草稿）；F4 保持清醒的方式 Josh 想先看 Render 以外的方案
- 2026-12-22 F4 決定：後端每 10 分鐘自己呼叫自己（24 小時，Render 免費 750 小時剛好夠一個服務），GitHub 排程開盤前備援。Vercel、Oracle、外部喚醒服務都不採用；上線後仍常漏通知再考慮 Render Starter（約 US$7／月，付費前要再問 Josh）
- 2026-12-22 SA 拆完（52985d3、39a2fb7，api.md v5）。PM 同意新增休市日資料表（V19），超出 spec「只加欄位」的寫法，但不改既有資料，是修正週一、休市日判斷所必需
- 2026-12-22 Front、Back 完成並打包，派 QA。PM 追加：新增自選股／規則時立刻抓那一檔（010 的 90 秒延遲）、喚醒 workflow 沒設網址時用預設網址
- 2026-12-22 Back 在 006 分支加了後端專案簡介（ce57914，只有文件）。待辦：美股休市日每年要手動新增 migration，每年 12 月提醒一次（下次 2027-12）
- 2026-12-22 QA 第 1 次驗收通過（6ce56e1）。Josh 同意 PM 用 Chrome 部署 006（stock-backend PR 7、stock PR 15）與團隊設定 v3（stock PR 17），不備份
- 2026-12-22 14:05 PM 用 Chrome 部署：合併 stock-backend PR 7、stock PR 15、stock PR 17（團隊設定 v3），Render 部署、前端 workflow 成功。/api/health/wake 200（0.5 秒），/api/quotes、/api/screener/signals、/api/strategy、/api/smart-order/rules 200。線上規則清單為空
- 2026-12-23 發現並修正重複通知競態：喚醒和排程同時進來時，盤中檢查可能排兩次、多發一則 Telegram（機率低）。stock-backend PR 12（req/006-dup-alert-fix，1273289），含 8 執行緒×300 輪重現測試。計畫：005 上線後，以 main＋此修正打包，QA 跑 006 回歸後上線（要再取得 Josh 同意）
- 2026-12-23 13:28 重複通知修正已上線：QA 通過（a698126，jar 10FD351B…），Josh 同意，PM 用 Chrome 合併 stock-backend PR 13（d287183）、Render Live；wake／quotes／screener／smart-order API 都 200。PR 12 已關閉
- 2026-12-24 08:50 正式環境 12/24 06:30 後停機：美股日資料（22:30Z 開始、沒有完成）在唯一的排程執行緒上同步執行，擋住自我喚醒，15 分鐘後被 Render 休眠（log 證據：最後一次喚醒 22:21Z，07:59 才冷啟動；沒有 OOM）。PM 決定以 Fix 處理：fix/keepalive-snapshot（喚醒改獨立執行緒＋007 補快照 workflow 少一行），目標今天驗完並部署
- 2026-12-24 09:26 fix-keepalive QA 通過（3a7481b，jar E9ADE466…6EDB）。依 Josh 授權，PM 合併後端 PR 15（eba14e0）、PR 14（edc4c01），Render 部署 edc4c01 上線；log 確認新版喚醒已啟用（獨立 keep-alive 執行緒）。待確認：12/25 06:30 美股日資料期間喚醒照常、美股日資料有完成
