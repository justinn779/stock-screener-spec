# decisions.md

決策紀錄。重要決定（規格取捨、API 合約變更原因、架構選擇、模型選擇原因、上線記錄）都寫在這裡，依時間新到舊排列。隊伍斷線重開、新成員加入時，這份文件是唯一需要讀的歷史脈絡。

## 格式

```
## {{YYYY-MM-DD}} {{決定的簡述}}

- **決定**：{{做了什麼決定}}
- **原因**：{{為什麼這樣決定，有哪些取捨}}
- **相關**：{{相關的 Issue/PR 連結}}
- **核准人**：{{Josh，或做決定的角色}}
```

---

## 2026-12-15 每日選股先紀錄預測，再以歷史回測調整策略

- **決定**：003 做台股全市場每日選股、預測與隔日結果紀錄；004 做回測與策略調整，003 上線後才開工。策略每週調整一次，以全市場歷史回測為主要依據，用沒有參與調整的資料驗證通過才自動更換；目標與停損的算法不自動調整。
- **原因**：每天最多 10 檔，只看每日結果調整會把運氣當成實力；目標調近會讓成功率變高，但不代表選股變準。
- **相關**：`requirements/003-daily-screener/spec.md`、`requirements/004-strategy-tuning/spec.md`。
- **核准人**：Josh

## 2026-12-15 002 的 E2E 改在 QA 的 Docker 環境驗收，舊測試 PR 直接合併

- **決定**：E2E 冒煙測試改對 `qa-env.ps1` 啟動的 jar（含 React）執行，這次不放進 GitHub CI；評分卡顯示「尚無資料」也算通過；stock PR 7 與 stock-backend PR 2 由 Josh 直接合併，不搬到 `req/` 分支。
- **原因**：QA 環境就是要部署的那個 jar，但每次從空資料庫開始，外部資料不保證抓得到；PR 7 要改 `.github/`，而 `req/` 分支的路徑檢查不允許。
- **相關**：`requirements/002-test-baseline/spec.md`。
- **核准人**：Josh

## 2026-12-15 團隊流程改版：SA 獨立，人工審核點剩兩個

- **決定**：依「開發 agent 團隊流程圖」改版。角色為 PM、SA、Front、Back、QA；取消 G1～G5 關卡，只保留「確認 spec」和「正式部署」兩個人工審核點。QA 不通過寫 `Fix.md` 退回，退回 3 次後仍不通過就由 PM 停下來通知 Josh。
- **決定**：QA 測的是包含 React 的 jar，部署檔使用同一個 jar 並核對 SHA-256，不重新 build。
- **決定**：agent 不合併 PR。中間沒有審核點，而 `main` 的合併需要 Josh，所以前後端 PR 留到 Josh 部署時一起合併。
- **原因**：原本五個關卡都要 Josh 核准，流程會一直停下來等。
- **影響**：這取代下方 2026-12-09、12-10 紀錄中關於關卡（`gates.yml`）、PM 兼任 SA、bug 用 `round-*` 標籤計數的做法。
- **核准人**：Josh

## 2026-12-10 執行 001-repo-split：stock 拆成三個獨立 repo

