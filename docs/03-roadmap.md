# 03 — 分階段演進路線圖（Phased Roadmap）：Local AI Factory

> **版本**：v0.2-rfc（已整合 [Codex 獨立審閱](reviews/01-codex-rfc-review.md) P0/P1 修正）  
> **原則**：每個階段都是**可獨立驗證、可馬上投入真實開發使用**的里程碑，不為了未來假想需求過度設計，但每個階段的資料模型都為下一階段留好插槽。

---

## 階段總覽

![Local AI Factory：六步防呆接力閉環與務實落地節奏](assets/six-step-relay-roadmap.jpg)

| 階段 | 名稱 | 核心目標 | 交接模式 | 可行性 |
| :--- | :--- | :--- | :--- | :---: |
| **Phase 0** | 既有基礎與 RFC 公開審查 | 盤點既有模組、公開 PRD / 架構設計收集社群意見、鎖定 V1 邊界 | — | 已完成 |
| **Phase 0.5** | **零程式碼試跑驗證（✅ 已完成）** | 已在 Windows 非 OneDrive 目錄以真實專案跑通 **Orca（`agy` × `codex -s read-only`）本機 Worktree 閉環**並取得 `VERDICT: PASS`，同步發布 [quickstart](https://github.com/TaylorShiehUSI/orca-dual-agent-quickstart) 與 [playbook](https://github.com/TaylorShiehUSI/dual-ai-worktree-loop-playbook) | Pull（零開發實戰通關） | ✅ 已驗證 |
| **Phase 1** | Core Kernel + 防呆 MCP + 輕量閉環 | 打通 SQLite 5 表、Role-Scoped MCP（RBAC+TBAC）、Obsidian Wiki Adapter 與單專案人工 Pull 閉環（自建約 1,500 行 TS） | Pull（人控節奏） | 高 |
| **Phase 2** | Stage-Gate 信任根合體 + Worktree 隔離 | 透過 Adapter 掛接既有 Out-of-Worktree Stage-Gate 00–07、實作 `git worktree` 自動隔離與清理 | Pull / 單向輔助 | 中高 |
| **Phase 3** | PM 產線看板 + 選擇性事件自動化 | 複用既有 React/Vite + Express SSE 模式做出多專案看板、Wiki Diff 一鍵核准、選配自動喚醒唯讀審查與 Tunnel | 半自動 Push（保留人類斷路器） | 需實測驗證 |

---

## Phase 0：既有資產盤點與 RFC 公開審查（目前階段）

- **既有基礎（As-Is）**：
  - Local LLM Wiki 本機工作台（Obsidian + Diff 審查寫回）
  - Dual AI Stage-Gate Kit（Out-of-Worktree 信任根 + 唯讀審查 + SHA 綁定）
  - Local Gateway 實作經驗（Auth / 限流 / SSE / Cloudflare Tunnel）
  - 分層 `AGENTS.md` 行為規範
- **交付物**：
  - `README.md`、`docs/01-prd.md`、`docs/02-architecture.md`、`docs/03-roadmap.md`
  - 社群開放討論（GitHub Issues / Discussions）
- **完成定義（DoD）**：
  - 針對 Open Questions 收斂技術抉擇（SQLite vs JSONL、單體 MCP vs Gateway、Windows 實務細節），鎖定 Phase 1 規格。

---

## Phase 0.5：零程式碼實戰驗證（✅ 已完成）

- **已驗證成果**：
  - **起手式驗證**：[orca-dual-agent-quickstart](https://github.com/TaylorShiehUSI/orca-dual-agent-quickstart) — 驗證 Windows 非 OneDrive 目錄建立 Worktree、Orca 掛載雙 Agent、逐行 Diff、Push / PR / Merge 與清理全流程。
  - **真實專案閉環與方法論**：[dual-ai-worktree-loop-playbook](https://github.com/TaylorShiehUSI/dual-ai-worktree-loop-playbook) — 以真實專案在獨立 Worktree 完成前端防呆與測試補齊（`11/11` 全過），經 `codex exec -s read-only --ephemeral` 獨立審查取得 `VERDICT: PASS`，並由人類在 Orca 儀表板檢視 Diff 做最終放行決策。
  - **生活交易統一管線與外掛體檢實戰**：[ai-factory-line-orca-thsr](https://github.com/TaylorShiehUSI/ai-factory-line-orca-thsr) — 完成第三方外掛（`woyun520/orca-mira-plugins` `muse-browser` v0.8.9，12 支核心檔）唯讀 Codex 資安體檢，針對終端自動派發（Prompt Injection）與 `Storage.getCookies` 過寬兩項 High 風險以「獨立隔離 Chrome Profile ＋ 停用日常 Chrome 複用 ＋ 禁用終端派發」條件放行；實測打通 `Orca ↔ Muse (MCP)`（`muse_status` / `muse_ask`），並跑通 `LINE → GAS/Sheet（本機每 4 秒 Pull，鎖 POLL_SECRET 與 ALLOWED_USER_IDS）→ 台灣高鐵 3 班推薦 → T-EX App 手動取票斷路器`。
  - **多視角腦力激盪與 Wiki 沉澱實戰（Series 00）**：[ai-factory-multi-lens-brainstorm](https://github.com/TaylorShiehUSI/ai-factory-multi-lens-brainstorm) — 以 3 個隔離 Worktree（發散者 / 唯讀 `codex` 毒舌評論 / 落地工程師）完成反從眾盲測賽馬並收斂 `DECISION.md`，同時實戰打通「非同步本機工作區 → 本機 Obsidian LLM Wiki 單向 Append-Only 沉澱（不帶 `.git` 進同步目錄）」。
  - **純本機一魚三吃唯讀複核工具（Series 04｜場景 S1/S5）**：[ai-factory-local-reviewer](https://github.com/TaylorShiehUSI/ai-factory-local-reviewer)（Commit `461cba6`，MIT，含 Pester CI `8/8` 全過）— 將「外層 Evidence-Packer ＋ 內層唯讀審查」正式封裝為 `%LOCALAPPDATA%\local-ai-factory\bin\review-local.ps1`（留痕於 `ledger.jsonl`），支援 `-Mode worktree`（`Commit:Tree SHA` 封條）、`-Mode audit`（外掛體檢 `SHA-256` 清單）與 `-Mode sensitive`（`restricted` 預設鎖定本機 loopback Ollama `LOCAL_OFFLINE` ＋ Fail-Closed ＋ `-VerifySeal` `STALE` 偵測），已以本機 `ollama / gemma4:e2b` 真離線跑通 `v1 FAIL → STALE → v3 PASS → VALID` 閉環。
- **實測關鍵收穫（直接納入 Phase 1 規格）**：
  1. **Orca 零耦合成立**：即使 `orca` CLI 不在 `PATH`，標準 `git worktree` 仍會即時同步顯示於 Orca 桌面 UI（含未推送筆數、行數變動與逐行 Diff），人類握有最終發布與建 PR 權限。
  2. **Windows PowerShell 呼叫 `codex -s read-only` 避坑**：須採 stdin pipe（`$prompt | codex -c 'mcp_servers={}' -c 'notify=[]' exec -s read-only --ephemeral -C <worktree> -`）並對 `{}` / `[]` 加單引號。
  3. **外層 Evidence-Packer ＋ 內層唯讀審查模式**：Windows `read-only` sandbox 下 Codex 啟動子行程可能受限；實務上維持 `-s read-only` 不降權，改由外層受信任腳本先擷取乾淨工作樹狀態、精確 SHA、`git show` 逐字 Diff 與測試輸出餵入審查，既避開 OS 沙箱限制，也直接落實三節點即時 SHA 驗證。
  4. **Windows 獨立 Chrome Profile 鎖檔與快取避坑**：以獨立 `dataDir` 登入雲端代理（如 Muse）後，須先關閉該獨立 Chrome 行程，才能讓 Orca 背景無頭 Chrome（CDP）順利接管；另實測靜默面板「+ 新對話」可能回傳舊對話快取，再次驗證雲端代理應定位為「L6 可替換外勤工具」，不可作為主流程單點依賴。

---

## Phase 1：V1 核心骨架與最小端到端閉環（MVP）

- **範圍**：
  1. 建立 `workbench-core`（Node.js + TypeScript + SQLite WAL 5 張核心表，資料庫強制置於非雲端同步目錄如 `%LOCALAPPDATA%\local-ai-factory\`），並以 Transaction 條件更新 ＋ `lease_generation` Fencing Token 實作原子狀態轉移。
  2. 實作 **Role-Scoped MCP Server**：
     - `tools/list` 依角色過濾工具，且**每次 `tools/call` 在伺服端重新強制驗證 RBAC + TBAC**（不可自報 Actor/Role）。
     - 提供 8 個核心工具：`wiki_search`、`wiki_read`、`wiki_propose`（含原文基準 Hash 衝突檢查）、`task_list`、`task_claim`（含 DAG 前置相依檢查與指標包回傳）、`task_submit`（含即時 Git HEAD 與乾淨工作樹驗算）、`review_submit`、`gate_status`。
  3. **Phase 1 即落實真唯讀 Reviewer**：Reviewer 強制於 CLI Read-Only Sandbox（例如 `codex exec -s read-only`）執行，確保 Phase 1 即可驗證獨立唯讀審查，不依賴 Phase 2 的 Worktree 才生效。
  4. 實作 3 個薄 Adapter：`KnowledgeAdapter`（接既有 Obsidian LLM Wiki）、`InstructionResolver`（自動載入專案 `AGENTS.md`）、`GitEvidenceAdapter`（三節點即時 SHA/Tree 驗算與 `STALE` 標記）。
  5. 提供極簡 **PM CLI**（開單、即時核對 SHA/Tree 最終放行、檢視／核准 Wiki Proposal）。
- **完成定義（DoD）**：
  - 針對主流本機 MCP Client 跑過越權實測（直接呼叫隱藏 `tools/call` 被拒、Lease 過期舊 Maker 遲交被 Fencing Token 拒絕、雙審查競跑與 SHA 漂移即時標記 `STALE`）。
  - 在 Windows 非 OneDrive 本機目錄通過併發壓力測試。
  - 以真實小型專案完整跑通 1 次「開單 → 領單 → 實作 → 唯讀沙箱 FAIL 退件 → 重工 → PASS → PM 放行 → Wiki 草稿核准寫回」閉環。

---

## Phase 2：Stage-Gate 信任根合體與 Worktree 平行隔離

- **範圍**：
  1. 實作 **`StageGateAdapter`**：
     - 支援 `workflow_mode = stage-gate-00-07`，直接將工單對應到既有的 Gate 00–07 與預設集（Preset）。
     - 對接 Out-of-Worktree Runner 產出的正式審查報告與 GitHub PR 狀態，確保單一事實來源（SSOT）。
  2. 實作 **`WorktreeManager`**：
     - 認領工單時可自動建立隔離的 `git worktree` 與專屬分支，支援 Maker 與 Reviewer 同時在不同 worktree 作業互不干擾。
     - 提供 `workbench doctor` 指令偵測並清理逾時 Lease 與孤兒 worktree。
- **完成定義（DoD）**：
  - 能在同一個本機 Repo 中，同時開啟兩個獨立工作流（例如 Maker 開發下一個工單、Reviewer 唯讀審查上一個工單）隔離運作。
  - Stage-Gate 00–07 證據與 SQLite `reviews` / `task_events` 狀態一致，且明確遵守 [04-threat-model.md](04-threat-model.md) 的 SSOT 分工。

---

## Phase 3：PM 控制看板與事件驅動半自動化（選配擴充）

- **範圍**：
  1. **PM Web Control Plane（React / Vite + Express SSE）**：
     - 多專案工單看板、即時狀態推播（SSE）、Commit SHA 一鍵比對放行、Obsidian Wiki Proposal Diff 審查介面。
  2. **Event-Driven `RunnerAdapter`（選配）**：
     - 監聽 `task.submitted` 事件，選擇性自動呼叫 Out-of-Worktree 唯讀 Reviewer CLI 執行品管並自動回報 `review_submit`（內建重工次數上限與熔斷機制，防止無限退件燒額度）。
  3. **外網安全存取（選配）**：
     - 複用既有的 Auth + Rate-Limit + Cloudflare Tunnel 模式，讓雲端 Planner Agent（如 ChatGPT）能安全透過唯讀／提案權限存取本機知識與工單狀態。
- **完成定義（DoD）**：
  - Human PM 可在單一看板監管多個專案產線，且所有高風險動作（合併主幹、核准寫入主知識庫）仍 100% 受人類斷路器保護。

---

## 需提前驗證的技術風險

| 風險項目 | 影響 | 緩解策略 |
| :--- | :--- | :--- |
| 各家本機 Agent 的 MCP 實作差異（stdio vs Streamable HTTP、工具清單快取） | 角色切換或動態工具列表更新不如預期 | Phase 1 優先針對常用本機 Agent（如 Antigravity / Codex CLI）建立標準連線設定範本，並以不同設定檔對應固定角色。 |
| Windows 下 OneDrive 同步鎖檔、長路徑／空白路徑與 SQLite 併發 | `-wal`/`-shm` 損毀、`SQLITE_BUSY` 或 worktree 檔案占用失敗 | SQLite 與 Runner 工作目錄強制放於非同步本機目錄（如 `%LOCALAPPDATA%\local-ai-factory\`）；啟用 WAL + `busy_timeout` + 原子條件更新，並將 Windows 列為正式實測平台。 |
| 半自動喚醒造成無限退件迴圈 | 燒光 API / 訂閱額度 | Phase 3 若啟用自動喚醒，強制設定單張工單最大自動重工次數（例如 `max_retries = 2`），超過即觸發人類斷路器暫停。 |
