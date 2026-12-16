# 01 — 產品需求文件（PRD）：Local AI Factory

> **版本**：v0.2-rfc（已整合 [Codex 獨立審閱](reviews/01-codex-rfc-review.md) P0 修正）  
> **狀態**：公開徵求意見中（RFC）  
> **核心目標**：建立一套 Local-First、具強制治理紅線的多 AI 協作軟體工作台，將「共用知識、任務工單、獨立品管、人類放行」整合為可持續累積經驗的開發閉環。

---

## 1. 背景與動機（Problem Statement）

在實際以多個 AI 工具協作開發軟體（規劃、實作、審查、維運）的過程中，目前存在四個反覆出現的痛點：

1. **人類淪為「剪貼簿路由器」**：每切換一個 AI 視窗或工具，人類必須重新貼上專案背景、設計規則、目前進度與上次退件原因。
2. **上下文膨脹與失真**：長期把待辦與筆記塞在雜亂的 Markdown 中，很快會產生版本矛盾（Context Rot）並消耗大量 Token。
3. **權責與安全缺乏硬邊界**：只透過 Prompt 要求 AI「只審不改」或「不要自己合併」，本質上仍是軟約束，無法作為可信賴的工程交付流程。
4. **知識無法自動沉澱**：專案過程中發現的邊界條件（Edge Cases）與架構決策，在交付完成後多半留在對話紀錄中流失，未能回饋給下一個專案。

---

## 2. 產品願景與核心原則

**願景**：將 AI Agent 視為可替換的「產線工作節點」，而把**知識、SOP、工單、證據與放行權**留在由人類掌控的本機系統中。

### 五大獨立受管資產

| 資產類型 | 核心問題 | 承載方式 |
| :--- | :--- | :--- |
| **Knowledge（知識）** | 我們知道什麼？ | Local LLM Wiki（Obsidian Markdown） |
| **Instruction（指令 / SOP）** | 我們應該怎麼做？ | 分層 `AGENTS.md`（Agent / Workspace / Project / Tool） |
| **Task & State（任務與狀態）** | 現在正在做什麼？ | Local SQLite Task Registry + Leases + Event Log |
| **Artifact & Evidence（產出與證據）** | 我們做出了什麼？ | Git Repository / Branch / Worktree / Commit SHA / 測試紀錄 |
| **Decision & Approval（決策與放行）** | 誰確認可以放行？ | Independent QC Review + Stage-Gate + Human PM |

---

## 3. 角色定義（Roles & Responsibilities）

權限綁定於**角色（Role）**，而非特定模型或工具名稱（可隨時抽換 Antigravity、Codex CLI、Claude Code、ChatGPT 等）：

| 角色（Role） | 職責定位 | 允許操作 | 禁止操作 |
| :--- | :--- | :--- | :--- |
| **`pm`（Human PM）** | 目標定義、資源授權、最終驗收與知識核准 | 建立工單、設定前置相依、核對 SHA 最終放行合併、核准 Wiki 草稿寫回 | —（系統最終責任人） |
| **`planner`** | 需求拆解、技術研究、方案比較 | 唯讀查詢 Wiki、檢視工單狀態、提出 Wiki 更新草稿 | 認領施工工單、提交程式、提交品管 PASS |
| **`maker`** | 實作程式、撰寫測試、依退件意見重工 | 查詢 Wiki、認領工單（取得 Lease）、提交 Commit SHA 與測試證據、提出 Wiki 草稿 | 自行提交品管審查、越權修改他人認領中的工單、合併主幹、直接寫入 Obsidian 主檔 |
| **`reviewer`** | 獨立唯讀品管（QC）與 Stage-Gate 稽核 | 唯讀查詢 Wiki 與工單、在唯讀環境檢查程式碼與測試證據、提交綁定 Commit SHA 的 `PASS / FAIL` | 修改 Maker 程式碼、認領施工工單、合併主幹、直接寫入 Obsidian 主檔 |

---

## 4. 代表性使用者故事（端到端閉環）

