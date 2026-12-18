# 05 — 六大功能層與模組化分工（Build vs. Reuse）：Local AI Factory

> **版本**：v0.3-rfc  
> **核心策略**：**六角微核心（Hexagonal Microkernel）＋ 事件流外掛（Event-Stream Plugins）＋ 80% 開源借用／既有複用**。  
> **一句話原則**：外圍髒活（開 Worktree、管終端機、看 Diff、講 MCP 協議、操作 SQLite）直接借用開源；既有心血（Local LLM Wiki、Stage-Gate 信任根、`AGENTS.md`）直接複用；開發火力 100% 集中在「**L4 治理微核心**」。

---

## 1. 六大功能分層總覽（Functional Layers）

![Local AI Factory：六大功能層與開源分工全貌](assets/six-layers-build-vs-reuse.jpg)

```text
┌────────────────────────────────────────────────────────────────────────────┐
│ Layer 1：人類決策與監控層（Human Control Layer）                              │
│   功能：開工單、檢視產線狀態、核對 SHA 最終放行、核准知識寫回（斷路器）          │
│   模組：[ pm-cli ]  [ web-sse 看板 (選配) ]  [ Orca 視覺介面 (選配) ]        │
├────────────────────────────────────────────────────────────────────────────┤
│ Layer 2：執行座艙與隔離層（Execution & Sandbox Layer — 可替換）               │
│   功能：讓多個 AI 並行寫碼或唯讀審查，彼此不互相蓋檔                           │
│   模組：[ Orca Worktree 座艙 (選配) ]  [ CLI Read-Only Sandbox ]             │
│        [ 各家 Agent：Antigravity / Codex / Claude Code / Planner ]          │
├────────────────────────────────────────────────────────────────────────────┤
│ Layer 3：協議與防呆入口層（Inbound Protocol & Auth Layer）                    │
│   功能：統一外部插頭、依角色過濾工具、驗證不可自報的身分憑證                     │
│   模組：[ mcp-server (南北向) ]  [ rest-sse-api ]  [ a2a-bridge (未來東西向) ] │
├────────────────────────────────────────────────────────────────────────────┤
│ Layer 4：治理微核心層（Governance Microkernel — 零外部依賴）                   │
│   功能：整座工廠的大腦與紅線裁判（不綁任何 DB、IDE 或 AI 工具）                  │
│   模組：[ State Machine 狀態機 ]  [ RBAC/TBAC 授權引擎 ]                      │
│        [ Lease & Fencing 鎖定 ]  [ SHA/Tree 放行裁判 ]  [ Port 介面契約 ]     │
├────────────────────────────────────────────────────────────────────────────┤
│ Layer 5：事件匯流排與自動化外掛層（Event Bus & Observer Plugins）              │
│   功能：把「核心規則」與「外圍自動化動作」解耦，所有自動化皆可插拔開關            │
│   模組：[ Internal Event Bus ]                                               │
│        外掛：[ audit-exporter ] [ auto-review-trigger ] [ notifier-line ]    │
│             [ wiki-lesson-prompt ]                                          │
├────────────────────────────────────────────────────────────────────────────┤
│ Layer 6：持久化與既有資產轉接層（Outbound Resource Adapters）                  │
│   功能：透過標準 Port 接上實際硬體/檔案/資料庫，抽換實作不改微核心              │
│   模組：[ store-sqlite (或換 jsonl) ]  [ wiki-obsidian ]                     │
│        [ git-evidence ]  [ instruction-agents-md ]  [ runner-stage-gate ]   │
└────────────────────────────────────────────────────────────────────────────┘
```

### 模組化依賴鐵律
- **依賴永遠向 L4 微核心收斂**：L3（入口）與 L6（資產）都只依賴 L4 定義的 Port 契約，L4 完全不 `import` SQLite、MCP SDK、Git 或任何 IDE，因此所有防呆與併發規則皆可用純記憶體測試秒級驗證。
- **L5（自動化外掛）**僅訂閱 L4 發出的標準事件（如 `task.submitted`、`pm.approved`），隨開隨關不汙染核心。
- **L2（Orca / 各家 AI）**完全可替換：與 **Orca**（開源 MIT 桌面 ADE）屬於**高度互補**關係——Orca 負責開 Worktree、管多終端與視覺化 Diff；`local-ai-factory` 負責共用知識、工單治理、防呆插頭與品管放行。

---

## 2. 六大功能層：開源借用與自建分工表

> 圖例：**🟢 借用開源（直接用）** ｜ **🔵 複用既有（不重寫）** ｜ **🔴 自己動手（核心護城河／薄膠水）**

