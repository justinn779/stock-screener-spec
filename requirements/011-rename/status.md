# 011 改名：選股儀表板

- **階段**：已上線（2026-12-24 15:45） <!-- 1 spec 2 拆工作 3 開發 4 測試 5 待部署 已上線 -->
- **下一步**：Josh 合併 stock-screener PR 27（CLAUDE.md、team.ps1、README、前端簡介；auto mode 擋下 PM 代為合併）

## 紀錄

- 2026-12-24 Josh 決定：連 repo 一起改，用 stock-screener 系列，本機資料夾不改
- 2026-12-24 Front PR 26（程式）、PR 27（文件，PM 補 CLAUDE.md、team.ps1）、Back PR 20 CI 通過。PM 決定只改名稱與網址、後端不重新部署，不經 QA 驗 jar，改以上線檢查 A1～A4 驗收
- 2026-12-24 Josh 同意並授權 PM 用 Chrome 合併三個 PR、改三個 repo 名稱、部署前端（限這一次）
- 2026-12-24 上線：PM 合併後端 PR 20、前端 PR 26；三個 repo 改名為 stock-screener、stock-screener-backend、stock-screener-spec；前端 workflow 51538583521 部署到 https://justinn779.github.io/stock-screener/ ，標題「選股儀表板」、API 正常、瀏覽器儲存的設定還在；舊網址 /stock/ 回 404。Render 已自動連到 stock-screener-backend。本機三個 checkout 的 origin 已改新網址
- A1、A2、A3（Render）、A4 通過；A3 的 GitHub 排程在新名稱下的執行，今晚 22:10 起確認
