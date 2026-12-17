# 02 — 可擴充架構設計（Architecture RFC）：Local AI Factory

> **版本**：v0.3-rfc（整合 [Codex 獨立審閱](reviews/01-codex-rfc-review.md) P0 修正，並升級為六大功能層六角微核心；詳見 [04-threat-model.md](04-threat-model.md) 與 [05-modular-build-vs-reuse.md](05-modular-build-vs-reuse.md)）  
> **架構風格**：Local-First **六角微核心（Hexagonal Microkernel / Ports & Adapters）** ＋ **事件流觀察者外掛（Event-Stream Plugins）** ＋ **可替換執行座艙（如 Orca）**  
> **設計哲學**：先用單一進程把核心跑穩，但從第一天就把「角色防呆、事件流、多專案、Worktree 隔離」的骨架立對，避免未來演進時推倒重來。

---

## 1. 現況（As-Is）與既有成果整合策略

本架構並非從零造輪子，而是透過「薄核心＋Adapter」整合四項已驗證的既有能力：

| 既有成果模組 | 既有能力 | 在新架構中的定位 | 整合原則（不重寫） |
| :--- | :--- | :--- | :--- |
| **Local LLM Wiki 工作台** | Obsidian Markdown 知識萃取、原文追溯、Diff 審查安全寫回 | **Knowledge Adapter** | 知識永遠留在 Obsidian；MCP 僅提供查詢與送出待審草稿（Proposal），沿用原有 Diff 審查寫回。 |
| **Dual AI Stage-Gate Kit** | 8 關卡（Gate 00–07）、Out-of-Worktree 外部信任根、唯讀 CLI 審查與 GitHub PR 放行 | **Stage-Gate & Evidence Adapter** | 絕對保留 Out-of-Worktree 原則；工作台讀取並納管外部 Runner 的正式驗收結果與 Commit SHA。 |
| **Local Gateway 模式**（如既有 Web UI + Gateway + Tunnel 經驗） | Node/Express 服務、Token 驗證、限流、SSE 即時串流、請求取消與 Cloudflare Tunnel | **Control Plane / Gateway Pattern** | 直接複用成熟的安全閘道與 SSE 推播模式，作為 PM 看板與選配外網存取基礎。 |
| **分層 `AGENTS.md`** | Agent / Workspace / Project / Tool 四層行為規則 | **Instruction Resolver** | 在 `task_claim` 時動態解析並回傳對應規則，實現「領單即帶 SOP」。 |

---

## 2. 系統拓撲（To-Be Architecture）

```mermaid
flowchart TD
    PM["Human PM (CLI / Web Control Plane)"]
    Planner["Planner Agent (role=planner)"]
    Maker["Maker Agent (role=maker)"]
    Reviewer["Reviewer Agent (role=reviewer, Read-Only)"]

    subgraph Interface["L2: 標準介接層（防呆插頭）"]
        CP["Control Plane API (REST / SSE)"]
        MCP["Role-Scoped MCP Server (tools/list 過濾 + RBAC/TBAC)"]
    end

    subgraph Kernel["L3: Core Kernel（單體核心，不綁特定 AI）"]
        TaskSvc["Task & State Machine (SQLite WAL + Leases)"]
        GovSvc["Governance Policy Engine (紅線檢查 / SHA 驗算)"]
        EventBus["Internal Event Bus (Append-Only Event Log)"]
    end

    subgraph Adapters["L4: Pluggable Adapters（可插拔轉接器）"]
        WikiAdp["Knowledge Adapter (Local LLM Wiki / Obsidian)"]
        GitAdp["VCS & Stage-Gate Adapter (Git SHA / Out-of-Worktree Runner)"]
        InstAdp["Instruction Resolver (Layered AGENTS.md)"]
        RunnerAdp["Runner / Notifier Adapter (後期選配: CLI Spawn / Webhook)"]
    end

    PM --> CP
    Planner --> MCP
    Maker --> MCP
    Reviewer --> MCP

    CP --> Kernel
    MCP --> Kernel

    TaskSvc --> EventBus
    GovSvc --> TaskSvc
    Kernel --> WikiAdp
    Kernel --> GitAdp
    Kernel --> InstAdp
    EventBus -.-> RunnerAdp
```

---

## 3. 雙層防呆安全模型（Poka-Yoke Security）

只靠 Prompt 寫在 `AGENTS.md` 屬於「軟約束」；本架構採用**雙層硬防線**：

