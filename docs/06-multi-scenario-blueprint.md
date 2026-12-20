# 06 — 全場景混血架構與六大實戰案例（Multi-Scenario Blueprint）

> **版本**：v0.4-rfc  
> **定位**：說明如何以**同一套六大功能層與三段式治理煞車**，在不重複造輪子、不犧牲資料主權的前提下，從「軟體開發」自然延伸到「多 AI 腦力激盪、GAS 報名對帳、一般雜事、機敏文件、以及 LINE × Muse 雙代理訂機票」等六大真實場景。
>
> **範圍紀律提醒**：本文件展現的是底盤的通用延伸能力；**Phase 1 實作仍嚴格聚焦於原本的 ~1,500 行 L4 治理微核心與寫碼／Wiki 閉環**（見 [05-modular-build-vs-reuse.md](05-modular-build-vs-reuse.md)），不因多場景願景而膨脹 V1 開發量。

![Local AI Factory：全場景混血架構與六大實戰分流](assets/multi-scenario-hybrid-blueprint.jpg)

---

## 1. 整合後的「全場景六層架構」（本機主權 × 雲端外勤混血版）

將 **GAS 私有佇列（Pull 模式，免開外網洞）**、**Orca 雙模式（產線 Worktree / 智囊賽馬）** 與 **Meta Muse（L0 雲端秘書 / L6 雲端研究工具 / L2 受控執行）** 納入後，完整架構如下：

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Layer 0：外部觸發與通道分流層（依資料敏感度選通道，絕不混用）                  │
│  • 通道 A [本機直連 / 零外網]       → 軟體開發、機敏事務、深度 Brainstorming   │
│  • 通道 B [LINE → GAS/Sheet Pull]  → 登山社對帳、訂機票核准、非同步工單       │
│  • 通道 C [Orca Cloud / Muse 雲端] → 僅限公開／低敏一般事務（免開電腦也能跑） │
├──────────────────────────────────────────────────────────────────────────────┤
│ Layer 1：人類決策與斷路器層（Human Control Plane）                            │
│  [ Orca UI ]（Diff/預覽）  [ pm-cli ]（開單/SHA放行）  [ LINE 私訊核准 / OTP ] │
├──────────────────────────────────────────────────────────────────────────────┤
│ Layer 2：執行座艙與隔離層（本機 Orca ＋ 雲端受控執行）                         │
│  • 本機產線：Orca Worktree ＋ agy (Maker) × codex -s read-only (Reviewer)     │
│  • 本機智囊：Orca 賽馬（Race）＋ 角色 Skills（發散 / 毒舌 / 落地）             │
│  • 雲端分工：Muse 1（無帳號唯讀偵察）≠ Muse 2（帶帳號受控執行，核准才啟動）    │
├──────────────────────────────────────────────────────────────────────────────┤
│ Layer 3：協議與防呆入口層（Role-Scoped MCP Server）                           │
│  • tools/list 呈現過濾 ＋ 每次 tools/call 伺服端強驗 RBAC + TBAC（不可自報）   │
├──────────────────────────────────────────────────────────────────────────────┤
│ Layer 4：治理微核心層（三段式煞車：同一套紅線通吃程式與生活交易）               │
│  • Level 0（全自動）：公開資訊整理／草稿，免卡關                               │
│  • Level 1（輕煞車）：回傳 Diff/摘要 → LINE 或 CLI 回 OK 才對外送出           │
│  • Level 2（硬紅線）：角色隔離 ＋ 綁定不可變快照（Commit SHA 或 報價上限）     │
│                       ＋ 漂移即 STALE 暫停 ＋ 人類最終斷路器（Merge / OTP）   │
├──────────────────────────────────────────────────────────────────────────────┤
│ Layer 5：事件匯流排與自動化外掛層（EventEmitter + Observer Plugins）           │
│  [ gas-poller (Pull) ]  [ line-approver ]  [ wiki-lesson-prompt ]             │
├──────────────────────────────────────────────────────────────────────────────┤
│ Layer 6：持久化與外掛工具轉接層（資料主權留本機，雲端僅單向委派）               │
│  • 本機資產：[ SQLite (%LOCALAPPDATA%) ] [ Obsidian LLM Wiki ] [ AGENTS.md ]   │
│             [ Out-of-Worktree Stage-Gate Runner ]                             │
│  • 雲端工具：[ muse-mcp (單向委派公開網頁研究，不開放區網與硬碟存取) ]          │
└──────────────────────────────────────────────────────────────────────────────┘
```

### 兩個關鍵的資料主權設計
1. **為什麼用 `LINE → GAS + Google Sheet → 本機 Pull` 取代第三方 Webhook？**
   - 訊息只經過 LINE 與使用者自己的 Google 帳號，**不經過第三方 AI 雲端伺服器留存**。
   - 本機電腦完全**不需要開外網埠或掛 Tunnel**，躲在區網內主動輪詢拉單即可，且**電腦關機也不漏單**。
2. **為什麼把雲端代理（如 Meta Muse）放在 L0（生活秘書）或 L6（Outbound 研究工具）？**
   - 公開網頁研究、比價、盯公告交給雲端 VM 跑，白嫖雲端算力且免開本機電腦；
   - 本機透過 `muse-mcp` **單向出公開題、收回純文字摘要**，雲端代理永遠看不到本機硬碟、SQLite 或 Obsidian 機敏知識。

---

## 2. 六大場景實戰對應表（統一編號 S1–S6）

| 使用場景 | 入口通道（L0） | 執行方式（L2 / L6） | 治理煞車等級（L4） | 防呆與資料安全邊界 | 知識沉澱（L6） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **S1. 軟體開發** | **通道 A**（本機直連） | **Orca 產線**：`agy` (Maker) × `codex -s read-only` (Checker / Reviewer)；可透過 L6 `muse-mcp` 查公開文件 | **Level 2 硬紅線**<br>Stage-Gate ＋ 唯讀審查 ＋ 乾淨 HEAD/Tree SHA 放行 | 程式碼與 SQLite 100% 留本機（非 OneDrive），GitHub PR 放行；雲端代理不碰 Repo | 踩坑經驗經 `wiki_propose` 核准寫回 Obsidian |
| **S2. Brainstorming**<br>（多 AI 腦力激盪） | **通道 A**（本機直連） | **已實測驗證**（[ai-factory-multi-lens-brainstorm](https://github.com/TaylorShiehUSI/ai-factory-multi-lens-brainstorm)）：公開市調（Muse / 網路檢索）→ **Orca 智囊**：同份 `BRIEF.md` 開 3 Worktree **賽馬盲測** ＋ 角色卡（發散 / 唯讀 Codex 毒舌評論 / 落地） | **Level 1 輕煞車**<br>逐行 Diff 比較衝突，收斂 `DECISION.md`，Git 版控保留每輪思路 | 純 Markdown 留本機，徹底反從眾；可隨時回溯舊版點子 | 勝出方案與「淘汰原因」採單向 Append-Only 寫回 Obsidian Wiki（已實測打通） |
| **S3. 登山社對帳**<br>（LINE 報名付費） | **通道 B**<br>LINE → **GAS + Sheet** → 本機 Pull | 本機腳本對帳（選配 `agy` 處理模糊暱稱）；L0/L6 Muse 可背景盯公開入山／氣象公告 | **Level 1 輕煞車**<br>自動比對產表；異常或對外通知前私訊 PM 確認 | **不經第三方 AI 雲端、免開外網 Tunnel**；LINE 僅傳後五碼／序號，完整個資留本機，關機不漏單 | 邊界規則（如暱稱去空白）寫回 Wiki |
| **S4. 處理一般事務**<br>（摘要、翻譯、比價） | **通道 C**（Muse 雲端／Orca Cloud）或 **通道 B** | **Muse 當 L0 雲端秘書**（或 Orca 常駐 Bot）背景自動處理 | **Level 0 全自動**（草稿／個人整理）<br>**Level 1 輕煞車**（需對外發群組時） | 僅處理公開／低敏資訊；家裡電腦關機也能跑 | 常用模板存為 Skill 或個人筆記 |
| **S5. 處理機敏事務**<br>（公司文件、報價、財務） | **通道 A**（嚴格本機直連） | **已實機驗證**（[ai-factory-local-reviewer](https://github.com/TaylorShiehUSI/ai-factory-local-reviewer)）：`review-local.ps1 -Mode sensitive` 預設 `restricted` 鎖定本機 loopback Ollama（`LOCAL_OFFLINE`，已實測 `gemma4:e2b` 跑通 `FAIL → STALE → PASS`） | **Level 2 硬紅線**<br>誤送雲端或離線即 **Fail-Closed 直接阻斷**；任一字元改動即透過 `-VerifySeal` 判定 `STALE` 強制重審 | **零字元離開本機**：嚴禁經過任何第三方雲端 Webhook、API 或雲端 VM；執行檔與 `ledger.jsonl` 全鎖 `%LOCALAPPDATA%` | 僅提煉「脫敏後的通用原則／SOP」進 Wiki |
| **S6. 生活交易實戰**<br>（高鐵查票 / 訂機票） | **通道 B**<br>1 對 1 本人白名單 LINE 私訊 → GAS/Sheet（鎖 `POLL_SECRET` + `ALLOWED_USER_IDS`） | **已實測高鐵查票**（[ai-factory-line-orca-thsr](https://github.com/TaylorShiehUSI/ai-factory-line-orca-thsr)）：本機每 4 秒 Pull 查公開時刻表＋早鳥試算推 3 班；進階訂票採雙代理分離（`Muse 1` 無帳號比價 ≠ `Muse 2` 帶帳號填表） | **Level 2 硬紅線（交易版）**<br>高鐵由人類至 **T-EX App** 親自驗證碼與付款；機票核准綁定「方案編號 ＋ 價格上限」，漲價即 `STALE` 暫停 | 不經 Orca Cloud、免開外網 Tunnel、不觸碰驗證碼與信用卡；`Muse` 外掛強制先經唯讀 Codex 體檢並鎖定獨立乾淨 Chrome Profile | 常用站別／航空公司偏好與踩雷紀錄寫回個人 Wiki |

---

## 3. 旗艦交易案例剖析：LINE × Muse 雙代理訂機票

這個案例證明了 `local-ai-factory` 的治理核心並不侷限於寫程式碼，而是通用的 **Human-AI 安全授權模式**：

1. **角色隔離（對應 Maker ≠ Reviewer）**：
   - **`Muse 1`（無帳號・唯讀偵察兵）**：沒有登入態與支付工具，專門逛遍高風險外部訂票網比價；就算遇到惡意網頁 Prompt Injection，也花不了使用者一毛錢。
   - **`Muse 2`（帶帳號・受控執行手）**：只有收到本人白名單 LINE 私訊核准後才啟動。
2. **快照防漂移（對應 Commit SHA 綁定與 `STALE`）**：
   - 人類在 LINE 回覆核准時，綁定「**方案編號 `#F01` ＋ 最高價格上限**」；若 `Muse 2` 進結帳頁發現票價上漲或艙等變動，立即判定為 `STALE` 暫停並回報重審，絕不硬刷。
3. **終極人類斷路器（對應 GitHub PR Merge）**：
   - `Muse 2` 負責完成 95% 繁瑣填表（選班次、乘客資料、聯絡信箱），停在付款驗證頁；最後由使用者在手機收銀行 **3DS / OTP 簡訊** 親自放行，完全杜絕 AI 誤刷與卡號外洩風險。
