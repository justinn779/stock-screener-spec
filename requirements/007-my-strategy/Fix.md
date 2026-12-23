# 007 我的策略：退回修正

<!-- QA 寫。最新的一次放最上面，舊的保留。第 3 次退回後仍不通過，就不再退回，由 PM 通知 Josh。 -->

## 007-2＋3 第 1 次退回（2026-12-23，jar B0889CD9877B）

> 2026-12-23 第 2 次測試（jar F12B816F2A56）1-1 已修正，通過。

### 1-1 → Back：參數錯誤的 400 訊息直接寫欄位代號，畫面照原樣顯示

- **驗收條件**：A2「不合理的設定會提示怎麼改」；PM 12/23 追加：使用者看到的要是中文說明，不能是欄位代號
- **退回對象的判斷**：api.md 規定 `message`「說明怎麼改，可以直接顯示」，前端也照 front.md 原樣顯示，所以是 API 回應本身不對（qa.md：回應就錯了是 Back）。PM 原本說顯示代號就退 Front；如果 PM 決定改由前端轉換，請改成 Front。
- **重現步驟**：
  1. `POST /api/my-strategy/trials`，body `{ "principal": 100000, "strategy": <預設策略，exit.maxHoldingDays 改成 61> }`
  2. 或在「我的策略」按「試算」時後端回這個 400（前端的範圍檢查和後端不一致時就會發生）
- **預期**：例如「最長持有天數要在 1～60 個交易日之間，目前是 61」，沒有 `strategy.`、`principal` 這類代號
- **實際**：`strategy.exit.maxHoldingDays 要在 1～60 之間，目前是 61`；`principal 要在 10000～100000000 之間，目前是 5000`；`不認得的欄位 strategy.extra，請刪除`。畫面顯示相同的文字
- **範圍**：通用的範圍檢查都有這個問題（maxHoldingDays、principal、amountPerStock 的下限、maxPositions、conditions.items[n].operator），以及不認得的欄位。自己寫說明的那些（停利、停損、比重、每檔金額超過投入）已經是中文
- **證據**：`evidence/007-23-400-messages.txt`、`evidence/007-1-invalid.txt`；測試 `stock` 分支 `test/007-23-e2e` 的 overview.spec.ts「PM 追加：參數錯誤時使用者看到中文說明」
