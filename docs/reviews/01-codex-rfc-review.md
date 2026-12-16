# RFC Review #01 — 獨立唯讀技術審閱報告（Codex CLI）

- **審查對象**：`local-ai-factory` RFC `v0.1-rfc`（Commit `0b3b867`）
- **審查者**：Codex CLI（`codex-cli 0.171.0` / `gpt-6-sol`，執行於 `--sandbox read-only --ephemeral` 獨立唯讀環境）
- **目的**：在動工寫碼前，以本專案倡導的「Maker × 獨立唯讀 Checker」模式對公開 RFC 進行壓力測試，找出安全假設過強與實作盲點。

---

## 總評

**方向對，安全宣稱比目前設計成熟。**  
這份 repo 仍是 RFC，沒有實作可驗證；以下評的是文件中的架構與驗收標準。最需要修正的是把「工具介面防呆」寫成「不可繞過的權限邊界」。

---

## 1. 架構亮點

- **將知識、工單、程式產物與放行決策分開**，能解決跨 Agent 交接時的上下文流失與責任不清。保留 Task ID 指標交接、事件紀錄和人類最終放行。（見 [README.md](../../README.md)）
- **審查結果綁定精確 Commit SHA** 是必要的；新版提交不得繼承舊 PASS。Out-of-Worktree Runner 也應維持獨立信任根。（見 [01-prd.md](../01-prd.md)）
- **先做本機單體與人工 Pull 流程**合理，能先驗證交接和退件閉環，再承擔自動喚醒的複雜度。（見 [03-roadmap.md](../03-roadmap.md)）

---

## 2. 架構盲點與實作風險

1. **`tools/list` 是呈現控制，不是授權。**  
   Client 可能快取工具列表，且呼叫者仍可直接送 `tools/call`；每次呼叫都要在 Server 端重新驗證。Claude Code、Codex、Antigravity 各有自己的 MCP 設定與終端機權限，Agent 若同時能讀寫 repo、SQLite、Wiki 或角色 token，便可繞過整個 MCP。固定角色設定檔只能減少誤用，不能證明隔離。
2. **Actor 與 Session 身分尚未可信。**  
   `caller_session_id === lease.holder_session_id`、`reviewer_actor !== last_submitter_actor` 只在身分不可自報、token 不共用且不落入 Agent 可讀檔案時才有意義。需定義 stdio 每次啟動如何綁角色、HTTP 如何驗證，以及 PM CLI 與 Agent 是否同一 OS 使用者。
3. **狀態機缺少原子轉移規則。**  
   Lease 到期後舊 Maker 提交、續約與新 Maker 搶單、雙 Reviewer 同時 PASS/FAIL、PM 放行與新提交競跑，都需用交易內的條件更新及單調遞增的 `lease_generation`（Fencing Token）拒絕舊請求。`busy_timeout` 只處理鎖等待，不處理這些邏輯競態。`depends_on_json` 也需定義跨專案參照、循環依賴與前置工單被撤銷後的處置。
4. **SHA「存在」不足以證明受審內容。**  
   須驗證 SHA 是指定 repo、指定分支當下的候選 HEAD，工作樹是否乾淨，Runner 實際檢查的 tree 與回報 SHA 是否一致。`STALE` 不能只靠「偵測到新 Commit」的背景時機；`review_submit`、PM 放行及合併前都要即時重查。合併若採 squash／rebase，還需明定如何核對已審 tree。
5. **兩個既有 Adapter 的契約仍空白。**  
   Wiki 要處理 Obsidian 同步衝突、檔案改名與引用失效、提案核准前原文已變更；Runner 要處理報告格式、版本、失敗／逾時、證據來源與重跑去重。「正式結果」究竟以 Runner、GitHub PR 還是 SQLite 為準，文件同時稱納管與 SSOT，尚未說清。
6. **Phase 1 的唯讀審查承諾與時程矛盾。**  
   Phase 1 要驗收「唯讀 FAIL」，但 Out-of-Worktree 整合和 Worktree 隔離排在 Phase 2。若 Phase 1 Reviewer 仍有一般終端機和 Maker 目錄寫入權，不能稱獨立唯讀品管。
7. **Windows 風險不止 `SQLITE_BUSY`。**  
   雲端同步資料夾（如 OneDrive）、Windows Defender、長路徑／空白路徑、PowerShell 引號、Git worktree 檔案占用，以及 SQLite 的 `-wal`／`-shm` 檔案，都可能影響穩定性。DB 與 Runner 工作目錄應放在非同步的本機目錄；Windows 要列為實測平台，而非只寫「WAL + timeout」。

---

## 3. 公開 RFC 文件改進建議

- 把「**不可竄改事件流**」、「**Commit SHA 不可偽造**」、「**任何一行改動即自動作廢**」、「**零衝突**」、「**100% 攔截**」改成可檢驗的有限承諾。普通 SQLite 表可由有檔案權限者修改；commit SHA 也不涵蓋未提交修改。
- 新增一頁 **威脅模型與信任邊界**：保護哪些資產、信任哪些本機使用者／程序、Agent 可用哪些非 MCP 工具、token 如何保管、哪些攻擊明確不防。
- 新增 **狀態轉移表與不變條件**、Lease fencing 規則、SHA／tree 驗證時點、失敗恢復流程，以及 Wiki／Runner Adapter 的輸入輸出契約。
- 提供真實 Client 的最小設定與相容性測試矩陣：工具列表快取、角色切換、直接呼叫被隱藏工具、斷線重連、同時使用終端機。不要先宣稱「任何支援 MCP 的工具配發 Profile 即可上工」。

---

## 4. 優先修正清單（Codex 建議）

| 優先級 | 必做事項 | `v0.2-rfc` 處置狀態 |
| :--- | :--- | :---: |
| **P0：開工前** | 定義威脅模型與 OS／MCP 邊界；決定 Phase 1 如何實現真正唯讀 Reviewer；寫出原子狀態轉移、Lease fencing、各放行點的即時 SHA／tree 驗證規格；降低 RFC 的絕對安全宣稱。 | ✅ 已納入 `v0.2-rfc`（見 [04-threat-model.md](../04-threat-model.md) 與修訂版 `01`–`03`） |
| **P1：Phase 1** | 對主流 Client 做越權實測；以交易和條件更新處理併發；測 Lease 到期舊 Maker 提交、雙審查與 SHA 競跑；定義 Wiki 提案版本衝突及 Runner 證據格式；在非同步本機目錄跑 Windows 壓力測試。 | 📋 已列入 [03-roadmap.md](../03-roadmap.md) Phase 1 DoD |
| **P2：後續** | Worktree 自動清理、事件自動喚醒、看板與 Tunnel；待 Phase 1 邊界可驗證後再開放。 | 📋 維持 Phase 2–3 |
