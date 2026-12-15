# 002 補齊測試基礎：進度

<!-- PM 寫。每次換階段、退回、換模型都更新；斷線後從這裡接續。 -->

- **階段**：已完成
- **下一步**：無。產品功能沒有改變，這次沒有部署，隨下一份需求一起上線
- **退回次數**：0／3
- **分支**：`req/002-test-baseline`
- **PR**：E2E [stock 10](https://github.com/justinn779/stock/pull/10)、後端 無（另有等 Josh 合併的舊 PR：[stock 7](https://github.com/justinn779/stock/pull/7)、[stock-backend 2](https://github.com/justinn779/stock-backend/pull/2)）
- **目前的 jar SHA-256**：`CB41C63A2E17257EF36C263EB2890EA5FD9B7EB74D2A1BFC89835E40C5E40DA2`（前端 3bfe06f、後端 738b85c）
- **部署檔**：`stock-backend/release/stock-002-738b85c.zip`（migration 0 個）

## 團隊視窗

| 角色 | session id |
| --- | --- |
| PM | `local_1749478e-37f4-49f8-8312-9f1d3e1e9740` |
| SA | `local_6f2b2328-bf72-4e65-b757-9f6efb546423` |
| Front | `local_c87c2014-b34e-4ca9-a03b-a91639dbab83` |
| Back | `local_2808a55e-581e-46b3-a780-692cbb1f8ce9` |
| QA | `local_09d569a7-6f2e-471e-b5f4-deadd24950c4` |

## 模型

| 日期 | 角色 | 模型 | 理由 |
| --- | --- | --- | --- |
| 2026-12-15 | SA、Front、Back、QA | sonnet | 一般的測試與拆工作，沒有 API 或資料表改動 |

## 紀錄

- 2026-12-15 Josh 同意 PM 的建議並授權 PM 決定其餘事項，spec 改寫成新格式並確認，派工給 SA
- 2026-12-15 SA 拆完（842207f），發現全新資料庫內建 4 檔自選股，A3、A4 做不到。PM 決定改用 2454 測試，不改 `qa-env.ps1`（不採用 BE2），因為那會影響之後所有需求的 QA 環境
- 2026-12-15 Front 本次無工作；派 Back 打包
- 2026-12-15 SA 更新文件（bea264b），Back 打包完成，派 QA
- 2026-12-15 QA 第 1 次測試通過（報告 510bf94）。PM 試算合併：stock PR 7、10 與 stock-backend PR 2 都沒有衝突，但合併後的測試沒有跑過。派 Back 打包部署檔
- 2026-12-15 Back 打包部署檔完成，等 Josh 審核②
- 2026-12-15 Josh 合併三個 PR（stock main 9789ec9、stock-backend main 043d7ed），派 QA 做合併後確認
- 2026-12-15 QA 合併後確認通過（65fc8bf），結案
- 2026-12-15 001 拆分 repo 只剩「GitHub Pages 部署」未驗證，等 Josh 下次打標籤部署時確認
