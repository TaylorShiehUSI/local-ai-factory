# 04 — 威脅模型與信任邊界（Threat Model & Trust Boundaries）

> **版本**：v0.2-rfc  
> **定位**：回應 [RFC Review #01（Codex 獨立審閱）](reviews/01-codex-rfc-review.md) 的 P0 建議，誠實界定本機單體工作台「**防什麼**」與「**明確不防什麼**」，避免將介面防呆過度宣稱為不可繞過的系統安全邊界。

---

## 1. 執行環境假設（Deployment Assumptions）

V1 屬於 **Local-First 個人／小團隊本機工作台**，預設執行於單一開發者作業系統帳號下：
- **受信任主體（Trusted）**：Human PM 本人、作業系統帳號本身、以及由 Human PM 啟動的 `workbench-core` 本機服務與 Out-of-Worktree Stage-Gate Runner。
- **半信任主體（Semi-Trusted / Fallible）**：各類 AI Agent（Maker / Reviewer / Planner）。我們假設 AI **可能因幻覺、長對話遺忘、過度熱心或提示詞注入（Prompt Injection）而嘗試越權、誤改檔案、提交過期狀態或跳過審查**。

---

## 2. 明確防禦範圍 vs. 明確不防禦範圍

### ✅ 本架構「防禦」的威脅（In-Scope）
1. **流程越權與角色混淆**：透過 MCP 伺服端每次 `tools/call` 強制授權，防止 Maker 自己呼叫 `review_submit`、防止 Reviewer 呼叫施工提交工具、防止任何 AI 觸發合併或主知識庫寫入。
2. **上下文失憶與誤改他人工作**：透過 Lease + Fencing Token（`lease_generation`），防止租約過期後的舊 Maker 遲交覆蓋新進度，或兩個 Maker 同時修改同一張工單狀態。
3. **版本漂移（Review-vs-Merge Mismatch）**：透過即時驗證指定分支的乾淨 HEAD Commit SHA（含工作樹乾淨檢查），防止「審的是 A 版本、合併的卻是偷改過一行後的 B 版本」。
4. **知識庫汙染**：AI 透過 MCP 只能送出待審草稿（Proposal / Diff），防止模型直接覆寫 Obsidian 既有知識條目。
5. **Reviewer 誤改程式碼（Phase 1 起即強制）**：Reviewer 必須在 OS / CLI 唯讀沙箱（例如 `codex exec -s read-only`）下執行，防止審查者在檢視程式碼時順手修改檔案。

### ❌ 本架構「明確不防禦」的威脅（Out-of-Scope for V1）
1. **同一 OS 使用者下的惡意本機程式直接篡改磁碟**：若某個未受沙箱限制的本機程序擁有與 Human PM 相同的 OS 寫入權限，理論上仍可直接修改本機 SQLite 檔案、Git 目錄或 Obsidian 檔案。SQLite 的 `task_events` 在 V1 屬於**應用程式層 Append-Only 稽核紀錄**，而非密碼學防篡改帳本。
2. **非 MCP 管道的未沙箱終端機越權**：若使用者自行給 Reviewer 開放完整本機 Shell 寫入權限，MCP 插頭本身無法阻止該程序繞過 MCP 直接改檔。**MCP 負責治理與流程防呆；檔案系統隔離必須由 OS / CLI Sandbox 共同負責。**
3. **跨網路多租戶攻擊**：V1 不開放公網存取；若 Phase 3 掛載 Cloudflare Tunnel，需另行套用獨立的外部驗證、限流與短期 Token 交換規格。

---

## 3. 四條必須同時成立的信任邊界

| 邊界 | 由誰強制執行 | 核心不變條件（Invariants） |
| :--- | :--- | :--- |
| **1. 身分邊界（Actor / Session Identity）** | MCP Server 啟動參數 / 連線憑證（**嚴禁由 LLM 參數自報**） | `stdio` 模式由啟動設定檔綁定固定 Role（Token 不落入受審 Repo 內）；HTTP 模式由伺服端驗證獨立的 Role Token，拒絕自填 `actor` 或 `role`。 |
| **2. 授權邊界（RBAC + TBAC）** | `workbench-core` 伺服端 | `tools/list` 僅作為 UX 呈現控制；**每一次 `tools/call` 都必須在伺服端重新驗證 RBAC（角色）＋ TBAC（有效 Lease 與 Fencing Generation）**。 |
| **3. 檔案隔離邊界（Filesystem Isolation）** | CLI Read-Only Sandbox（Phase 1）＋ Out-of-Worktree / Git Worktree（Phase 2） | Reviewer 執行環境對 Maker 工作目錄僅具唯讀權限；SQLite 資料庫（含 `-wal` / `-shm`）與 Runner 暫存目錄強制存放於**非雲端同步的本機目錄**（如 `%LOCALAPPDATA%\local-ai-factory\`，**嚴禁放在 OneDrive / Dropbox 目錄內**）。 |
| **4. 證據與放行邊界（Evidence & Release）** | `GitEvidenceAdapter` ＋ Out-of-Worktree Runner ＋ Human PM | `task_submit`、`review_submit` 與 `pm.approve` 三個節點皆**即時**向 Git 驗證：目標 SHA 為指定分支當前 HEAD、工作樹無未提交髒檔；若合併採 Squash/Rebase，放行前必須核對受審 Tree SHA 一致。 |

---

## 4. 單一事實來源（SSOT）分工定義

為避免多處紀錄打架，各資產的 SSOT 明確劃分如下：

- **程式碼與版本證據 SSOT**：Git Repository（Commit SHA / Tree SHA）與 GitHub PR。
- **正式品管放行證據 SSOT**：Out-of-Worktree Stage-Gate Runner 產出之審查紀錄（Phase 1 輕量模式則為經沙箱 Reviewer 簽發並即時核對過 Git HEAD 的 `reviews` 紀錄）。
- **工單狀態與稽核索引 SSOT**：本機 SQLite（`tasks` / `task_leases` / `task_events`），僅負責流程協調與狀態索引，**不取代** Git 或 Obsidian 作為內容事實來源。
- **組織知識 SSOT**：Obsidian Markdown（Local LLM Wiki），以原文檔為主，所有提案核准前皆需比對基準版本 Hash（防原文已被修改產生覆蓋衝突）。