### 第一層：插頭層（`tools/list` 過濾 ＋ 伺服端每次 `tools/call` 強制授權）
1. **呈現過濾不等於授權**：`tools/list` 僅用來減少 AI 試探與 Token 浪費；由於 MCP Client 可能快取工具列表或直接發送請求，**每一次 `tools/call` 都必須在伺服端重新驗證 RBAC + TBAC**。
2. **不可自報的 Actor / Session 身分**：`role`、`actor` 與 `session_id` 由 MCP 啟動設定（`stdio`）或獨立的伺服端連線憑證（HTTP）決定，**嚴禁由 LLM 在工具參數中自報**，且憑證不得存放於 Agent 可讀取的 Repo 目錄內。
3. **TBAC（Task-Based Access Control）＋ Fencing Token**：
   - `task_submit` 檢查：`caller_session_id === active_lease.holder_session_id` **且** `lease_generation === task.current_lease_generation`（防止 Lease 過期後舊 Maker 遲交覆蓋新狀態）。
   - `review_submit` 檢查：`reviewer_actor !== last_submitter_actor` 且 `role === 'reviewer'`。

| MCP Tool | `planner` | `maker` | `reviewer` | `pm`（Control Plane） | 額外 TBAC / 政策檢查 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `wiki_search` | ✅ | ✅ | ✅ | ✅ | 唯讀 |
| `wiki_read` | ✅ | ✅ | ✅ | ✅ | 唯讀，附來源路徑 |
| `wiki_propose` | ✅ | ✅ | ✅ | ✅ | 僅產出待審 Diff 草稿，不改主檔 |
| `task_list` | ✅ | ✅ | ✅ | ✅ | 依 `project_id` / 狀態篩選 |
| `gate_status` | ✅ | ✅ | ✅ | ✅ | 顯示最新 SHA 與是否 `STALE` |
| `task_claim` | ❌ | ✅ | ❌ | ❌ | 檢查前置 `depends_on` 皆已 `APPROVED`、寫入 Lease、回傳指標包 |
| `task_submit` | ❌ | ✅ | ❌ | ❌ | 強制檢查有效 Lease 持有者 + 後端驗算 Git Commit SHA 存在 |
| `review_submit` | ❌ | ❌ | ✅ | ❌ | 強制綁定 `commit_sha`、檢查審查者 ≠ 提交者 |
| **開單 / 放行 / 核准 Wiki** | ❌ | ❌ | ❌ | ✅ | **HITL 斷路器**：MCP 不對 AI 暴露 |

### 第二層：環境層（CLI Read-Only Sandbox ＋ 即時 Git HEAD/Tree 驗算）
- **Phase 1 起即強制唯讀沙箱**：Reviewer 必須透過受沙箱限制的唯讀環境執行（例如 `codex exec -s read-only`），Phase 2 再疊加 Out-of-Worktree Runner 與 Git Worktree 隔離。
- **三節點即時 SHA 與乾淨工作樹驗證**：後端 `GitEvidenceAdapter` 於 `task_submit`、`review_submit` 與 `pm.approve` **即時**核對：`commit_sha` 必須等於指定 Repo 指定分支當前的 HEAD、工作樹無未提交髒檔；若合併採 Squash/Rebase，放行前必須核對受審 Tree SHA 一致。任何漂移皆立即拒絕並將舊 `PASS` 標記為 `STALE`。

---

## 4. 工單狀態機（Task Lifecycle State Machine）

```mermaid
stateDiagram-v2
    [*] --> TODO: PM 建立工單
    TODO --> CLAIMED: Maker 呼叫 task_claim (前置已放行 + 取得 Lease)
    CLAIMED --> TODO: Lease 逾時釋放 / 放棄認領
    CLAIMED --> SUBMITTED: Maker 呼叫 task_submit (綁定 Commit SHA)
    SUBMITTED --> IN_REVIEW: Reviewer 開始檢核
    IN_REVIEW --> CHANGES_REQUESTED: Reviewer 提交 FAIL (記錄缺陷)
    CHANGES_REQUESTED --> CLAIMED: Maker 重領修補
    IN_REVIEW --> REVIEW_PASSED: Reviewer 提交 PASS (綁定 SHA)
    REVIEW_PASSED --> STALE: 偵測到新 Commit (SHA 變更)
    STALE --> SUBMITTED: Maker 重新提交新 SHA
    REVIEW_PASSED --> APPROVED: Human PM 核對 SHA 放行
    APPROVED --> [*]
```

---

## 5. SQLite 核心資料模型與原子轉移（V1 五張核心表）