以「**登山社活動網頁與 LINE 報名自動對帳系統**」為例：

![Stage-Gate 產線接力閉環](assets/stage-gate-closed-loop.jpg)

1. **建立工單**：Human PM 建立 `Task #01`（LINE 報名自動對帳），定義驗收條件、允許修改範圍與所屬專案。
2. **領單即帶 SOP（指標交接）**：Maker Agent 透過 MCP 認領 `Task #01`，取得有時效的 Lease，並自動獲得精簡指標包（驗收條件、專案 `AGENTS.md`、相關 Wiki 條目 ID），無需人類貼上舊對話。
3. **實作與封條提交**：Maker 完成程式與測試，提交候選版本封條 `commit_sha = #a1b2c3` 及測試摘要。
4. **獨立唯讀品管**：Reviewer Agent 透過唯讀 MCP 與唯讀環境檢核 `#a1b2c3`，發現「LINE 暱稱前後有空白時會漏單」，提交 `FAIL` 並記錄具體缺陷。
5. **退件重工與強制重審**：Maker 修正邊界條件，產生新版本 `commit_sha = #d4e5f6` 重新提交；Reviewer 複測無誤，核發綁定 `#d4e5f6` 的 `PASS`。
6. **人類斷路器放行**：Human PM 核對待合併版本的 SHA 與 `PASS` 綁定的 `#d4e5f6` 完全一致，核准合併上線。
7. **知識回饋閉環**：系統將「LINE 暱稱比對前須去除前後空白」轉為 Wiki Proposal（Diff 草稿），經 Human PM 核准後寫回 Obsidian 知識庫，供未來所有專案重複使用。

---

## 5. V1 核心功能需求（Functional Requirements）

### FR-1：多專案與工單生命週期管理（Task Registry）
- 支援註冊多個本機專案（`project_id`、Repo 路徑、`AGENTS.md` 路徑、工作流模式）。
- 支援工單狀態機：`TODO` → `CLAIMED` → `SUBMITTED` → `IN_REVIEW` → `CHANGES_REQUESTED` / `REVIEW_PASSED` → `APPROVED`（以及 `STALE` 失效狀態）。
- 支援 **前置相依（`depends_on`）**：前置工單未達 `APPROVED` 前，後置工單不可被認領。
- 支援 **認領租約（Lease）**：Agent 認領工單時取得有時效租約（可續約），逾時自動釋放，防止視窗關閉導致產線死鎖。
- 預留 `branch` 與 `worktree_path` 欄位，確保資料模型原生支援未來 Git Worktree 平行隔離。

### FR-2：指標交接與 SOP 自動注入（Pointer Handoff）
- `task_claim` 回傳結構化精簡合約：包含工單目標、驗收標準、相關 `AGENTS.md` 規則與 Wiki 條目指標，避免傳遞冗長聊天歷史。

### FR-3：Role-Scoped MCP 防呆插頭（RBAC + TBAC）
- **工具探索過濾（UX 防誤用）＋ 伺服端強制授權**：依連線角色在 `tools/list` 過濾工具，並於**每次 `tools/call` 在伺服端重新驗證角色與權限**（防範 Client 快取或直接呼叫）。
- **不可自報身分與任務級存取控制（TBAC）**：
  - Actor / Session 身分由伺服端連線設定或外部憑證綁定，嚴禁由 LLM 參數自填。
  - `task_submit` 強制驗證呼叫者持有該工單有效的 Lease 與最新 `lease_generation`（Fencing Token）。
  - `review_submit` 強制驗證審查者身分不可與提交者相同，且 Reviewer 必須執行於 OS / CLI 唯讀沙箱環境（詳見 [04-threat-model.md](04-threat-model.md)）。

### FR-4：既有 Local LLM Wiki 唯讀整合與安全寫回
- 透過 MCP 提供 `wiki_search`、`wiki_read`（附來源追溯）與 `wiki_propose`。
- 所有知識更新僅能產生待審草稿（Proposal / Diff），**禁止任何 AI 直接覆寫 Obsidian 主知識庫**。

