# 03 — 分階段演進路線圖（Phased Roadmap）：Local AI Factory

> **原則**：每個階段都是**可獨立驗證、可馬上投入真實開發使用**的里程碑，不為了未來假想需求過度設計，但每個階段的資料模型都為下一階段留好插槽。

---

## 階段總覽

| 階段 | 名稱 | 核心目標 | 交接模式 | 可行性 |
| :--- | :--- | :--- | :--- | :---: |
| **Phase 0** | 既有基礎與 RFC 公開審查 | 盤點既有模組、公開 PRD / 架構設計收集社群意見、鎖定 V1 邊界 | — | 已完成 / 進行中 |
| **Phase 1** | Core Kernel + 防呆 MCP + 輕量閉環 | 打通 SQLite 5 表、Role-Scoped MCP（RBAC+TBAC）、Obsidian Wiki Adapter 與單專案人工 Pull 閉環 | Pull（人控節奏） | 高 |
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

## Phase 1：V1 核心骨架與最小端到端閉環（MVP）

- **範圍**：
  1. 建立 `workbench-core`（Node.js + TypeScript + SQLite WAL 5 張核心表）。
  2. 實作 **Role-Scoped MCP Server**：
     - `tools/list` 依角色動態隱藏無權限工具（Deny-by-Default）。
     - 實作 `RBAC + TBAC`（Lease 持有者檢查、審查者 ≠ 提交者檢查）。
     - 提供 8 個核心工具：`wiki_search`、`wiki_read`、`wiki_propose`、`task_list`、`task_claim`（含前置相依檢查與指標包回傳）、`task_submit`（含 Git SHA 驗算）、`review_submit`、`gate_status`。
  3. 實作 3 個薄 Adapter：`KnowledgeAdapter`（接既有 Obsidian LLM Wiki）、`InstructionResolver`（自動載入專案 `AGENTS.md`）、`GitEvidenceAdapter`（SHA 驗算與 `STALE` 自動作廢）。
  4. 提供極簡 **PM CLI**（開單、核對 SHA 最終放行、檢視／核准 Wiki Proposal）。
- **完成定義（DoD）**：
  - 防呆測試全過（Reviewer 看不到施工工具、越權呼叫 100% 被擋、改動一行新 Commit 後舊 `PASS` 自動變 `STALE`）。
  - 以真實小型專案完整跑通 1 次「開單 → 領單 → 實作 → 唯讀 FAIL 退件 → 重工 → PASS → PM 放行 → Wiki 草稿回寫」閉環。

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
  - 能在同一個本機 Repo 中，同時開啟兩個獨立工作流（例如 Maker 開發下一個工單、Reviewer 唯讀審查上一個工單）零衝突完成。
  - Stage-Gate 00–07 證據與 SQLite `reviews` / `task_events` 狀態完全一致。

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
| Windows 下 SQLite 併發與檔案鎖定 | 多進程同時寫入時報 `SQLITE_BUSY` | 強制啟用 WAL 模式 + `busy_timeout`，並透過單一本地 Core 服務集中寫入。 |
| 半自動喚醒造成無限退件迴圈 | 燒光 API / 訂閱額度 | Phase 3 若啟用自動喚醒，強制設定單張工單最大自動重工次數（例如 `max_retries = 2`），超過即觸發人類斷路器暫停。 |
