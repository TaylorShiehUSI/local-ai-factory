# Local AI Factory (`local-ai-factory`) — AI Factory Core

![Local AI Factory｜打造自己的 AI 工廠：管理 AI 勞動力的生產管理系統](docs/assets/hero-factory-overview.jpg)

> **📚 AI Factory 開源系列導覽**  
> [Series 00｜多鏡頭腦力激盪](https://github.com/TaylorShiehUSI/ai-factory-multi-lens-brainstorm) → [Series 01｜5 分鐘雙 Agent 起手式](https://github.com/TaylorShiehUSI/orca-dual-agent-quickstart) → [Series 02｜軟體開發閉環手冊](https://github.com/TaylorShiehUSI/dual-ai-worktree-loop-playbook) → [Series 03｜LINE + GAS + Muse 生活實戰](https://github.com/TaylorShiehUSI/ai-factory-line-orca-thsr) → [Series 04｜純本機唯讀複核工具](https://github.com/TaylorShiehUSI/ai-factory-local-reviewer) → **📍 本篇：Core｜總架構與治理藍圖**  
> **目前位置**：`Core`（總架構藍圖、六大功能層微核心與威脅模型）｜**新手建議起點**：[Series 00（零程式碼）](https://github.com/TaylorShiehUSI/ai-factory-multi-lens-brainstorm) 或 [Series 01（5 分鐘寫碼沙盒）](https://github.com/TaylorShiehUSI/orca-dual-agent-quickstart)

> **Local-first governed multi-agent software workbench integrating shared Wiki knowledge, MCP RBAC/TBAC, and Stage-Gate verification.**
>
> **不是讓六個 AI 在聊天室裡搶話，而是用製造業系統思維，在本機營運一座「有記憶、有工單、有獨立品管、有版本封條」的軟體自動化廠房。**

> [!NOTE]
> **Status: v0.4-rfc（Phase 0.5 實戰驗證全數通關 ✅，5/6 場景已完成實機驗證）**  
> 本專案已完成 [Codex 獨立唯讀審閱](docs/reviews/01-codex-rfc-review.md)、定版六角微核心與 [全場景混血藍圖（S1–S6）](docs/06-multi-scenario-blueprint.md)，並已在 Windows 上實戰跑通 **S1 軟體開發（雙 AI Worktree 閉環）**、**S2 多視角腦力激盪（Series 00）**、**S3 組織報名對帳（LINE + GAS Pull）**、**S5 純本機離線機敏複核（Series 04：`ollama / gemma4:e2b` + Fail-Closed + SHA-256 封條）**、**S6 生活交易實戰（高鐵快車道 × 無頭 Muse 研究 × 家庭群組 ＋ T-EX 斷路器）** 與 **本機 Obsidian Wiki 單向 Append-Only 沉澱**。歡迎透過 GitHub Issues / Discussions 提出批評與改進建議！

### 2 分鐘漫畫版手冊 ＆ 60 秒 AI 面試入口

> 📖 **懶得看文字？直接滑完 12 頁漫畫**：[**《部長整頓失控 AI 大作戰》2 分鐘漫畫版新手手冊**](docs/comic-guide.md)（手機／電腦一路往下滑，2 分鐘看懂全 6 冊系列！）

或者直接把下面這段貼給你的 **Claude / Cursor / Antigravity / Codex**，叫 AI 幫你做 60 秒適配診斷：

```text
請讀取這個 Repo 的 AGENTS.md，用 60 秒問我 3 個問題，
幫我判斷我需不需要 AI Factory，並直接告訴我應該從 6 個 Repo 中的哪一站開始。
```

### AI Factory 開源系列總覽（Series 00 → Core）
- **Series 00｜零程式碼入門（多視角腦力激盪｜場景 S2）**：[ai-factory-multi-lens-brainstorm](https://github.com/TaylorShiehUSI/ai-factory-multi-lens-brainstorm) — 15 分鐘三線隔離盲測賽馬（發散 / 唯讀 Codex 毒舌評論 / 落地工程師），附 `AGENTS.md` 60 秒 AI 面試法與 `DECISION.md` 實例。
- **Series 01｜5 分鐘雙 Agent 起手式（動手沙盒｜場景 S1）**：[orca-dual-agent-quickstart](https://github.com/TaylorShiehUSI/orca-dual-agent-quickstart) — 附 `calc.py` 極簡練習包，5–10 分鐘在 Windows 上用 Orca + Git Worktree 跑通第一次 Maker × Checker（Reviewer）並排開發與 PR 閉環。
- **Series 02｜軟體開發本機閉環手冊（工程規範｜場景 S1/S3）**：[dual-ai-worktree-loop-playbook](https://github.com/TaylorShiehUSI/dual-ai-worktree-loop-playbook) — 真實專案 5 步驟雙 AI 本機閉環方法論、Commit SHA 封條、演練復盤與 Windows PowerShell 呼叫 `codex -s read-only` 避坑速查。
- **Series 03｜生活交易實戰範本（LINE + GAS Pull｜場景 S6）**：[ai-factory-line-orca-thsr](https://github.com/TaylorShiehUSI/ai-factory-line-orca-thsr) — 跑通 `LINE（私聊／家庭群組防洗版）→ GAS/Sheet 私有佇列（本機 Pull 免開孔）→ 雙路分流（高鐵快車道 ＋ 隔離無頭 Muse 研究）→ T-EX App 手動取票斷路器`，並附帶外掛唯讀資安體檢實證。
- **Series 04｜純本機唯讀複核工具（一魚三吃｜場景 S1/S5）**：[ai-factory-local-reviewer](https://github.com/TaylorShiehUSI/ai-factory-local-reviewer) — `review-local.ps1` 一鍵支援 `worktree`（Commit:Tree SHA 封條）、`audit`（第三方外掛資安體檢）與 `sensitive`（S5 機敏文件真離線本機 Ollama `LOCAL_OFFLINE` 複核 ＋ Fail-Closed ＋ `-VerifySeal` `STALE` 偵測，附 8/8 Pester CI）。
- **Core｜總架構與治理藍圖（本 Repo）**：[local-ai-factory](https://github.com/TaylorShiehUSI/local-ai-factory) — 將上述實戰收斂為可重複使用的六大功能層治理微核心、六大場景藍圖（S1–S6）與組織記憶系統。

---

## English Summary

**Local AI Factory** is an open architecture proposal for a **local-first, governed multi-agent engineering workbench**. Instead of trapping project context inside ephemeral chat windows or letting multiple AI agents overwrite each other's code, it decouples five core organizational assets:

1. **Knowledge** (Local Obsidian / Markdown LLM Wiki — read via MCP, updated only via human-reviewed diff proposals)
2. **Instructions** (Layered `AGENTS.md` SOPs injected automatically upon task claim)
3. **Tasks & State** (Local SQLite WAL Task Registry with dependencies, leases, and append-only audit events)
4. **Artifacts & Evidence** (Git branches/worktrees and commit SHA verification)
5. **Decisions & Approval** (Independent read-only QC Reviewer + Stage-Gate PASS strictly bound to Commit SHA + Human PM final release)

---

## 為什麼要做這件事？（動機與痛點）

當我們開始同時使用多個 AI 工具（例如 ChatGPT 做規劃、Antigravity / Claude Code 做實作、Codex CLI 做審查）來完成真實專案時，很快會遇到四個結構性瓶頸：

1. **對話視窗失憶**：每次開新分頁或換工具，人類都要重新複製貼上專案背景、規格與目前進度。
2. **多 AI 協作失控**：把多個 AI 塞進同一個聊天室或同一個工作目錄，只會造成搶話、互蓋程式碼、無人負責驗收。
3. **軟約束不可靠**：只靠 Prompt / `AGENTS.md` 口頭拜託 AI「不要改別人的碼、不要自己核准合併」，在長對話下仍會失效。
4. **做完專案沒留下組織記憶**：每次踩坑與修正經驗散落在對話紀錄裡，下一個專案重踩一樣的坑。

**核心解方：把 AI 的「執行能力」與系統的「知識、任務、治理狀態」徹底分離。**

> **AI 可以換，工具可以換，但共同的知識、工單狀態與品質紅線不必跟著換。**

---

## 製造業系統思維對映

我們借鏡成熟的製造業管理架構，將其遷移到 Multi-Agent 開發工作台：

| 傳統製造業管理 | Local AI Factory 對應元件 | 解決的核心問題 |
| :--- | :--- | :--- |
| 知識管理系統（KM） | **Local LLM Wiki（Obsidian Markdown）** | 大家知道什麼？（組織記憶） |
| 標準作業程序（SOP） | **分層 `AGENTS.md`** | 大家應該怎麼做？（行為規範） |
| MES 工單系統 | **SQLite Task Registry + Leases** | 大家現在正在做什麼？（工作協作） |
| 生產人員（作業員） | **Maker Agent**（透過 Maker MCP 插頭） | 認領工單、撰寫程式與測試 |
| 獨立品管（QC） | **Checker / Reviewer Agent**（唯讀 Sandbox + Reviewer MCP） | 獨立稽核，無法竄改 Maker 程式碼 |
| 版本封條 / 批次號 | **Git Commit SHA** | 嚴格鎖定受審版本 |
| 品質放行 | **Stage-Gate PASS + Human Gatekeeper（Human PM）斷路器** | 確認符合要求才准許合併與回寫知識 |
| 系統標準介面 | **Role-Scoped MCP Server** | 統一工具插頭，不綁定單一模型或工具 |

---

## 架構與接力一覽

![Local AI Factory：六大功能層與開源分工全貌](docs/assets/six-layers-build-vs-reuse.jpg)

![Local AI Factory：六步防呆接力閉環與務實落地節奏](docs/assets/six-step-relay-roadmap.jpg)

![Local AI Factory：全場景混血架構與六大實戰分流](docs/assets/multi-scenario-hybrid-blueprint.jpg)

<details>
<summary>展開檢視早期四層技術拓撲原圖</summary>

![本機多 AI 協作架構：四層技術拓撲](docs/assets/architecture-4-layer.jpg)

</details>

### 與既有開源專案（Orca / Cairn / Beads / Open-Orchestrator）的關係

本架構不重複造輪子，而是將外圍執行工具與本專案的「**治理與記憶中樞**」清楚分層：

- **與 Orca（MIT 開源桌面 ADE）高度互補**：Orca 強在「**執行座艙層**」（開 Git Worktree、管多終端、Diff 與網頁預覽）；`local-ai-factory` 專注在「**治理與記憶中樞層**」（共用 Wiki、工單狀態、RBAC/TBAC 防呆插頭、獨立唯讀品管與 SHA 放行）。兩者可直接串接使用，無需自幹桌面 IDE。
- **借鏡 Cairn**：跨 Agent 共用記憶、MCP 存取與來源追溯（Source Receipt），但堅持 **Local-First + Obsidian Markdown**，不將知識強制託管上雲。
- **借鏡 Beads**：結構化工單、前置相依（`depends_on`）與 **「指標交接（Pointer-instead-of-Payload）」**，避免 Markdown 失智症與 Token 爆炸。
- **借鏡 Open-Orchestrator / AgentsRoom**：預留 **Git Worktree** 隔離欄位，支援未來多 Agent 平行施工降低衝突。
- **借鏡 MCP Gateway 最佳實踐**：在 `tools/list` 階段依角色過濾工具（UX 防誤用），並在**每次 `tools/call` 於伺服端強制驗證 RBAC + TBAC（含 Lease Fencing）**。
- **核心差異化（護城河）**：強制 **Maker / Read-Only Reviewer 分離**（由 CLI Read-Only Sandbox + Out-of-Worktree Root of Trust 共同落實）、以及 **PASS 嚴格綁定乾淨工作樹之 Commit SHA（各放行點即時重查，SHA 變動即失效重審）**。

![品管關卡嚴格隔離實作與審查](docs/assets/comic-qc-sha-gate.jpg)

---

## 文件導覽

| 文件 | 內容重點 | 建議閱讀時間 |
| :--- | :--- | :---: |
| **[comic-guide.md](docs/comic-guide.md)** | **📖 2 分鐘漫畫版手冊（《部長整頓失控 AI 大作戰》）**：12 頁全彩圖文，一路往下滑秒懂全 6 冊系列 | 2 分鐘 |
| **[01-prd.md](docs/01-prd.md)** | 動機、使用者故事、核心功能需求、**Non-Goals（刻意不做什麼）**、三條治理紅線 | 5 分鐘 |
| **[02-architecture.md](docs/02-architecture.md)** | 現況（As-Is）既有模組整合、可擴充四層架構（To-Be）、RBAC/TBAC 矩陣、5 張 SQLite 核心表與 MCP 介面 | 8 分鐘 |
| **[03-roadmap.md](docs/03-roadmap.md)** | Phase 0–3 漸進落地路線圖、每階段驗收標準（DoD）與 Windows/Client 風險控管 | 4 分鐘 |
| **[04-threat-model.md](docs/04-threat-model.md)** | **威脅模型與信任邊界**：誠實界定防什麼／不防什麼、四條信任邊界與 SSOT 分工 | 5 分鐘 |
| **[05-modular-build-vs-reuse.md](docs/05-modular-build-vs-reuse.md)** | **六大功能層與開源借用／自建分工**：六角微核心、Orca 互補定位與 Phase 1 精簡自寫範圍（~1,500 行 TS） | 5 分鐘 |
| **[06-multi-scenario-blueprint.md](docs/06-multi-scenario-blueprint.md)** | **全場景混血架構與六大實戰案例**：三通道分流（本機 / GAS Pull / 雲端外勤）、三段式煞車與 LINE × Muse 雙代理訂機票案例 | 5 分鐘 |
| **[reviews/01-codex-rfc-review.md](docs/reviews/01-codex-rfc-review.md)** | **雙 AI 審閱實例**：Codex CLI（`read-only` 沙箱）對 `v0.1-rfc` 的獨立技術審閱紀錄 | 4 分鐘 |

---

## 徵求社群回饋（Open Questions）

在我們正式進入 Phase 1 實作前，特別想聽聽大家對以下幾個設計抉擇的實戰意見：

1. **狀態儲存選擇**：單機多 Agent 工單狀態，大家更偏好 **SQLite（WAL 模式）** 還是像 Beads 的 **Git-backed JSONL**？在跨工具併發與除錯上各自有哪些痛點？
2. **RBAC + TBAC 的落點**：針對個人／小團隊本機工作台，把 Role-Scoped `tools/list` 過濾與 Lease 檢查直接做在**單體 MCP Server 內**，還是拆成獨立 **MCP Gateway** 比較合理？
3. **Windows 原生環境實戰**：在 Windows（PowerShell）下同時操作 `git worktree`、SQLite WAL 與多個 MCP `stdio` / `Streamable HTTP` 連線，有沒有大家踩過的雷？
4. **交接節奏（Pull vs. Push）**：第一版先走「人類控制節奏、Agent 主動領單（Pull）」，還是「Maker 提交後自動觸發唯讀 Reviewer CLI（半自動 Push）」會更實用？
5. **知識回寫機制**：透過 `wiki_propose` 產出 Diff 草稿、強制人類核准後才寫回 Obsidian，這個斷路器會不會在日常開發中造成過高摩擦？有沒有更順手的粒度設計？

歡迎直接開 Issue 或在 Discussions 留言指教！