### FR-5：Stage-Gate 整合與即時 SHA / 乾淨工作樹驗證
- 支援「輕量工單模式」與「嚴格 Stage-Gate 00–07 模式」並存。
- 審查結果（`PASS / FAIL`）必須綁定明確的 `commit_sha`。
- 後端於 `task_submit`、`review_submit` 與 `pm.approve` 三個節點**即時**向本機 Git 驗證：該 SHA 為指定分支當前 HEAD 且工作樹無未提交髒檔；只要偵測到新 Commit 或 Tree 不符，舊版 `PASS` 立即標記為 `STALE` 強制重審。

### FR-6：應用層 Append-Only 稽核事件流與人類斷路器（HITL Circuit Breaker）
- 所有狀態變更、領單、提交、審查與放行動作皆寫入應用層 Append-Only 的 `task_events` 表（用於歷程追蹤與故障復原；信任邊界詳見 [04-threat-model.md](04-threat-model.md)）。
- 「合併程式碼至主幹」與「核准寫入 Obsidian 知識庫」不提供給任何 AI MCP 工具，強制由 Human PM 觸發。

---

## 6. 不可破壞的治理紅線（Governance Red Lines）

![不可破壞的治理紅線](assets/governance-red-lines.jpg)

1. **狀態絕對隔離**：SQLite 僅管理專案、工單、租約、審查與事件狀態；嚴禁複製或覆寫 Obsidian 本機知識庫主檔。
2. **唯讀審查不可竄改**：Reviewer 僅具唯讀檢視與提交審查結果權限，系統架構與執行環境雙層阻擋其修改 Maker 程式碼。
3. **SHA 嚴格綁定**：全新 Commit SHA 絕不繼承舊版 `PASS`，任何一行改動皆強制重驗。

---

## 7. Non-Goals（本專案刻意「不做」的事）

為了避免過度設計與失焦，V1 明確排除以下項目：

- **不做「多 AI 自由聊天室」**：不鼓勵無結構的 Peer-to-Peer 自由對話，協作一律透過工單狀態與指標合約驅動。
- **不做雲端 SaaS 或多人帳號權限系統**：堅持 Local-First，本機先採 Role Profile / Local Token 隔離，不引入 OAuth 叢集或外部資料庫依賴。
- **不取代 Obsidian 或重寫既有 LLM Wiki**：知識呈現與管理留在 Obsidian 與既有工作台，本系統僅透過 Adapter 提供標準化存取。
- **不取代既有 Stage-Gate Out-of-Worktree 信任根**：既有外部 Runner（如 `invoke-gate.ps1`）的隔離審查機制維持不變，本系統負責封裝與納管狀態。
- **V1 不做全自動無人值守迴圈**：初期由人類掌控節奏（Pull 模式為主），避免模型無限退件重工導致額度失控。

---

## 8. 成功指標（Success Metrics for V1）

- **零手動貼上交接**：任一新開的 Maker 或 Reviewer 視窗，僅憑 `Task ID` 透過 MCP 即可取得完整 SOP、驗收條件與相關知識，無須人類複製前段對話。
- **威脅模型內之防呆測試全數通過**：
  - Reviewer 連線 `tools/list` 不顯示施工工具，且直接呼叫被隱藏的 `tools/call` 時伺服端一律拒絕。
  - Maker 嘗試呼叫 `review_submit`、提交他人 Lease 或以過期 `lease_generation` 提交時，伺服端一律拒絕。
  - 候選分支出現新 Commit 或工作樹不乾淨時，即時驗算拒絕放行並將舊 `PASS` 標記為 `STALE`。
- **端到端閉環驗證**：以至少 1 個真實小型專案在非同步本機目錄下，完整跑通「開單 → 領單 → 實作 → 唯讀沙箱 FAIL 退件 → 重工 → PASS → PM 即時核對 SHA 放行 → Wiki Proposal 核准寫回」全流程。