| 功能層 | 模組名稱 | 策略 | 建議選型（開源 / 既有） | 自己動手寫什麼（範圍與預估規模） | 階段 |
| :--- | :--- | :---: | :--- | :--- | :---: |
| **L1<br>人類決策層** | 視覺化監看 / Diff / 網頁預覽 | 🟢 借用開源 | **`Orca`**（MIT 開源桌面 ADE） | **0 行**（直接當多終端與 Diff 檢視器） | Phase 1 |
| | `pm-cli`（廠長指令列） | 🔴 自己動手 | 底層套件：`commander` | 開工單、查狀態、核對 SHA 放行、核准 Wiki Diff（~150 行） | Phase 1 |
| | `web-sse`（多專案產線看板） | 🔵 複用既有 | 既有 Local Web UI + Express SSE 骨架 | 串接 L4 查詢與 SSE 推播（選配） | Phase 3 |
| **L2<br>執行座艙層** | 多工隔離（Git Worktree） | 🟢 借用開源 | **`Orca`**（桌面派）或 **`open-orchestrator (owt)`**（終端派） | **0 行**（直接交給座艙開 Worktree 與分支） | Phase 1–2 |
| | 唯讀品管沙箱 | 🟢 借用開源 | **`Codex CLI`**（`-s read-only`）＋ **`gh` CLI** | **0 行**（固定唯讀啟動參數） | Phase 1 |
| **L3<br>協議入口層** | `mcp-server`（防呆插頭） | 🟢+🔴 混搭 | 官方 **`@modelcontextprotocol/sdk`** ＋ **`zod`** | 寫薄薄一層：`tools/list` 依角色過濾 ＋ 每次 `tools/call` 綁定不可自報身分並轉交 L4 強驗（~250 行） | Phase 1 |
| | `a2a-bridge`（跨機器派單） | 🟢 借用開源 | **AAIF `A2A SDK`** | 預留 Inbound Port，V1 不寫 | Phase 3+ |
| **L4<br>治理微核心**<br>*(核心護城河)* | `domain`（狀態機 / 權限 / 裁判） | 🔴 **必須自寫** | 純 TypeScript ＋ `zod`（**刻意不套** LangGraph / CrewAI） | 工單狀態機、DAG 相依、RBAC+TBAC 規則、Lease Fencing Token 驗證、SHA/Tree 放行裁判（~500 行，零外部依賴） | Phase 1 |
| | `ports`（六角介面契約） | 🔴 **必須自寫** | 純 TypeScript Interface | 定義 `TaskStorePort`、`WikiPort`、`GitPort`、`RunnerPort`、`EventBusPort`（~150 行） | Phase 1 |
| **L5<br>事件外掛層** | `Event Bus`（事件匯流排） | 🟢 借用開源 | Node.js 內建 **`EventEmitter`**（或 `eventemitter3`） | 封裝成 `EventBusPort`（~40 行） | Phase 1 |
| | `plugins/*`（自動化外掛） | 🔴 選配自寫 | 獨立 Observer 模組 | 按需插拔：`auto-review-trigger`、`wiki-lesson-prompt`、`notifier-line`（每個 ~60–100 行） | Phase 2–3 |
| **L6<br>資產轉接層** | `store-sqlite`（5 張表 + 交易） | 🟢+🔴 混搭 | **`better-sqlite3`**（WAL，強制放 `%LOCALAPPDATA%`） | 實作 `TaskStorePort`：5 張表 Schema + 原子條件更新（~250 行）；未來可抽換 JSONL | Phase 1 |
| | `wiki-obsidian`（知識轉接） | 🔵+🟢 混搭 | 既有 **Local LLM Wiki** ＋ **`ripgrep (rg)`** | 實作 `WikiPort`：唯讀搜尋/讀取 + 送出含基準 Hash 的 Diff 草稿（~150 行） | Phase 1 |
| | `git-evidence`（SHA 驗算） | 🟢+🔴 混搭 | 本機 **`git` CLI**（或 `simple-git`） | 實作 `GitPort`：驗乾淨工作樹、即時取 HEAD SHA 與 Tree SHA（~100 行） | Phase 1 |
| | `instruction-agents-md` | 🔵 複用既有 | 既有分層 **`AGENTS.md`** | 依專案路徑讀取並組裝指標包（~60 行） | Phase 1 |
| | `runner-stage-gate` | 🔵 複用既有 | 既有 **Out-of-Worktree Stage-Gate Runner** | 實作 `RunnerPort`：讀取正式審查報告與 Gate 00–07 狀態（~150 行） | Phase 2 |

---

## 3. Phase 1「自己動手」工作量盤點

扣掉直接借用的開源工具與既有成果，**Phase 1 真正需要自己撰寫的僅有 6 個精簡模組（合計約 1,500 行以內 TypeScript）**：

1. **L4 微核心（`domain` + `ports`）**：~650 行（純記憶體可秒測，最核心的治理護城河）
2. **L3 `mcp-server` 薄入口**：~250 行（官方 MCP SDK + 角色過濾與不可自報身分綁定）
3. **L6 `store-sqlite`**：~250 行（5 張表 + Fencing Token 原子條件更新）
4. **L6 `wiki-obsidian` + `instruction-agents-md`**：~210 行（接既有 LLM Wiki 與 `AGENTS.md`）
5. **L6 `git-evidence`**：~100 行（三節點即時乾淨工作樹 + HEAD/Tree SHA 驗算）
6. **L1 `pm-cli`**：~150 行（開單、核對 SHA 放行、核准 Wiki Diff）
