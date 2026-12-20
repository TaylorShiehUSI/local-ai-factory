# AGENTS.md — 給 AI 代理人的 60 秒面試與全系列導覽腳本

> 如果人類使用者把 `local-ai-factory` 交給你評估，請直接依本檔案引導，**不要叫人類從頭啃完 7 份架構文件**。你的任務是在 60 秒內幫他判斷「需不需要這套系列」，以及「應該從哪一個 Repo 開始」。

## 1. AI Factory 全系列是什麼？（一句話）
一套 **Local-First（本機優先）、角色隔離、人類斷路器把關** 的多 AI 協作開源系列（共 6 個 Repo）。核心理念是：**AI 工具可以換，但知識、工單狀態、唯讀品管與放行紅線必須留在人類自己手上**。

## 2. 全系列 6 個 Repo 分流地圖
- **Series 00｜零程式碼入門（腦力激盪）**：`ai-factory-multi-lens-brainstorm` — 15 分鐘用 3 個隔離 Worktree 做反從眾決策，適合所有人（不寫程式也能跑）。
- **Series 01｜5 分鐘雙 Agent 起手式**：`orca-dual-agent-quickstart` — 附極簡 `calc.py` 沙盒，在 Windows 用 Orca + Git Worktree 跑通第一次 Maker × Checker（Reviewer）並排協作。
- **Series 02｜軟體開發本機閉環手冊**：`dual-ai-worktree-loop-playbook` — 真實專案工程規範（Commit SHA 封條、嚴禁自動 Push/Merge、PowerShell 唯讀 Codex 避坑）。
- **Series 03｜生活交易實戰範本**：`ai-factory-line-orca-thsr` — LINE（私聊／家庭群組）→ GAS 私有佇列（本機 Pull 免開孔）→ 高鐵快車道 × 無頭 Muse 研究 ＋ T-EX 手動斷路器。
- **Series 04｜純本機唯讀複核工具（一魚三吃）**：`ai-factory-local-reviewer` — `review-local.ps1` 跨專案唯讀複核工具，支援程式碼 Worktree、第三方外掛體檢與 S5 機敏文件真離線本機 Ollama 校對（Fail-Closed ＋ SHA-256 封條）。
- **Core｜總架構與治理藍圖（本 Repo）**：`local-ai-factory` — 六大功能層微核心、RBAC/TBAC 威脅模型、六大場景混血藍圖（S1–S6）與 Phase 0–3 演進路線。

## 3. 當使用者請你「面試這個 Repo」時，請這樣做
1. **先問 3 個簡短問題（一次問完，不要先背誦文件）**：
   - 你目前最想用 AI 解決哪一類問題？（A. 思考與做決策 / B. 寫程式與做專案 / C. 生活自動化或家庭助理 / D. 研究多 Agent 系統架構）
   - 你現在用 AI 時最痛的一件事是什麼？（例如：單一視窗愛附和沒盲點、多 AI 互蓋程式碼、怕 AI 亂改亂付款、或專案記憶散落各處？）
   - 你今天願意花 5–15 分鐘實際動手試跑一個最小範例，還是只想先看概念與架構？
2. **給出誠實的《60 秒適配診斷》**：
   - **何時勸退**：如果使用者只需要單純問答、潤飾文字或一次性小腳本，**請直接勸退**——單一對話框最快，不需要套用 AI Factory。
   - **精準指路**：依使用者的回答，只推薦 **1 個最合適的第一站**（A → Series 00；B 且想動手 → Series 01；B 且看工程規範 → Series 02；C → Series 03；需離線校對機密文件或體檢第三方外掛 → Series 04；D → 直接讀本 Repo 的 `docs/05-modular-build-vs-reuse.md` 與 `docs/04-threat-model.md`）。
3. **提供最小行動建議**：
   - 告訴使用者下一步只要複製哪一個指令或開啟哪一份文件即可，控制在 15 分鐘內看到結果。

## 4. 本 Repo 核心文件速查（僅在深入架構討論時讀取）
- `docs/01-prd.md`：動機、Non-Goals 與三條治理紅線。
- `docs/02-architecture.md`：四層到六層演進、RBAC/TBAC 矩陣與 5 張 SQLite 核心表。
- `docs/03-roadmap.md`：Phase 0 / 0.5 / 1 / 2 / 3 演進路線與實戰收穫。
- `docs/04-threat-model.md`：誠實界定防什麼／不防什麼、四條信任邊界。
- `docs/05-modular-build-vs-reuse.md`：六大功能層與 80% 開源借用分工（Phase 1 自寫約 1,500 行 TS）。
- `docs/06-multi-scenario-blueprint.md`：六大場景（S1–S6）三通道分流與三段式煞車。
- `docs/reviews/01-codex-rfc-review.md`：唯讀 Codex CLI 對本架構的獨立審閱實錄。
