---
audience: ai-primary
purpose: reference
status: review
owner: ODA Cyber Konsult
---

# 本機穩定性修正與驗證證據

更新：2026-10-21。已實際修改六組主要穩定性缺陷，完成核准範圍的本機品質驗證與工作樹交付；人工驗收、吞吐後續目標與正式部署仍未完成，不宣告整個系統為已驗收的完善成品。

執行環境為 Codex；瀏覽器操作由實作者以 Playwright 執行，屬可重跑的自動化證據，不是獨立審查或人工 UAT。首次程式獨立審查另由分離的 reasoning context 執行。模型輸出不作確定性保證。

## 範圍與基準

- Jake 於 2026-10-21 回覆「同意」，核准 [修正計畫](../02-design/prototype/local-stability-repair-plan.html) 的六組工作及 16 項完成條件。穩定性契約見 [SRS](../01-specs/SRS_TECHNICAL.md#本機穩定性契約2026-10-21)，功能追溯見 [RTM](../01-specs/RTM.md#本機穩定性補充追溯2026-10-21)。
- 原始程式基準 `21f2ec3`；docs submodule 基準 `bef062ced3f3556b65ad29fb71ca99154f219888`。2026-10-21 驗證時為未提交工作樹，沒有 commit、push 或部署；2026-10-23 提交前核對見末節。
- 保護六角色、三模式、Maker-Checker、審核凍結、來源邏輯刪除、法規版本與聊天 attempt／額度。Google Drive 暫停，報告匯出入口維持關閉。
- 原有 `.gitignore`、三份 `cloudbuild.*.yaml` 與未追蹤 `sonar-project.properties` 為使用者既存變更，本批未改。
- 程式快照清單：`/tmp/oda-stability-20261021-candidate.json`。最後快照119檔，SHA256 `68b8103ea10040d8840cabd7ebb76f9bffa1808e80b21fcd46cf515759d8871d`，計算方式為各來源檔 SHA256 map 的 compact sorted JSON 再做 SHA256。此為最後機器重跑對應的工作樹候選；完整獨立審查基準及後續定向修正另列下段。

## 機器檢查

| 檢查 | 最近結果 | 證據與界線 |
|------|----------|------------|
| NestJS unit | 852 passed、10 skipped | `/tmp/oda-stability-20261021-terminal-api.log`；包括最新 WS 重連及非同步訂閱競爭修正 |
| API E2E | 45 passed | `/tmp/oda-stability-20261021-terminal-e2e.log`；HTTP 契約與替身整合，不代替外部服務驗證 |
| 三前端 | Chatbot 168、Cleaner 172、Admin 158 passed | `/tmp/oda-stability-20261021-terminal-{chatbot,cleaner,admin}.log`；各端 TypeScript 檢查通過 |
| RAG unit／integration | 1070 passed、16 skipped | `/tmp/oda-stability-20261021-terminal-rag.log`；未設定 opt-in 真 DB 測試會跳過，另列下節 |
| data-pipeline | 199 passed | `/tmp/oda-stability-20261021-terminal-pipeline.log` |
| SQL ownership guard | 7 passed | `scripts/prisma-migrate.test.mjs`；包含帶空白逗號的多表 DROP 拒絕；真 DB 邊界另列下節 |
| 建置 | 5/5 success | `/tmp/oda-stability-20261021-terminal-build.log`；使用本次本機 API URL，最新 Chatbot168測試另重跑通過 |
| ESLint | 0 errors、84 warnings | `/tmp/oda-stability-20261021-terminal-lint.log`；含既有警告及新增 SQL lexer 受控正規式警告，未視為零警告 |
| Python mypy | 38 個 tracked／untracked Python 檔通過 | `uv run --locked --with mypy==2.4.0` 暫存工具；`/tmp/oda-stability-20261021-terminal-mypy.log`，未改依賴及 lockfile。原生 diff gate 23檔另通過；補查新檔以免未追蹤檔漏驗 |

RAG 與 data-pipeline 必須依各 package 分開呼叫 pytest；兩個目錄的 `tests` import namespace 相同，合併一次收集會產生 14 個 import error。已改用分開執行取得上述結果，沒有刪除或放寬測試斷言。

首次獨立審查凍結 0 Critical／9 Major：偵測模型降級假成功、Cleaner 子 hook 重綁身分、離線 mutation 目標漂移、晚到歷史回應、搜尋後刪除當前對話、Alembic raw 表自動刪除、SQL 複句穿透、ready 假成功、SSO 身分繞過。九項均已修正並做定向回歸。最後一次全新獨立審查 `/root/final_stability_review` 已完成：119檔SHA256核對一致，核准範圍0 Critical／0 Major／1 Minor。審查候選為 `f96f8256c1fa7a019ecf5e084eda4b2daefd5c88adae8dc808e0e05499fd593f`；Minor是新ownership模組未沿用既有ODA_CONTRACTS_DIR，已裁定為introduced implementation defect、Trace=AC-11/material risk，補指定目錄優先／明確缺失失敗關閉。兩個新測試實際載入獨立安裝目錄及指定不存在目錄，35項ownership測試通過；修正後完成全部14項機器關卡及真PG8例再次重跑，不再開第二輪全域審查；本批未解決Critical／Major／Minor均為0。Docker路徑問題原為靜態推導；本次回歸是實際檔案載入，未宣稱整個Docker image或正式部署已驗證。

## 真實資料與競爭驗證

全部使用本次獨立資料庫、獨立 schema／集合與合成檔；執行功能測試未使用來源資料；共用 DB／Qdrant 程序未啟停或重設。來源DB僅依核准完成備份、完整還原預演及新增相容結構，既有資料未改。

| 情境 | 已取得證據 | 限制 |
|------|------------|------|
| 隔離升級 | 來源 schema-only 複製，Alembic 013→014 成功；升級後 current schema 啟動 no-op 成功 | 此列早期 schema-only 預演不複製資料；來源全量備份還原與升級另列下節 |
| 建立防重複 | 20 次並發同一操作者／attempt 僅一任務；同 attempt 不同內容 409，新 attempt 可重建 | 真 FastAPI／PostgreSQL，非外部 API |
| 共享派工 | 兩個 OS 程序排完 1,000 合成任務，共享同時執行峰值 2，兩程序皆實際參與 | 執行工作採可控完成器；不代表 1,000 檔 NLP 或 LLM 吞吐 |
| 接手與取消 | 真 processor 暫停解析，舊 lease 失效後新 owner 完成；舊 owner 不發布產物。另一 session 取消後也不發布 | 保留每次獨立 schema 與產物 |
| 強制中斷恢復 | SIGKILL 本次 worker 後另一程序自動接手，初次 31.84 秒，低於初始化後 60 秒目標 | 排隊時間另計；不停止使用者既有服務 |
| 終態保護 | completed／failed／cancelled 與審核凍結不復活，stale lease 更新遭拒 | 真 DB row lock／時鐘 |
| 遷移所有權 | 真 Alembic autogenerate 不刪外部／raw 表；實際執行 listener 阻擋越界、複句及不透明 WITH，資料保持 | 工具防護不等於 DB 帳號最小權限 |
| 入庫競爭 | 真 PG＋Qdrant＋SQLite BM25：A 寫入失敗→rollback，B 成功→A 重鎖確認；B 的向量、全文、法規效期與狀態未倒退 | embedding 用固定四維本機替身，無外部模型呼叫 |
| 多 worker 進度 | 兩個獨立 WS manager 讀共享 PG；新訂閱者取得相同狀態快照，共享取消兩邊均收到 | socket consumer 為可控替身，真網路測試另列下節 |

可重跑入口：`python/rag-service/tests/test_postgres_stability.py`。需明確設定 `ODA_STABILITY_DATABASE_URL` 為 localhost 且 DB 名稱前綴 `oda_stability_`，否則拒絕或跳過；Qdrant 案例另設 `ODA_STABILITY_QDRANT=1`。每次建立獨立 retained schema，不自行 DROP 清理。

暫存記錄：`/tmp/oda-stability-20261021-{postgres-tests,recovery,runtime-repeat,real-ingest,real-ownership,progress-pollers}.log`。全套八案例最後重跑8 passed／53.17秒，見 `/tmp/oda-stability-20261021-terminal-postgres.log`；關鍵並發／復原及兩個 WS manager 案例均已重複通過。

## 真瀏覽器與網路故障

使用隔離 Chrome context，以實際畫面登入合成帳號。HTTP／資料庫／Qdrant／檔案系統／完整在地 NLP 為真實服務；模型 13901 為只存在暫存測試程式的固定回應 OpenAI wire adapter，未改產品 provider。此段早期固定回應驗證沒有外部呼叫；後續已核准的真 OpenAI 驗證另列下節。

- Admin 上傳正常 TXT 與毀損 PDF，分類一般知識後完成 1/2。畫面顯示部分失敗；ZIP 只含成功一檔，原始合成 Email 已遮蔽。
- data_cleaner 編修正文，儲存標籤與品質檢查後正文草稿仍在；取消離開仍保留草稿。儲存後送審，頁面沒有批准權限。
- 不同 data_reviewer 退回原因→清洗員重新送審→審查者批准成功檔及任務→入庫結果 1 檔／2 chunks。
- Chatbot 搜尋排名第 120 的本人標題歷史，總數一筆，不顯示另一人相同關鍵字。真檢索後 SSE 回應顯示剛入庫的 `synthetic-security.txt` 引用。
- `/tmp/oda-stability-20261021-browser/flow.json`、`browser-flow1.log`～`browser-flow3.log` 記錄首輪流程。改用本機 build／preview 後，再完成同一條流程，最新 `/tmp/oda-stability-20261021-preview-flow1.log`～`preview-flow3.log` 均通過、頁面錯誤 0。不同資料來源各自可入庫；目前集合保留多輪合成來源。
- build／preview 三端實際跨分頁：Chatbot／Cleaner 的另一頁換帳號，原頁仍鎖定原帳號並保留草稿；Admin 另一頁登出保留任務名稱。原帳號重新登入後草稿仍在，其他帳號頁面隨之鎖定；頁面錯誤皆 0。測試遇到登入 5次／分鐘 IP 限制時依 `Retry-After` 等待，沒有調高原防護，見 `preview-identity.log`。
- 真後端完成的 SSE 回應被測試延遲送達；使用者先建立新對話並輸入草稿，再放行舊回應，舊問題／回答未覆寫新頁，連續兩輪通過，頁面錯誤 0，見 `preview-stream.log`。此項為瀏覽器網路延遲控制，不是外部模型壓測。
- 已檢視桌面部分失敗、正文草稿、原帳號鎖定及聊天引用畫面。另修正窄螢幕長帳號名稱擠壓頂端操作，375／390 px 實測按鈕完整位於視窗內、無水平溢出，頁面錯誤 0；`preview-mobile.log`。十一張合成資料截圖保存在 `docs/screenshots/20261021-local-stability/`，依既有 docs 本機 exclude 未納入 Git，亦不做 canonical 自動產物同步。
- 已重現上游 WS 斷線後無法重訂閱，修正後兩次真 Socket.IO→NestJS→FastAPI 網路測試通過。上游恢復後同一前端連線收到進度；合成 session 單一登出後 HTTP401／WS 斷開，其他 session HTTP200。
- 訂閱授權完成順序不同時，以使用者最新選擇為準；待新訂閱驗證期間舊進度及重連也不轉發。三個定向負例先失敗、修正後通過，最新 gateway 共 28 passed。另修正同時存在任務／全域訂閱時，失敗全域 socket 未移除的重送問題。
- 自有 TCP proxy 中斷 DB／Qdrant，各自 RAG ready503／API ready503／live200，恢復後不重啟即 ready200；`dev-smoke.sh` exit0。兩輪均通過。

開發版 Vite 的既有 HMR 網址指向外部反向代理，首輪測試攔截該外部開發連線，未攔截本機業務 HTTP／WS。錯誤 stack 來自 `/@vite/client` 的被攔截 HMR socket。後續已用建置後的 preview 完成上述操作與零頁面錯誤驗證；此結果不代表既有遠端開發 HMR 代理已修復。

本機建置命令為 `VITE_API_BASE_URL=http://localhost:13051 VITE_WS_URL=http://localhost:13051 VITE_CLEANER_URL=http://localhost:5503 VITE_ADMIN_URL=http://localhost:5501 pnpm build`；三前端以 `vite preview --host 127.0.0.1 --port 550x --strictPort` 啟動。API 的 HTTP／WS 均指向本次 RAG13502。建置檔清單與 SHA256 見 `/tmp/oda-stability-20261021-preview-artifacts.json`；這是本機測試配置，未修改正式 CloudBuild 或根目錄環境檔。

最後 `/tmp/oda-stability-20261021-terminal-smoke.log` 確認 API／RAG ready 與三前端全部可用，exit0。測試結束後已停止本次啟動的服務程序，保留隔離資料；使用者原有服務未啟停。要人工操作時，須重新啟動這組隔離環境，不能把已停止的預覽當作目前線上可用環境。

瀏覽器暫存的 `*-private-state.json` 與 `/tmp/oda-stability-20261021-accounts.json` 含測試憑證，權限 0600，不得複製到 docs、canonical workspace 或輸出 token／密碼。

## 負載與清洗容量

- 100 個合成已登入身分，每 20 秒並發一輪，混合對話列表、標題搜尋與模式／額度輪詢。正常限流保持開啟；驗簽後按帳號計數，登入／匿名仍依 IP。這個工作負載沒有聊天生成、上傳或清洗，不能外推成 100 人同時生成回答。
- 30 分鐘實際完成 1,800.21 秒／90 輪／9,000 請求，HTTP200=9,000，非預期錯誤=0。中位數 171.56 ms、P95 234.21 ms、最大 347.44 ms。`/tmp/oda-stability-20261021-load-results.json` 的 `complete=true`；原始記錄 `/tmp/oda-stability-20261021-load.log`。這是每 20 秒一輪 100 並發，平均約 5 requests/s，並非持續 100 requests/s。
- 資源 sampler 只涵蓋 UTC 18:34:11–18:46:16 共 73 筆；本次服務及子程序峰值 RSS 總和 11.885 GiB、`ps` 回報 CPU 總和峰值 120.6%（可超過單一核心）。不含共用 DB／Qdrant，亦不涵蓋完整 30 分鐘，不能宣稱完整資源剖析；見 `/tmp/oda-stability-20261021-resource-summary.json`。
- 查詢期間使用既有測試 API／RAG 程序；後續 gateway 訂閱／manager 斷線清理修正由單元及真網路回歸驗證，負載本身未涵蓋 WS／NLP／LLM，不外推成上述路徑的容量證據。
- 早期基準 1,048,576 bytes 曾因 spaCy 長度限制明確失敗，原始記錄 `/tmp/oda-stability-20261021-nlp-throughput.log`。Jake 後續選 A：保留完整模型，先修大檔穩定性，吞吐目標後續再議。
- 修正採 16,384 字元核心＋前後各 1,024 字元重疊視窗，只限制神經模型推論範圍；完整 Presidio 原文及正規式仍保留，視窗／位置還原失敗即嚴格失敗。英文／中文邊界名稱、Unicode、跨多段私鑰及中段故障由 `data-pipeline/tests/test_bounded_nlp.py` 驗證。這些單元使用 spaCy tokenizer／EntityRuler 作模型邊界替身；下一列另用真正模型。
- 真 `zh_core_web_trf`／`en_core_web_trf` 能力正常；英文實測 10KB 0.672秒、64KB 4.747秒、1MB 71.634秒。1MB 在切段邊界／中段／尾端插入三個 `example.com` 合成信箱，全部辨識並遮罩；程序峰值 RSS 5,725,470,720 bytes（約5.33GiB）。`/tmp/oda-stability-20261021-nlp-after.log`。第一版探針用 `.invalid` 網域被 EmailRecognizer 的網域驗證排除，已核對原始套件程式而更正測試資料；沒有放寬辨識斷言。
- 真瀏覽器上傳 1,048,576-byte TXT→分類→完整清洗→結果→ZIP，核對檔案超過1,000,000字元且三個合成信箱全部消失；頁面錯誤0。`/tmp/oda-stability-20261021-browser-large.log`，任務 `41997e41-1f60-4834-b8bf-1eb401d368c4`。未啟動100×1MB全批，未宣稱 >10檔／分鐘已達標。

## 最新個別授權與外部／遷移驗證

Jake 原文「1 A／2 允許／3 同意／4 同意」確認：完整模型優先、新建空DB內必要空表DROP、最多20次合成OpenAI請求／每次最多1024輸出tokens、暫存mypy。既有測試資源與實際資料的刪除仍未授權。

- 全新空DB `oda_stability_fresh_20261021_011618` 重播全部11份不可改 Prisma migration，驗證空基線後 stamp007→Alembic014；再執行為 no-op。來源 schema 在此測試前後一致。`/tmp/oda-stability-20261021-fresh-replay.py`、`fresh-replay-result.json`、`fresh-replay.log`與 `fresh-noop.log`。
- 來源本機 DB 原013。先以17.5工具備份，還原到獨立空DB時因16.2不認得 `transaction_timeout` 中止，未套用來源變更。改用現有PG容器內16.2工具另存備份並完整還原到 `oda_stability_restore_20261021_012753`，30表原欄位逐表 count＋排序row-json hash一致；隔離升級014後再次一致，才套用來源014。來源30表既有欄位hash仍一致；未啟動來源 worker、未處理真實文件、未改密碼或撤銷真session。
- 私密備份 `/tmp/oda-stability-20261021-source-backup/source-before-014-pg16.dump`，SHA256 `3ae79c66950ca73208dd3d695286218078ecbd0016cbbd957e7eb9089a25a661`，檔案0600／目錄0700。驗證結果 `source-backup/verification.json`；log `/tmp/oda-stability-20261021-source-upgrade.log`。不將備份／實際資料同步至docs或canonical。
- 真 OpenAI `gpt-4o-mini` 三模式由合成 consultant 帳號透過瀏覽器送出；SSE回答、兩筆合成來源、重新載入後保存皆通過，頁面錯誤0。HTTP實際為Nest POST預設201，前端以2xx成功處理。向量embedding仍用本機固定替身；真PG／Qdrant／BM25檢索，網路搜尋於合成fixture停用。不是全真embedding或正式延遲證據。
- 暫存 gateway 在每次外送前持久預留額度，隱藏SDK重試亦需過計數；外送上限20、每次輸出最多1024，實際18次，全HTTP200；測試結束已停止gateway。輸出cap只套測試gateway，未改產品一般2048／顧問4096設定。無真實文件或個資。`/tmp/oda-stability-20261021-live-budget.json`、`browser-live.log` 與 `browser/live-openai-result.json`。後續建議題的再分類未帶合成marker，gateway於本機拒絕、無外送，故此項不宣稱全真供應商流程通過。
- 新手樣本曾因驗證器誤認201為失敗，以及Playwright SSE文字解碼／Markdown原文比較而重試；外送均納入18次。最終使用已完成的新手樣本，驗證重新載入保存；一般／顧問樣本完整重跑。程式未因這些驗證器問題改回應或放寬產品檢查。
- mypy暫存版本2.4.0。修正52個既有候選型別問題及18個新測試邊界問題；未加忽略旗標。RAG count使用UPDATE RETURNING結果、TaskProcessor protocol／初始化narrowing、Qdrant可空payload與enum／cursor型別均重跑相應功能測試及真PG8例。
- 重跑曾在多套前端同時執行時出現既有5000ms逾時／選單動畫錯誤；改以每套最多2個worker依序執行，保留原斷言。rate-limit E2E fixture的session原固定60秒，改採TokenService正式產生的refreshExpiresAt；不改產品限流或撤銷邏輯。

## 可重現環境

| 項目 | 版本／識別 |
|------|-----------|
| 本機 | Darwin 27.0.0 arm64；Apple M2 Max 12 核心／96 GiB RAM，不能外推一般規格設備 |
| Node／pnpm | 22.16.0／9.15.4 |
| Python／uv | 3.12.8／0.9.29 |
| 真 DB | PostgreSQL 16.2；與目標文件的 17 不同，部署後須再驗 |
| Qdrant | server 1.16.3／client 1.16.2 |
| Python 套件 | FastAPI 0.128、SQLAlchemy 2.0.46、Alembic 1.18.3、spaCy 3.8.11、torch 2.11、Presidio 2.2.360 |
| NLP | 在地 zh／en transformer 模型；測試離線載入，未改成輕量模型 |
| pnpm lock SHA256 | `3586d30619d69c19b4af7fe48b8ce80db99375fbd3d3184cea6d0796418b4798` |
| Python uv lock SHA256 | `57c23b426a21d57fabc9f17f0ad8e1ccba3f6bb850fc4ffa49c3f6a1aed6d037` |

保留5個測試DB：`oda_stability_20261021_175609`、`175636`、`oda_stability_fresh_20261021_011618`、失敗的 `oda_stability_restore_20261021_012713` 及成功還原的 `012753`；完整名稱在 `/tmp/oda-stability-20261021-retained-databases.json`。隔離向量集合及/tmp產物亦保留。未廣泛清理或重設。來源schema已到014，但既有欄位資料、帳號／session、正式設定及CloudBuild未改。

## 未完成與下一步

1. AC-1～16在核准本機範圍的客觀證據已完成；AC-15最後審查、必要修正及14項機器重跑全綠，真PG8例53.17秒再次通過。整體記錄 `/tmp/oda-stability-20261021-terminal-result.json` complete=true；工作樹來源119檔與候選雜湊核對一致。這不是人工驗收。
2. 吞吐依Jake選A後續再議，100×1MB及>10檔／分鐘未驗。完整召回率／AI正確率、正式外部模型P95、長期可用性與正式環境部署仍未驗。
3. 來源DB已完成014但未啟動來源資料處理；最後smoke五端就緒後，已停止本次隔離預覽與live gateway，所有測試資料保留；不把已停服務當成線上可用。
4. 人工驗收尚未發生。品質完成、已交付與驗收完成分開；由Jake提出要驗收後展開操作清單。

最後機器重跑將預覽URL只提供給build。第一次驗證器誤將預覽URL也帶入固定預設3051的單元測試，造成兩項端點斷言失敗；已修正驗證器環境分配，產品程式與測試斷言未因此更動。建置為force rebuild，五套全成功。

## 2026-10-23 提交前核對

Jake 已明確要求 `git commit`，主專案分支為 `feat/build`，文件子模組為 `main`；只提交本批範圍，不 push 或部署，人工三組待驗維持原狀。

- 原119檔與2026-10-21驗證快照在提交作業開始時完全一致。發現提交hook的Prettier YAML parser會把嚴格JSON契約改成單引號及尾逗號，已在`.prettierrc`僅為`contracts/database-ownership.yml`指定JSON parser。實際格式化後，契約JSON內容及位元組均不變。
- 本批另有三個測試檔經hook排版：Admin SSO、Chatbot Sidebar及Cleaner FileReviewPage；已檢視差異，僅換行與等價括號，產品執行程式未改。三檔60項測試及Node guard7項通過。
- 提交候選120個程式／設定／測試檔，SHA256 `a9b8e5959897ab1d2b8806f59bb1110f30a91f2f035caa04d17734847842bd80`；map `/tmp/oda-stability-20261023-commit-candidate.json`。原119檔68b8103e快照保留為先前整合／獨立審查證據，沒有覆寫。
- 再次重跑完整14項本機機器關卡全綠，`/tmp/oda-stability-20261023-terminal-result.json` complete=true；API852／E2E45／三前端498／RAG1070／pipeline199／mypy38／guard7／build5套，原skip及84項lint警告界線維持。沒有重發OpenAI或重啟資料處理服務；真PG、瀏覽器、負載與外部模型仍引用2026-10-21已驗證範圍，不冒充當日重新實測。
- 使用者既有`.gitignore`、三份`cloudbuild.*.yaml`及`sonar-project.properties`以SHA256核對不變且不暫存；私密憑證、備份與local-only截圖不提交。
