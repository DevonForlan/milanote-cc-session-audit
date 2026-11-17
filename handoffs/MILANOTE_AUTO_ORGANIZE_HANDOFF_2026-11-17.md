# Milanote Auto Organize｜跨對話交接文件
更新：2026-11-17（Asia/Taipei）
來源：本 ChatGPT 對話之需求／決策、Milanote Issue #1，以及 CC 全域 Conversation Logger。此文件用於下一個 ChatGPT 對話接續研究、追蹤與指派 CC；**不能把本文件視為對 CC 本機當下檔案的即時檢查結果**。

## 0. 一頁摘要（先讀）
- **終極產品目標**：使用者只需要把截圖、技術筆記、檔案、操作流程放進 Milanote，系統便能自動偵測新增／變更，擷取內容，分析 OCR/相似圖/Topic/SOP/新舊與錯誤版本，產生安全 move plan，把**高信心**項目整理回 Milanote，驗證成功並可 rollback，更新本機知識庫；理想狀態是定期自動執行，至少要一鍵完成從 Milanote scan 開始的完整流程。
- **不是**只要 ZIP→OCR→CSV；這是先前已完成的中間層，不能冒充最終目標。
- **已驗證**：本機 ZIP 增量分析、state/manifest/resume、無變更跳過 OCR；Milanote UI 掃描取得基準 199 boards／2823 items，下一次 2823 UNCHANGED、0 NEW（約 35.7 秒）；UI DOM item ID 在測試卡片移動後保持不變。
- **尚未驗收**：可靠的批次 move/restore/rollback、端到端從 Milanote 新增資料到自動整理及增量更新、排程／持續運作、真實資料高信心整理。
- **最後一次已見 CC logger**：2026-11-17 10:06:42 +08:00，session `23e946d9-edf8-4fb9-9046-a77ea4a35475`，`working`、`assistant_complete=false`，最近出現 `API Error: Connection lost mid-response`。**此狀態可能只是最後一次 logger 寫入，不等於 CC 此刻仍在執行**。新對話先重新查證。
- **最新 Issue 功能需求**：[Auto Organize 完整規格](https://github.com/DevonForlan/milanote-cc-session-audit/issues/1#issuecomment-6908363372)；**本交接文件新增補全高信心整理政策**（先前只在 ChatGPT 回答、尚未正式貼入 Issue）。
- **安全原則**：任何真正內容的移動，都先要有穩定 item identity、可靠 source/target mapping、成功的真實 UI move+restore 重複測試與驗證；不永久刪除／覆寫；只有高信心、可還原項目可自動搬；不能因使用者想一次完成就跳過這些條件。

## 1. 專案入口與事實來源
- 需求／工作單： https://github.com/DevonForlan/milanote-cc-session-audit/issues/1
- 最新目標需求： https://github.com/DevonForlan/milanote-cc-session-audit/issues/1#issuecomment-6908363372
- 上一輪一口氣完成端到端要求： https://github.com/DevonForlan/milanote-cc-session-audit/issues/1#issuecomment-6888486148
- CC 已發布的最後彙總 #5： https://github.com/DevonForlan/milanote-cc-session-audit/issues/1#issuecomment-6888871752（2026-11-15；**比 11/17 logger 舊**）
- 全域 logger Repo： https://github.com/DevonForlan/claude-conversation-logs
- 全域索引：`projects.json`，找 `project_safe=milanote-3fb634`，依 `latest_log` 和 `metadata.json` 讀最新；不能僅依 commit search 搜尋結果判定最新對話。
- 11/17 已查到的 log：`logs/milanote-3fb634/23e946d9-edf8-4fb9-9046-a77ea4a35475/conversation.md`
- 建議新對話使用 GitHub connector 即時重新讀 projects.json、最新 session metadata+conversation tail 與 Issue #1 最新留言；若 log 與 Issue 互相矛盾，以時間與實際證據區分，不把需求當成果。

## 2. 使用者需求與邊界
### 2.1 使用者想怎麼操作
最終體驗：
```text
使用者新增內容到 Milanote
→ change detection: NEW / CHANGED / MOVED / REMOVED / UNCHANGED
→ 自動取得必要內容（UI/官方匯出；避免多餘重載）
→ OCR + 圖像分析 + 動態 Topic Discovery
→ SOP 分組/步驟推定 + 新舊/成功/失敗/重複判斷
→ 產生帶 evidence 與 confidence 的整理計畫
→ 高信心且 rollback verified 的項目自動整理回 Milanote
→ post-move verification + audit log + rollback
→ 更新 Knowledge Base / state / manifest / summary
```
初期可一鍵啟動，但「手動先下載 ZIP 再放 exports」不能是日常必要流程；長遠再評估 Windows Task Scheduler 自動執行與登入失效後恢復。登入／MFA/CAPTCHA 只需要 Owner 完成身份步驟。

### 2.2 Topic Discovery
- 不得把 LDAP、TLS/CA、MongoDB、Oracle 等範例當固定的分類白名單；用所有實際資料做動態主題發現。
- 理想層級：技術領域 → 系統／產品 → 作業類型 → SOP → 步驟／狀態 → 截圖。
- 啟發式的 `FINAL_CANDIDATE` 不能等同「已驗證正確且可以搬」。錯誤截圖可能是有價值的 Troubleshooting evidence，不能一律歸垃圾。
- 無法高信心辨識的圖片列 `UNCERTAIN/NEEDS_REVIEW`，繼續處理其他內容。

### 2.3 自主執行與安全
- 一般工程問題（缺套件、逾時、ZIP 無階層、單板匯出失敗、辨識不確定）由 CC 自行重試、替代、建立 state、跳過單項繼續；不要反覆詢問 Owner。
- 需要 Owner 的少數事項：登入／MFA／CAPTCHA、只有 Owner 能給的存取權、已證實必須人工取得的 Email 下載連結、不可逆操作。
- **不是所有問題都可無條件繞過**：不呼叫 Milanote 未公開內部 API、不解析 WebSocket 來繞過 UI、不規避保護；不得假定權限或外部信箱授權。
- GitHub repo 和 logger 維持 Public（使用者已明確選擇），Issue 只放脫敏摘要、規格與統計；不放原始截圖、完整 OCR、cookies、密碼／token／私鑰／憑證。敏感內容以 item-level 隔離，不停止整個專案。
- 禁止未經驗證大量搬移；無法保證 rollback 的項目不得自動 MOVE。Milanote 內容不永久刪除、不覆寫。

## 3. 已完成成果（依 11/15 彙總與 11/17 logger）
### 3.1 ZIP／本機分析引擎：已實測
位置：`C:\Users\devon.tseng\Desktop\個人\milanote\research\phase1\`
- 主入口：`sync/run_full_sync.ps1` → `sync/sync_milanote_sop.py`
- 持久輸出：`sync_state.json`、`export_manifest.jsonl`、`analysis_state.json`、`logs/sync.log`、`SUMMARY.md`（均在 sync 相關工作路徑下）
- Run 1：34 ZIP，32 primary + 2 duplicate ZIP。
- Run 2（資料不變）：34 unchanged，約 0.4 秒，OCR 0 次，KB 無重建。
- Run 3（加入本機測試 ZIP）：只分析 1 張新增圖片；移除測試 ZIP 後 state/analysis 自動剔除。
- 11/15 baseline：339 筆圖片紀錄；102 筆 SHA-256 duplicate（約 99 筆來自同一個白板被重複匯出，**不能解讀為 102 張不同原始卡片在 Milanote 重複**）；16 個主題；標記 SUPPORTING 132、FINAL_CANDIDATE 6、FAILED_STATE 34、UNCERTAIN 65、DUPLICATE 102。這些分類是低到中信心啟發式，不是人工／正式 SOP 正確性確認。
- 已產出 12 個主要交付文件於 `data/kb/`：`DISCOVERED_TOPICS.md`、`TOPIC_TAXONOMY.md`、`SOP_GROUPS.csv`、`SOP_CANDIDATE_SCREENSHOTS.csv`、`OUTDATED_SCREENSHOTS.csv`、`FAILED_OR_WRONG_SCREENSHOTS.csv`、`UNCERTAIN_SCREENSHOTS.csv`、`DUPLICATE_GROUPS.csv`、`SOP_GAPS.md`、`BOARD_FILE_MAPPING.csv`、`BOARD_HIERARCHY.json`、`RESTORE_MAPPING.csv`；另有 `MERGE_LOG.txt`。
- 初期跨板合併過度，已改成同時滿足 OCR keyword Jaccard ≥0.18 與 near-image fraction ≥0.15 才自動合併；當次 0 自動合併，其他為 merge candidates。

### 3.2 Milanote UI 全量掃描／Change Detection：基本可用
在 11/16～11/17 新增：
- `sync/mn_driver.py`：使用獨立 Python Playwright + 專用 Chrome profile 驅動 Milanote UI
- `sync/mn_scan.py`：掃描與 item 差異追蹤
- `sync/mn_selftest.py`：create/move/restore rollback 測試
- `sync/mn_organize.py`：organize planner/engine 雛形
- `sync/milanote_auto.py`：整合入口雛形

證據：
- 第一段建立基準：NEW=2020，後續補掃 NEW=803 + UNCHANGED=2020，共 2823。
- 2026-11-17 08:57：199 boards／2823 items 基準掃描完成（原先 NEW=803、UNCHANGED=2020）。
- 2026-11-17 09:00：再次掃描 `NEW=0, CHANGED=0, MOVED=0, REMOVED=0, UNCHANGED=2823`；約 35.7 秒。
- Milanote DOM 上有 `el-<id>`，在測試 move 後同一 item id 可保持不變，適合 item identity 基礎；**尚須證明重載、跨次掃描與所有 item 類型都可靠**。
- 已能用既有授權的專用 Chrome profile 掃描，不直接取用 cookie。
- 注意：No-change Test A 通過**不代表** NEW→OCR→分類→MOVE→restore→commit 端到端全部通過。

### 3.3 Move／Rollback：尚未通過驗收
- 已建立 `_AUTO_ORGANIZE_TEST` 專用測試板與 B_Target / C_Review 等子板，測試 UI cut/paste、move-back、trash restore。
- 部分單次 move 成功且能重載後看見；同一 item ID 曾保持不變。
- 多輪測試曾出現 **8/10 成功**，後續有一輪 **0/10**，涉及 target board 判定、UI paste/verify、掃描與誤送 Trash；不能視為穩定。
- 已找到 UI `data-key=restoreFromTrash` 並成功恢復部分被誤送垃圾桶的測試 items/boards；但是「曾成功點擊還原」≠「多輪自動 rollback 驗收通過」。如測試中有殘留或 board 異動，先做測試區狀態核對。
- 先前 11/15 回滾測試曾把一張空白測試卡誤放到非測試白板 Unsorted，CC 將自己那張卡放入 Trash，卡片數由 8 恢復 7，已於 Issue #1 #5 揭露。
- **未有可證明的真實內容高信心批次整理成功**，請勿宣稱 Auto Organize 已可正式無人值守使用。

### 3.4 最後的技術狀態（需新對話重新驗證）
- 11/17 08:50 使用者對 CC 說「請繼續」。
- 11/17 09:00 無變更掃描通過。
- 11/17 09:02 起開始 5／8／10 輪 rollback 測試及修正 `mn_driver.py`。
- 11/17 09:34 CC 最後一則可讀輸出為 `API Error: Connection lost mid-response. The response above may be incomplete.`
- 全域 logger `metadata.json` 最後更新 11/17 10:06:42，`status=working` 但 `assistant_complete=false`、無 `stop_seen`；**不可將 working 視為無條件仍有程序在背景正常運作**。
- GitHub Issue #1 最後已見評論仍是 11/16 Owner 功能需求；11/17 的實作進度主要在 logger，尚未見 CC 貼新彙總留言。

## 4. 尚未完成事項與真正風險
1. **優先 P0**：確定測試 board／trash 的真實狀態，防止之前失敗操作殘留；修復 `mn_driver.py` 的 board target navigation、cut/paste、item identity verify、restore，達成連續可靠測試（含跨重載、故意失敗、rollback、沒有其他 board 被動到），附 machine-readable evidence。
2. **P0**：完成安全的 `--auto-organize`，從 Milanote scan→new/changed→取得內容→分類→plan→preflight→高信心 move→verify→state commit；失敗時 rollback。禁止拿現有啟發式 `FINAL_CANDIDATE` 當作高信心搬移的唯一判準。
3. **P0**：驗證 Test B（新增測試卡／圖、只處理它）、Test C（修改內容）、Test D（強制 move 失敗並回復）、Test E（重跑 unchanged/無重複副作用），並確認 UI 掃描與既有 OCR/KB 引擎真有串接。沒有全套 evidence 不可宣稱端到端 Done。
4. **P1**：大型 ZIP 取得與 Email 流程（11/15 報告 9 個大板需帳號信箱連結）、`05-11` 與 `05-15` 同內容疑似錯誤匯出需複查；在不依賴 Owner 手動下載小 ZIP 的前提下完善自動匯出增量。
5. **P1**：真正的 SOP 分類品質：現有 6 FINAL_CANDIDATE 和 65 UNCERTAIN 仍低信心，需更多內容證據／步驟關聯；修正 102 duplicates 的重複匯出污染問題；SOP 舊版與失敗畫面應與 troubleshooting 區分。
6. **P1**：排程（Windows Task Scheduler）與長時間登入 session；若必須 MFA／Email 不宜無人值守死循環。至少實現「一鍵從 Milanote 全流程」，再評估排程。
7. **P1**：建立固定 logs / change audit / restore mapping / dry-run，測試異常後不污染基準 scan state，避免將部分掃描結果誤判成 `REMOVED`。
8. **依政策略過**：部分個資／憑證等項目不送公開 GitHub；如有缺乏權限的內容列明最小人工接力。不要自行把原始素材加入 Public repo。

## 5. 高信心自動整理政策（本對話已定義；此處正式納入交接）
**核心原則**：高信心不只是分類的 LLM 分數；同時要求 **item 身分、內容分類、版本／流程狀態、操作安全** 全部達標。任一不可驗證就不自動 MOVE。

### 5.1 硬性門檻（全部 AND）
- `reliable_item_identity=true`：DOM item ID 可跨掃描與 move 再定位，source board/path + content fingerprint 可雙重確認，沒有 ambiguous match。
- `topic_confidence >= 0.85` 且 `sop_confidence >= 0.85`：兩種以上獨立證據，至少一種來自內容（OCR／UI／command/config signature）；不能只靠板名、檔名或單一相似圖。**0.85 是初始政策門檻，不是已校準機率；需要測試資料集校準 precision。**
- `conflict=false`：沒有多個 SOP 高度匹配、產品／版本衝突、前後步驟矛盾、testing vs production 無法區分等。
- `version_state_sufficient=true`：若要移進正式 SOP、OLD/FAILED archive，必須有足夠版本／正確性／用途證據；只有內容分類成功不代表是最新正確畫面。
- `safe_target=true`：目標板和目標區存在或可安全新建，可重新定位。
- `rollback_verified=true`：該類型操作已經反覆測過；有來源位置、前後 fingerprint、transaction journal 與可復原驗證。
- `preflight_ok=true`：source 尚存在、source checksum/fingerprint 未變、target 合法、分數依最新 state 重算仍過門檻。
- `post_move_verifiable=true`：移後能確認同一 item 在預期目標、原位置不再有該 item、內容未變。

**分類信心與搬移安全分開計算**：欄位至少 `topic_confidence`、`sop_confidence`、`classification_evidence`、`move_safety_pass`、`auto_organize_decision`；不得把 `FINAL_CANDIDATE` 當 `AUTO_MOVE`。

### 5.2 信心分層與動作
- 高：`>=0.85` 且硬性門檻全部達標 → 可自動整理到正式 SOP（先小批驗證）。
- 中：`0.65–0.849` → 只建立 review proposal；**預設原位不動**，即使 Review 目的地有選項也需先滿足可靠 rollback。
- 低：`<0.65` 或有衝突／缺身分／缺 rollback → `UNCERTAIN`，不移動、只記錄。
- `FAILED_STATE`：可能是排障 SOP 有用證據，可歸 `Troubleshooting`；不得只因 Error 就移到無價值 Failed archive。
- `OLD_VERSION`：需有明確 superseded/version/config diff/時間關係等證據，不能因 UI 看起來較舊就自動 archive。
- `DUPLICATE`：SHA-256 完全相同可以標記，但要區分「同一白板 ZIP 重複匯出」與「Milanote 原始多張卡真的重複」，**不能因 ZIP-level duplicate 而搬任何卡片**。near duplicate 須 pixel/OCR/版本等複核。不永久刪除。
- 批次起始最多 5 個，連續安全通過再擴至 10/20；任何 target/identity/rollback 異常立即暫停 write phase，scan/analysis 可繼續。
- 交易流程：snapshot → preflight → move → verify → commit；失敗 rollback 該批並留完整 audit log。若 rollback 失敗則隔離待修復，不得繼續碰相關 board。

### 5.3 新交接的特別修正
- 預設 `medium` 不移動原始內容；避免「移到 Review」本身也是高風險 MOVE。
- 若無可靠完整位置還原能力，不能僅以有 `RESTORE_MAPPING.csv` 宣稱 rollback verified。
- `0.85` 不應被解讀成真正 85% 統計準確率；需人工標註小型 validation set 才能估 precision/recall。
- 避免把截圖「含 error 字樣」直接等同失敗版本：它可能是專門說明如何排障的正式 SOP 圖片。

## 6. 下一個 ChatGPT 對話的建議行動
1. **先以 GitHub connector 查最新進度**：直接看 `claude-conversation-logs/projects.json` → Milanote 最新 session metadata/log tail、再看 Issue #1 comments。避免將舊的 `working` 當最新進度；對比 P0/P1 是否已完成。
2. **把本文件第 5 節高信心政策補到 Issue #1**，以最新 Owner 授權的「安全自動移動」規則要求 CC 實作；不要只引用之前的聊天內容。
3. 對 CC 發一則**完整、可一次執行**的接續指示：先恢復 11/17 連線中斷的狀態、先驗證測試資料無殘留與 restore，再修 move、做 Test B/C/D/E、串起真正 end-to-end、最後產出證據與 issue 回報；不要在每個小步停下問。
4. 驗收使用「具體 test log / before-after item ID / board IDs / counts / rollback result / no-change metrics」；未達驗收則清楚列出 blocker 與已試方案，不能宣稱已可日常全自動整理。
5. 如果 CC 需要你登入/MFA/取 Email link，明確說哪一個最小人工動作；其他 P0 開發應繼續。

## 7. 給下一個對話的讀取指示
- 先讀本文件全文，視為「截至 2026-11-17 的研究與需求 baseline」；不是最新執行 state 的替代品。
- 再即時查最新 GitHub logger + Issue #1；新資料可更正本文件，請標清 VERIFIED / PARTIAL / UNVERIFIED / UNKNOWN。
- 不重做已有的 OCR/ZIP 增量分析，也不重做已通過的 Test A；優先針對 rollback、可恢復 move、Test B/C/D/E 以及端到端自動整理。
- 下一個對話可直接協助更新 Issue #1 與產生給 CC 的指示，實際本機操作由 CC 執行。
