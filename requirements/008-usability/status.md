# 008 狀態

- **階段**：5 待部署 <!-- 1 檢查 spec／2 SA 拆工作／3 開發／4 測試／5 待部署／已完成／卡住 -->
- **下一步**：QA-2 把 e2e 併進 req/008-usability，PR 23 CI 通過後 PM 部署

## 紀錄

- 2026-12-24 SA 好用度評估（4040f6a）；Josh 選 4 項（今天首頁、白話結論、條件通知範本、手機與小地方），PM 寫 spec 草稿
- 2026-12-24 Josh 確認 spec（審核①）
- 2026-12-24 SA 拆完（d811da4、40b5936），需要少量後端，影響面改勾最後一項
- 2026-12-24 Front 完成前端（req/008-usability 9095630），Josh 看過截圖（evidence/preview）與術語說明，同意繼續；Front 開 PR，等 Back BE1／BE2 後一起打包
- 2026-12-24 Back BE1／BE2 完成（stock-backend PR 18 8e33d62，V22），前端 stock PR 23（9095630）、簡介 PR 24；jar E91424F2EE866C210BFA6F084BE3120BE27E3D06F66F95B718F9E96A5379D44F 交 QA
- 2026-12-24 Back 把 main 779011f 併進 req/008-usability（5937e64，無衝突），重打 jar 24B405E40F18A39AB6A71413D521D0D8CEC04804FAAA304EB32CF94CB9851C9F 交 QA，舊 E91424F2… 作廢
- 2026-12-24 QA 中間結果：V22、A6、A7 實測通過；e2e 第 1 輪 17/20。PM 決定 F4-1 只捲動不收合算通過（以 spec 為準）；退回 Front 第 1 次（1/3）：非範本數值的白話、首頁規則刪光仍顯示今日觸發、註明新規則下一交易日開始檢查
- 2026-12-24 第 2 次測試通過（qa-report 0632952，jar 90162620…743F）。Josh 同意上線並授權 PM 用 Chrome 合併後端 PR 18、前端 PR 23、簡介 PR 24 並部署（限這一次，不備份）