- **檔案存放位置規範**：SQLite 資料庫（含 `-wal` / `-shm`）與暫存工作目錄**必須置於非雲端同步的本機目錄**（例如 Windows 的 `%LOCALAPPDATA%\local-ai-factory\`），**嚴禁存放於 OneDrive / Dropbox 等同步資料夾內**。
- **原子併發控制**：除啟用 `PRAGMA journal_mode = WAL;` 與 `busy_timeout = 5000;` 外，所有狀態轉移（領單、續約、提交、審查、放行）皆在 **SQLite Transaction 內以條件更新（`WHERE status = ? AND lease_generation = ?`）** 執行，以單調遞增的 `lease_generation`（Fencing Token）杜絕遲交與搶單競態。
- **相依檢查不變條件**：建立或更新 `depends_on_json` 時，伺服端強制檢查僅限合法專案內參照並拒絕循環依賴（DAG 驗證）。

1. **`projects`**：多專案註冊表
   - `project_id`, `name`, `repo_path`, `default_branch`, `agents_md_path`, `wiki_namespace`, `workflow_mode`（`lightweight` | `stage-gate-00-07`）, `gate_runner_path`（選填，指向 Out-of-Worktree Runner）
2. **`tasks`**：工單主表
   - `task_id`（結構化短 ID，如 `t-a1b2`）, `project_id`, `title`, `acceptance_criteria`, `depends_on_json`（前置工單陣列，DAG 驗證）, `gate_number`（選填 `00`–`07`）, `status`, `current_lease_generation`（單調遞增 Fencing Token）, `branch`, `worktree_path`（預留 Worktree 隔離）, `current_commit_sha`, `current_tree_sha`, `wiki_pointers_json`
3. **`task_leases`**：認領租約表（防當機卡死 & TBAC Fencing 基礎）
   - `lease_id`, `task_id`, `lease_generation`, `holder_actor`, `holder_role`, `holder_session_id`, `acquired_at`, `expires_at`, `released_at`
4. **`reviews`**：獨立品管紀錄表（嚴格綁定 SHA 與 Tree）
   - `review_id`, `task_id`, `submission_generation`, `commit_sha`, `tree_sha`, `reviewer_actor`, `verdict`（`PASS` | `FAIL`）, `is_stale`（Boolean，即時驗算不符即標記為 1）, `findings_md`, `evidence_ref`, `created_at`
5. **`task_events`**：應用層 Append-Only 稽核事件流
   - `event_id`, `task_id`, `event_type`（`task.created` / `task.claimed` / `task.submitted` / `review.submitted` / `review.stale` / `pm.approved` / `wiki.proposed`）, `actor`, `role`, `payload_json`, `created_at`

---

## 6. 建議技術棧（V1）

| 層級 | 建議技術 | 選擇理由 |
| :--- | :--- | :--- |
| **Core Kernel & MCP** | Node.js + TypeScript（`@modelcontextprotocol/sdk`） | MCP 官方 SDK 最成熟，與既有本機網頁／Gateway 技術棧完全一致 |
| **狀態儲存** | SQLite（`better-sqlite3`，WAL 模式） | 單檔零維運、交易強一致、效能極高、天然 Local-First |
| **知識儲存** | Obsidian Markdown（既有 Local LLM Wiki） | 人類可直接閱讀編輯、版本可追蹤、不鎖死特定資料庫 |
| **版控與隔離** | Git CLI（乾淨工作樹 + HEAD/Tree SHA 驗證 + 後期 `git worktree`） | 以 Commit/Tree SHA 作為即時可驗證的證據封條 |
| **Control Plane（PM 介面）** | Phase 1 先用極簡 CLI；Phase 3 複用既有 React / Vite + Express SSE 看板 | 先把核心與防呆插頭跑通，不讓前端 UI 拖慢核心驗證 |

---

## 7. 未來可擴充邊界（不改核心即可擴充）

- **掛接更多 AI 工具（需通過 Client 相容性矩陣驗證）**：新增 MCP Client 時，須通過最小相容性測試（`tools/list` 快取行為、直接呼叫隱藏工具被伺服端拒絕、斷線重連與終端機隔離配置），確認符合威脅模型後再納入正式支援。
- **啟用平行施工**：實作 `WorktreeManager` 自動讀寫 `tasks.worktree_path`，搭配 `doctor` 指令清理孤兒目錄，即可同時跑多位 Maker。
- **從 Pull 升級為半自動 Push**：在 `Internal Event Bus` 掛上 `RunnerAdapter`，監聽 `task.submitted` 自動觸發 Out-of-Worktree 的唯讀審查腳本，跑完自動寫回 `review_submit`，但**最終合併與 Wiki 寫入永遠保留人類斷路器**。