- **決定**：照 `requirements/001-repo-split.md` 的操作流程，把原本單一的 `justinn779/stock` repo 拆成三個：`stock`（只留前端）、[stock-backend](https://github.com/justinn779/stock-backend)（後端，`git filter-repo` 保留完整歷史）、[stock-spec](https://github.com/justinn779/stock-spec)（規格/決策，`git filter-repo` 保留完整歷史，也就是這份檔案現在所在的 repo）。`stock` repo 的 `CLAUDE.md` 已更新，`pr-check.yml`／`path-permission-check.yml`／`main` 分支的必要狀態檢查都同步調整；GitHub Projects 看板已連結三個 repo；`stock` repo 當下沒有任何開放 Issue，所以沒有東西需要搬遷。
- **原因**：Josh 在確認規格書列出的代價（搬歷史、Issue 編號重開、Render 短暫停機、CI/staging 腳本都要調整）之後，明確回覆「現在就拆」。
- **已知限制 / 未完成**：
  - 遷移前用 `git log --name-only` 掃過，有 14 個 commit 同時動到 `frontend/` 和 `backend/`（混合 commit），拆分後這些 commit 在各自新 repo 只保留該 repo 範圍內的檔案異動，屬於規格書已經預期、可接受的風險。
  - `tests/e2e/`（QA 用）這次沒有搬動，仍留在 `stock` repo。
  - 「多 repo 的 Agent Teams 要怎麼跨 repo 協作」這個更進階的問題，規格書明確排除在這次範圍外，目前是 PM 隊長手動在三個 repo 之間切換 context。
- **後續補充（同日）**：Josh 確認後，agent 用瀏覽器（沿用 Josh 已登入的 Render／GitHub session）完成 Render 改接：Render 的 GitHub App 原本只有 `stock` 的存取權限，需要先到 GitHub 的「Installed GitHub Apps」設定頁加上 `stock-backend`（這一步 GitHub 要求 sudo-mode 信箱驗證，由 Josh 本人完成，agent 沒有自己點驗證信）；接著把 Web Service 的 Source 改成 `justinn779/stock-backend`、Root Directory 從 `backend/` 清空（程式碼現在在 repo 根目錄），Dockerfile Path／Docker Build Context 由 Render 自動校正為 `./Dockerfile`／`.`；手動觸發 Deploy latest commit（`9df34d5`）後，連線 Supabase PostgreSQL、15 個 Flyway migration 驗證通過、服務轉為 Live，`GET /api/symbols` 回傳正常資料，驗證成功。
- **相關**：`requirements/001-repo-split.md`、[justinn779/stock#3](https://github.com/justinn779/stock/pull/3)（`stock` repo 的清理 PR）。
- **核准人**：Josh

## 2026-12-10 手動步驟清單全部完成（除了 Docker Desktop）

- **決定**：`spec/manual-steps.md` 列的手動步驟，除了「安裝 Docker Desktop」以外全部完成——Render（Auto-Deploy 確認已關、Deploy Hook 建立、`RENDER_DEPLOY_HOOK_URL` secret 設定）、GitHub（`main` 分支保護、11 個標籤、Projects 看板）、Telegram（確認團隊 Bot 已存在、取得 chat_id、填入 `team-secrets.ps1` 並實測推播成功）、`agent-team-template` 推到 GitHub 私有 repo。這些操作由 agent 用 GitHub CLI（`gh`）、GitHub GraphQL API 與瀏覽器（沿用 Josh 已登入的 Chrome session）直接執行，過程中 Josh 明確同意「以後都要你自己操作」。
- **原因**：建置 PR 合併後，Josh 希望盡量減少自己要手動操作的步驟；過程中涉及讀取機密欄位（Render Deploy Hook 的遮罩欄位值）時，agent 的自動化嘗試被系統安全規則擋下，改由 Josh 自己複製貼上，機密本身從未被 agent 以程式化方式讀取或外洩。
- **相關**：`spec/manual-steps.md`、GitHub Secret `RENDER_DEPLOY_HOOK_URL`、[Stock Agent Teams Project](https://github.com/users/justinn779/projects/2)。
- **核准人**：Josh

## 2026-12-09 已驗證可用的 Claude Code CLI 版本

- **決定**：這次建置 Agent Teams 範本時，已驗證可用的 Claude Code CLI 版本為 `18.57950`。
- **原因**：`SETUP-PROMPT.md` 要求執行 `claude --version` 並記錄下來，當作「已驗證可用版本」的基準；建置用的 session 本身是透過桌面 App 的 Agent SDK 執行，環境裡沒有 `claude` 這個 CLI 執行檔可以直接跑，版本號改由 Josh 提供確認。
- **相關**：`SETUP-PROMPT.md` 第 1 節第 5 點。
- **核准人**：Josh

## 2026-12-09 HANDOFF.md 併入 repo，SETUP-PROMPT.md 不併入

- **決定**：`HANDOFF.md`（專案交接文件）提交進這個 PR，成為 repo 正式文件；`SETUP-PROMPT.md`（這次建置任務給 agent 的一次性指令）不提交，只留在 Josh 本機的主要工作目錄。
- **原因**：HANDOFF.md 記錄的是專案長期有效的背景資訊（技術棧、架構、已知問題），之後團隊成員與 agent 都會需要；SETUP-PROMPT.md 是對建置工程師這個角色下的一次性指令，任務完成後就沒有持續價值，留在 repo 裡反而造成雜訊，所以不進版控。
- **相關**：本次 PR（`setup/agent-team` 分支）。
- **核准人**：Josh

## 2026-12-09 agent-team-template 建在獨立的本機 repo

- **決定**：共用範本建在 `D:\project\agent-team-template`，一個跟 Stock 完全獨立的本機 git repo（目前只有 `master` 分支，尚未推到 GitHub）。
- **原因**：範本要能重複套用到之後的其他專案，不能是 Stock repo 的一部分；先在本機建好，等 Josh 確認內容後再推到 GitHub 私有 repo。
- **相關**：`SETUP-PROMPT.md` 第 2.1 節。
- **核准人**：Josh

## 2026-12-09 API 合約 v0 是「盤點現況」而非「重新設計」

- **決定**：`spec/api.md` v0 完全依現有 controller 程式碼盤點現有端點與回應型別，不做任何語義修正（例如把應該是 POST 的 `/api/*/run` 端點改掉）。有爭議的現況寫在文件最後的「已知的合約現況」區塊，留給 v1 討論。
- **原因**：v0 的目的是讓團隊有一份「目前實際行為」的共同基準，先求準確反映現況，不在建置階段順手改動合約，避免跟前端實際呼叫方式不一致。
- **相關**：`spec/api.md`。
- **核准人**：Josh（隱含：依 SETUP-PROMPT.md 指示直接執行，未另外確認）

## 2026-12-09 上線部署改為標籤觸發

- **決定**：`deploy-frontend.yml` 的觸發條件從「push main + frontend/** 變更」改為「push tag v*」；新增 `deploy-backend.yml`，同樣用 tag `v*` 觸發，呼叫 Render Deploy Hook（`RENDER_DEPLOY_HOOK_URL` secret）。
- **原因**：`SETUP-PROMPT.md` 第 4.2 節明確要求：合併到 `main` 不應該自動上線，上線（G5）要由 Josh 手動打版本標籤才觸發，跟 PR 合併（G3）分開成兩個獨立的核准關卡。
- **相關**：`.github/workflows/deploy-frontend.yml`、`.github/workflows/deploy-backend.yml`、`spec/gates.yml` 的 `G5_release`。
- **核准人**：Josh（隱含：依 SETUP-PROMPT.md 指示直接執行，未另外確認；Render 後台關閉 Auto-Deploy、建立 Deploy Hook、設定 GitHub Secret 是手動步驟，尚未完成，見交付清單）

## 2026-12-23 007 試算的持有天數定義

- **決定**：交易明細的 `holdingDays` = 賣出日交易日位置 − 買進日位置 + 1，買進當天與賣出當天都算（含開盤賣出、停牌日）。只影響明細與平均持有天數；「最長持有天數」的觸發另外在每日收盤判斷，設 1 天就是買進當天收盤賣出。
- **原因**：spec 與 back.md 只寫「買進當天算第 1 天」，沒寫開盤賣出那天算不算。QA 驗收 007-1 時發現推算與後端差 1 天；後端現況已一致套用含頭含尾，且不影響賣出時機與損益，改程式沒有好處。
- **相關**：`requirements/007-my-strategy/back.md` 第 150 行、`api.md` 我的策略交易明細、stock-backend `TrialEngine`。
- **核准人**：PM（一般取捨，Josh 授權 PM 決定）
