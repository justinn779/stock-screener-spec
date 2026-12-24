# 011 改名：選股儀表板

- **狀態**：已確認（2026-12-24，Josh 以選項卡片決定範圍與名稱）
- **影響面**：前端標題與部署路徑、三個 GitHub repo 名稱、文件；不動程式邏輯與資料

## 要做的事

- F1 畫面名稱：網頁 `<title>`、左上角標題由「台美股儀表板」改為「選股儀表板」。
- F2 專案名稱：README、CLAUDE.md、專案簡介中的專案名稱改為「選股儀表板」；描述可保留「台美股」作為市場說明。
- F3 repo 改名：`stock` → `stock-screener`、`stock-backend` → `stock-screener-backend`、`stock-spec` → `stock-screener-spec`。
- F4 前端網址：改為 `https://justinn779.github.io/stock-screener/`（Vite build base 跟著改）。
- F5 文件與腳本中指向 GitHub repo 的連結、clone 網址改成新名稱；歷史紀錄（已結案需求的 status、qa-report）不改。

## 不做

- 本機資料夾（`D:\project\Stock`、`stock-backend`、`stock-spec`）不改名，只更新 git 遠端網址。
- 程式內部代號 `stockwash`（Java 套件、資料庫、瀏覽器儲存 key、Render 網址 `stockwash-backend.onrender.com`）不改。
- 舊網址 `/stock/` 不做轉址（改名後失效）。

## 驗收

- A1 正式網站新網址可開啟，標題為「選股儀表板」，資料正常（API 連得到）。
- A2 瀏覽器中已存的策略與設定仍在（同一個 origin）。
- A3 Render 仍連到改名後的後端 repo，可手動部署；GitHub Actions（每日選股備援、每週調整、補快照、前端部署）在新名稱下可執行。
- A4 本機三個 checkout 的 `origin` 指向新網址，`git fetch` 正常。
