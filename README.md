# stock-spec

台美股洗價／評分／回測／智慧單通知原型的**規格與交接文件**，也是開發團隊的唯一事實來源。

- [stock-screener](https://github.com/justinn779/stock-screener)：前端，以及團隊設定（`CLAUDE.md`、`.claude/`）
- [stock-screener-backend](https://github.com/justinn779/stock-screener-backend)：後端、打包、測試環境

## 內容

| 位置 | 內容 | 誰寫 |
| --- | --- | --- |
| `requirements/<編號>-<簡述>/spec.md` | 需求 | Josh、PM |
| 　　〃　　`front.md`、`back.md` | 前後端各自的工作 | SA |
| 　　〃　　`Fix.md`、`qa-report.md`、`evidence/` | 退回修正、測試報告、截圖 | QA |
| 　　〃　　`status.md` | 進度、退回次數、使用的模型 | PM |
| `api.md` | API 合約 | SA |
| `decisions.md` | 重要決定與原因 | PM |
| `templates/` | 上面各文件的範本 | |

`requirements/001-*.md`、`002-*.md` 是舊流程留下的單檔規格。

## 新增一份需求

1. 複製 `templates/spec.md` 到 `requirements/<下一個編號>-<英文簡述>/spec.md` 並填寫。
2. 在 `stock` repo 啟動團隊，告訴 PM 編號。

人工審核點只有兩個：**確認 spec**、**手動部署**。

這個 repo 是公開的，不要寫入個資、公司內部資訊或金鑰。
