# stock-spec

台美股洗價/評分/回測/智慧單通知原型系統——**規格與決策** repo。

2026-12-10 從 [stock](https://github.com/justinn779/stock) repo 拆分出來，
git 歷史用 `git filter-repo` 完整保留（原本在 `spec/` 子資料夾，現在在這個
repo 的根目錄）。這個 repo 是 Agent Teams 的「唯一事實來源」：規格書
（`requirements/`）、API 合約（`api.md`）、決策紀錄（`decisions.md`）、
關卡設定（`gates.yml`）都放這裡；GitHub Issues 與 Projects 看板也以這個
repo 為主。

相關 repo：
- [stock](https://github.com/justinn779/stock)：前端、GitHub Pages 部署
- [stock-backend](https://github.com/justinn779/stock-backend)：後端、Render 部署
