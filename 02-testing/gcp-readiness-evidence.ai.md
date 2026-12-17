---
audience: ai-primary
purpose: reference
status: in-progress
owner: Jake
updated: 2026-12-17
---

# GCP 補齊驗證紀錄

## 邊界與目前狀態

本機實作與驗證進行中，尚未品質退出、人工驗收或部署。主程式 base `db4e9143ea1fe723555134176769d46cc5aa04ad`、分支 `feat/build`；docs base `ef4d861e73aa786087128f5c62c92398688c8ad0`。既有 `.gitignore`、三份 cloudbuild 跨專案參數及 Sonar 變更保留。私密基準在 `/var/folders/kz/88v8yj616wx5s7gkc91pcv0h0000gn/T/oda-gcp-readiness-20261025-fH4sFE`。

需求／AC1–8、E1–7及保護範圍見 [gcp-readiness.ref.md](../01-specs/gcp-readiness.ref.md)。已授權本機程式、工具、手冊與隔離測試；沒有真 GCP 寫入、真資料傳輸、正式切流、新外部模型額度或新 commit／push 授權。模型 API 只連本機 deterministic adapter；完整中英文 spaCy transformer 在主機實際執行。

2026-12-15 更新：本批唯一 Final Review 與 Final Machine Re-gate 已完成，結果見「Final Review 與收尾」。Jake 已核准提交並推送 `feat/build`、建立 GCP 資源、以真實資料演練及演練用 OpenAI 上限 US$5；正式切換尚未執行。搬移來源改為正式雲端資料庫（既有 Cloud SQL 執行個體，schema 012）與原主機上的檔案、向量；「真實來源與人工決定」的本機盤點保留為 2026-10 當時紀錄。本節上方兩段與下表是 2026-10-25 的狀態。

## 已完成客觀證據（尚非最後關卡）

| 範圍 | 實際結果／證據 | 證據限制 |
| --- | --- | --- |
| 生產建置 | 修復後 `pnpm build` 5/5，`/tmp/oda-gcp-edit-fixes-build.log` | 尚非最終 Linux 映像／Final Machine |
| Lint／型別 | 修復後全域 lint 0 errors／91 warnings，原基準84；mypy 8 runtime檔通過，docs-lint通過。`/tmp/oda-gcp-edit-fixes-{lint,mypy,docs-lint2}.log` | 不將全部警告稱為舊警告；完整最後候選仍須 re-gate |
| API | 893 pass／12 skip，`/tmp/oda-gcp-edits-api-all.log`；E2E45pass先前完成 | 新HTTP角色矩陣用身分fixture替代JWT驗證器，真RolesGuard／DTO／CurrentUser；真session另由原回歸／瀏覽器驗證 |
| Admin／Cleaner／Chatbot | Admin199、Cleaner193、Chatbot168；Cleaner最後 `/tmp/oda-gcp-edit-fixes-cleaner-all.log`，maxWorkers2 | 前後端實際網路情境另列；警告與skip保留 |
| RAG／pipeline | 修復後RAG1205pass／28skip，`/tmp/oda-gcp-edit-fixes-rag-all-repaired.log`；pipeline199先前通過 | 外部與opt-in情境沒有由skip算pass。前輪4失敗為相鄰fixture未適配；另修正一個sync函式被await造成假綠，現在驗真模型降級拒絕 |
| 原PG穩定性與編輯 | 原8例＋編輯2例先10pass；再加cancel physical reservation4組，共14pass，`/tmp/oda-gcp-edit-f2-repaired-postgres.log` | 真PG鎖／容量／接手證據；NLP仍為替身。先前runner繼承GCS的失敗保留，修runner後10例及本次14例均通過 |
| 直傳競爭 | 兩情境、六個PG session同時finalize，儲存失敗rollback後只發布一組相同ID；定向222pass | 最新最終候選仍需相鄰回歸；不是SQLite鎖證據 |
| SDK真HTTP | google-cloud-storage3.4.1＋local emulator2026.7.19，50MiB resumable PUT／同ID重放／第二client讀相同generation，1pass；SDK412 retry另65focusedpass | emulator未完整強制generation/CORS/IAM；412由SDK fault注入另驗，不冒充真GCP |
| 發布保護 | Node release tests與Prisma guard共14pass；F1完整profile hash綁定env、secret版本、SA、網路、DB目標、image／stage；promote檢查真revision設定，非API internal ingress | 未查詢／變更真GCP；evidence必須由操作者真實填寫 |
| 完整搬移 | 真PG不可變Prisma歷史014來源→完整dump/restore→016→adapt→Qdrant，31來源表、2檔、1向量及非空帳號/Session/密碼歷史/對話/訊息/提示/額度/稽核、SQLite IDF/cache保留，來源hash不變；重跑防重複＋真TCP別名拒絕；2pass `/tmp/oda-gcp-migration-016-rehearsal.log` | 全部為合成fixture；真實來源缺3檔，尚未完整匯出／搬移 |
| 管理員初始化 | 真PG bootstrap2pass；fresh共同migration015/no-op曾通過，目標016演練通過 | 正式既有8帳號不執行seed/bootstrap；五個已知預設密碼依目標流程處理 |
| 背景編輯狀態 | 新15例真SQLite/HTTP/檔案＋syntheticNLP、8例前端傳輸、13例NestHTTP、2例PG共用容量/接手 | 50MiB狀態測試的NLP為替身；實際完整模型另列，不混稱 |
| 瀏覽器完整路徑 | 物件直傳→混合1成功/1失敗→清洗者背景編輯/標籤/品質/草稿→另一審核者退回→重送/批准→真PG/Qdrant入庫，0pageerror；`/tmp/oda-gcp-browser-{flow,review}-016.log` | Admin/Cleaner為DEV-only localhost emulator grant驗證bundle；正式production build另通過，HTTPS／真GCP CORS仍待驗 |
| 實際1MiB全文編輯 | 分頁UI修改尾端→真GCS HTTP PUT→完整zh/en models→PG正文/版本/3550實體→stream全文讀回；1048570 UTF8 bytes、177.551秒、0pageerror；`/tmp/oda-gcp-browser-edit-paged.log` | 主機執行，非最終Linux容器／吞吐SLO；實體數不證明辨識準確度 |
| 分頁與大量貼上 | 元件真互動2pass，50MiB paste handler保留完整草稿、DOM僅顯示一頁；emoji跨頁保留；既有離線A7/B11與dirty-refetch版本回歸通過 | 原生textarea 1MiB fill在空白頁也卡住，已改分頁；沒有假稱已定位Chrome內部根因 |
| 跨程序儲存讀取 | 兩個獨立RAG程序以相同GCS設定下載同1MiB ZIP，逐entry bytes相同；第二程序worker=false，`/tmp/oda-gcp-cross-process-reader.log` | 不是兩程序各跑完整模型的容量證據 |
| 聊天與晚到結果 | 真UI/API/PG/Qdrant來源→SSE chunk/done→reload歷史；選新對話後晚到回答不污染草稿，0pageerror | LLM/Embedding使用本機adapter，沒有新外部模型支出 |
| 實際模型程序終止 | 真spawn child、1MiB／50MiB完整IPC、取消／lease loss／續期timeout／父SIGKILL共6pass，`/tmp/oda-gcp-process-cancel-fifty.log` | 使用synthetic NLP，證明實體程序停止及容量釋放次序，不證辨識品質；新版完整模型子程序另跑中 |
| 離線身分與失敗恢復 | 真TanStack與真page identity guard的四類mutation切帳號拒絕，helper沿用原guard；失敗後可取消並以原version7重試，61focused，`/tmp/oda-gcp-edit-f1-f4-final.log` | HTTP替身；真三端跨分頁另列，沒有將讀取次數當寫入安全契約 |
| 刪除來源與嚴格偵測紅測 | 真SQLite uploading／queued／running刪除後清pointer、取消job、舊worker拒絕且其他檔可送審；舊service注入3全紅。模型降級拒絕3路徑，注入允許降級後3全紅 | `/tmp/oda-gcp-edit-f3-original-red.log`、`/tmp/oda-gcp-edit-degraded-guard-red.log`；不修改正式程式做紅測 |
| 三端身份實際路徑 | Admin／Cleaner／Chatbot跨分頁登出保留草稿、原帳號重登恢復；Chatbot／Cleaner另帳號登入不接管原頁，0pageerror；`/tmp/oda-gcp-edit-fixes-browser-identity.log` | Admin未在這個harness做替換帳號情境，該欄false代表未執行，不是產品失敗 |
| 三端尺寸與視覺 | 三端1440／768／390px共九種尺寸無整頁水平溢位、0pageerror；視覺另發現Admin390px固定多欄把檔名／日期逐字換行，已僅改responsive Col／gutter，Admin199全綠、正式build及新三尺寸通過，已檢視修復截圖 | `/tmp/oda-gcp-edit-fixes-browser-viewports.log`、`/tmp/oda-gcp-admin-responsive-{all,browser}.log`。尺寸計算本身不代表可用性，故另做視覺檢視；此小修在50檔再審scope外，最後候選須納入 |

實際50MiB低token密度文字＋尾端100筆合成地址的完整模型背景編輯正在跑，log `/tmp/oda-gcp-full-edit-fifty.log`；完成前不算通過。其 `.invalid` 網域不通過Presidio內建EmailRecognizer的TLD驗證；地址中的URL可能被辨識，不能把實體總數當Email辨識通過。完成後另讀全文與尾端PERSON結果。此fixture即使通過亦不是代表性吞吐基準，而且目前app仍是修復前程序實作。

新版真完整模型子程序1MiB測試第一輪全文實體斷言失敗。以74bytes／17KiB樣本確認全文相同、PERSON可辨識，但`.invalid`不列Email，`example.com`列為Email；安裝的EmailRecognizer.validate_result實際呼叫tldextract並要求有效fqdn。測試資料改保留網域`example.com`後，嚴格全文／Email斷言通過：1048576bytes、完整尾端PERSON及Email、NLP208.067秒；再取消實際運算中的模型子程序，確認PID已停止，重新載入完整模型並偵測成功，總213.271秒。`/tmp/oda-gcp-full-process-probe-example-com.log`；未改產品辨識規則，原失敗log `/tmp/oda-gcp-full-process-probe.log` 保留。這是主機真NLP子程序證據，不冒稱HTTP／PG／Linux容器端到端。

## 獨立審查與修復

原GCP Gate2凍結F1–F5：完整發布profile綁定、搬移來源身分、Qdrant實際模型維度、410新批次重試、最大描述JSON parser。均已修改並有定向行為證據；SDK412不確定傳輸重試亦已補。尚未做本批唯一Final Review，不能宣告全部品質通過。

使用者新增背景全文編輯方向後，獨立8維度AC挑戰已完成。E1–E7初審凍結0Critical／3Major／1Minor：E-F1離線草稿以新帳號重播、E-F2取消await但底層運算未停止、E-F3刪除來源遺留pending鎖、E-F4傳輸失敗後缺工作恢復入口。全部已實際修改並有上述定向證據；新的獨立修復再審 `/root/review_edit_repairs` 結論四項均resolved，未發現新增修復缺陷。兩份候選與工作樹50檔SHA一致；reviewer另實跑24項spawn/edit、12項前端、54項清洗／嚴格降級／預覽。修復manifest `/tmp/oda-gcp-review-edits-repair-candidate.json`、snapshot `/tmp/oda-review-edits-repair-20261025`。

E-F2結論只保證NLP子程序取消與容量；既有parser／anonymizer仍使用to_thread，不在強制停止保證內，留待本批唯一Final Review評估。登出政策的session row lock及交易時間備註維持待裁定，不把尚未確認的政策當通過或缺陷退出。

## Final Review 與收尾（2026-12-15）

候選凍結：主程式 base `db4e9143`、docs base `ef4d861e`，112 檔含 SHA-256，清單與各次機器檢查紀錄放在 repo 外的操作紀錄資料夾（`phase0-candidate-manifest-20261215.txt`、`phase0-baseline-gate-20261215.log`、`phase0-final-regate3-20261215.log`），實際提交的 106 檔清單為 `phase0-commit-manifest-20261215.txt`。排除既有 `.gitignore`、`sonar-project.properties` 與 docs 下的稽核文件資料夾。

### 依負責人決定調整發布工具

| 決定 | 工具行為 | 證據 |
| --- | --- | --- |
| 三個服務沿用專案的 Compute Engine 預設服務帳戶 | manifest 接受自建帳戶或預設帳戶；套用前以服務所屬專案編號核對預設帳戶，別的專案的預設帳戶拒絕 | 新增行為測試，含兩個格式近似的拒絕案例 |
| 沿用來源的 JWT 簽章密鑰 | 證據須 `jwtRotationVerified` 或 `jwtSecretReuseApproved` 其一為 true（嚴格布林）；兩者皆否拒絕 | 新增行為測試；後果寫入搬移手冊第 1 節 |

### Final Review 結果與裁定

三位獨立審查者各看一個分區（API 與三前端、RAG 執行期、發布與搬移）。合計 0 Critical、2 Major、13 Minor。兩項 Major 都是證據缺口，沒有發現會發布錯誤資料或越權的實作缺陷。每項發現都先對照程式核實前提再裁定。

| 發現 | 裁定 | 處理與證據 |
| --- | --- | --- |
| RAG Major：登入階段撤銷／過期的重驗分支沒有任何測試執行到 | 證據缺口，本批修 | 補「撤銷、過期、他人的登入階段」在開始、完成上傳與發布前三個時點的行為測試，以及有效登入階段可完整發布的正向測試。變異檢查：拿掉檢查、撤銷條件寫反、過期條件寫反、不比對使用者四種改法都讓測試失敗；還原後檔案雜湊與原本相同 |
| 發布 Major：來源低於 014 時改用中繼副本，工具的完整性與停寫保證只看得到副本 | 證據缺口，本批修 | 新增唯讀指紋工具 `rag_service.operations.db_fingerprint`（逐表筆數與內容雜湊、處理中工作統計），10 項測試；搬移手冊第 2.1 節規定來源↔副本、匯出前後來源兩次比對，通過後才可填 `migrationVerified`。對真實 Cloud SQL 的首次執行在演練 |
| 發布 Minor：來源低於 014 時 lease 排空檢查形同未檢查 | 本批修 | 指紋工具 `--require-idle` 以任務狀態為準，處理中任務或未完成編輯即非零結束；手冊同節說明 |
| 發布 Minor：手冊與程式不一致（演練版本值、必換 JWT、必須分開的服務帳戶） | 本批修 | 四份手冊已改成與程式一致並寫明後果 |
| 發布 Minor：匯出會產生 `review_edits.input_path`，載入備份包時卻拒絕 | 實作缺陷，本批修 | 載入的允許清單改由同一份指標定義推導；對全部指標欄位的參數化測試 |
| API Minor：串流下載時上游的錯誤原因遺失；上游中途斷線時回應沒有被中止 | 實作缺陷，本批修 | 改用 `stream.pipeline`；錯誤內容限讀 64 KiB 後解析並釋放連線；轉送 `Cache-Control`。以真實串流測試分段送達、上游中斷、用戶端離開、錯誤原因保留、非 JSON／超長錯誤內容、內部認證 401 轉 502 |
| API Minor：兩個測試標題宣稱超過實際驗證的範圍 | 本批修 | 標題改成實際驗證的內容 |
| RAG Minor：儲存暫時性錯誤少列 502 與分段傳輸中斷 | 本批修 | 補兩類並加測試 |
| RAG Minor：註解把取消的保證範圍寫得比實際大 | 本批修 | 註解改為只保證 NLP 子程序停止；解析與去識別化執行緒不可強停，但每次寫入前都會重驗 lease |
| API Minor：直傳失敗一律顯示稍後重試，永久性錯誤仍保留批次鍵 | 延後 | 不影響資料正確性；記入待辦與問題累積紀錄 |
| API Minor：候選模式與僅 WebSocket 的行為沒有測試 | 延後 | 由雲端候選版探針實測取代，結果另記 |
| RAG Minor：完成上傳時持有資料列鎖跨越遠端讀寫 | 延後 | 罕見且可自行恢復；發布前改動鎖範圍的風險高於保留 |
| RAG Minor：預覽與舊式儲存等待偵測鎖沒有上限 | 延後 | 同上；演練時觀察實際等待時間 |
| 發布 Minor：基底映像、模型套件未以 digest／hash 固定 | 延後 | 發布以實際建置出的映像 digest 為準；固定基底列入後續 |

延後項目都記在專案的問題累積紀錄，附下一步。

### 收尾時另外發現並處理

- 清洗前端一項既有測試在閒置機器上就要 4.6 秒，預設上限 5 秒；整套檢查第一次重跑時逾時 1 項。以四個測試套件同時執行製造負載可重現（2 輪皆失敗，錯誤為 5000 ms 逾時及其連帶失敗），另一項等待訊息的測試也在此負載下超過 1 秒上限。把清洗前端的測試上限放寬為 20 秒、非同步查詢 5 秒，斷言不變；相同負載連跑 3 輪全過。
- API 兩個新測試檔有 5 個隱含 `any` 的型別錯誤（建置設定排除測試檔所以沒被擋下），已補型別，`tsc --noEmit` 為 0 錯誤。
- 專案的 mypy 檢查腳本只看已追蹤的變更檔，候選新增的 24 個 Python 檔不在範圍內。另行檢查共 43 項提示：執行期程式 7 項，全是缺少型別定義檔，沒有型別錯誤；測試檔 36 項（6 項缺型別定義檔，其餘 30 項多為 Optional 取值），列入後續整理。
- 執行映像明確安裝 `tzdata`（法規效期以 `Asia/Taipei` 計算）；最終映像內實際可用與否待雲端建置後確認。

### Final Machine Re-gate

最終工作樹上執行，紀錄 `phase0-final-regate3-20261215.log`：API 899 pass／12 skip；Admin 199 pass；Chatbot 168 pass；Cleaner 193 pass；RAG 1227 pass／28 skip；data pipeline 199 pass；發布與遷移工具 16 pass；ESLint 0 errors／90 warnings；`pnpm build` 5／5；docs-lint 通過。這是第三次執行：第二次全數通過後，提交前檢查要求把一個測試檔（`PagedText.test.tsx`）重新排版（只有換行），排版後整套重跑，結果相同。

mypy 腳本在新增檔加入版控前回報 14 項，全是基準就有的缺型別定義檔、`BaseRoute.path` 與 namedtuple 命名，本批新增的一項已修。新增檔加入後同一腳本回報 80 項：執行期程式 21 項全是缺型別定義檔，沒有型別錯誤；測試檔 59 項列入後續整理。（這是 `python/pyproject.toml` 加入 psycopg2 設定之前的數字。）

### 本輪沒有重跑或尚未驗證

- 需要真實 PostgreSQL／Qdrant／儲存模擬器的選用測試本輪沒有重跑；本輪修改沒有動到那些路徑，先前結果見上表。
- 真實 Cloud SQL（PostgreSQL 18）上的行為：還原權限、延伸模組、`ALTER DATABASE … RENAME` 需要零連線、舊版本升到 014 對真實資料列、資料庫時區下登入階段的時間比較（執行個體未設定時區旗標，預期為 UTC），都在演練時確認。
- Cloud Run 經 NAT 靜態 IP 連公開 IP 的 Cloud SQL、完整模型的實際記憶體與 CPU、值區 CORS／IAM、50 MiB 邊界同樣待演練。

## 真實資料演練（2026-12-15 至 2026-12-16）

候選 `466d6a1`（`.gcloudignore` 補 `**/.turbo/`，上傳清單 423 檔皆在版控內；修正後第四次 Final Machine Re-gate 全過）建置三個映像後，以正式 Cloud SQL 的 `oda-cyber` 為來源開始演練。操作主機經 Cloud SQL Auth Proxy 連線，工具為 PostgreSQL 18.7 的 `pg_dump`／`pg_restore`。

已完成（來源只讀取）：

- 來源指紋：27 表、3870 列、無處理中工作（tasks：completed 26／failed 1／pending 6），指紋檔 SHA-256 `dc2b0b44…6c85`。
- 中繼副本 `oda-cyber-copy-r1`（同一執行個體的新空資料庫）：指紋（各表筆數與內容雜湊）與來源比對 `identical: true`。指紋工具不含結構，另以臨時查詢比對欄位、索引、限制條件定義的雜湊與資料表擁有者，結果相同。
- 只對副本執行 `012 → 014`，真實資料列升級成功；來源仍為 `012`。
- 帳號唯讀檢查（副本）：10 個帳號、啟用中的管理員存在；4 個啟用帳號仍符合已知公開預設密碼（basic_user 1、data_reviewer 1、user 2）。
- 來源 138 筆檔案紀錄中 135 筆為相對路徑；3 筆 `個人資料保護法施行細則.pdf` 的路徑在 `/tmp`（各 100000 bytes、無 TaskFile），與先前盤點的缺檔相同，仍會擋下匯出。

演練發現並修正的兩個缺陷：

| 現象 | 原因 | 修正 | 證據 |
| --- | --- | --- | --- |
| 還原到 Cloud SQL 新空資料庫時整筆交易取消 | Cloud SQL 在每個新資料庫預先建立 `google_vacuum_mgmt` schema 與擴充套件，整庫還原時物件已存在；改成只匯出 `public` 也會因 `CREATE SCHEMA public` 失敗 | `restore-db` 的 `pg_restore` 加 `--schema=public`，備份仍是整庫 | 同樣參數手動還原中繼副本成功並通過指紋比對。整合測試加入「兩邊都有平台 schema」的情境，本輪沒有可用的隔離環境，該情境尚未執行 |
| 密碼含百分比編碼字元時 Alembic 一律中止，且錯誤訊息帶出完整連線字串 | `alembic/env.py` 把連線字串原樣交給 configparser，`%` 被當成插值語法 | 寫入設定前把 `%` 改成 `%%` | 新增 `test_alembic_env_url.py`（離線模式實際執行 Alembic）：改回舊寫法時失敗、修正後通過；副本 `012 → 014` 以正式連線字串執行成功 |

第二項發生時連線字串出現在操作者終端機與演練紀錄檔，紀錄檔已遮蔽；是否輪換資料庫密碼由負責人決定。

`466d6a1` 建置的三個映像不含這兩項修正，不可用於遷移或部署；要以含本批修正的新候選重建，並以新候選重跑 Final Machine Re-gate。

本批另外處理兩個機器檢查本身的問題：變更檔型別檢查因缺少 psycopg2 的型別包而失敗，改在 `python/pyproject.toml` 對 psycopg2 忽略缺少的型別包；管理前端有 5 項整頁測試在電腦忙碌時超過預設 5 秒上限（單獨執行三次中也失敗一次），套用與清洗前端相同的上限（測試 20 秒、非同步查詢 5 秒）。

### 資料路徑與服務上雲演練（2026-12-15 21:05 至 2026-12-16 00:30）

以下都在演練資料庫 `oda-cyber-next-r1` 與不接正式流量的 Cloud Run 版本上進行；正式資料庫 `oda-cyber` 只被讀取，`oda-api` 的正式流量仍在舊版本且未對外開放。做法與數字的細節在 [資料搬移手冊](../03-operations/gcp-data-migration.md) 與 [部署手冊](../03-operations/gcp-deployment.md)。

資料路徑（全部走通）：

- 三筆缺原始檔的紀錄依負責人決定不搬，只在中繼副本刪除（連帶 3 筆關聯列）；其餘缺檔由原主機共用資料夾與開發機補齊（49 個）。
- 匯出、驗證、還原到新空資料庫、升級到 `016`、檔案與索引調整、向量還原全部完成。向量 2,684 筆寫入 GCP 的 Qdrant，集合設定與欄位索引和來源相同。來源與目標指紋的差異只有上述核准不搬的 6 列。
- 索引寫入改為每 1,000 筆一批：243,036 列由估計 56 分鐘降到 57 秒（`749f21c`）。
- 在沒有服務使用的副本上實際改名再改回，12 毫秒完成，確認切換用的權限與做法可行。

服務上雲：

- 搜尋、RAG、API 三個服務都在 Cloud Run 起來並互相連得上。RAG 就緒檢查通過代表資料庫（`016`）、Qdrant、儲存桶三項都連得到，完整語言模型在容器內載入成功；候選模式下除健康檢查外一律 503；外部直接呼叫 RAG 與搜尋服務回 404。
- 部署前讀程式發現 RAG 帶金鑰連 Qdrant 時會改走加密連線，雲端的 Qdrant 在內部網路、沒有加密，照原樣部署會一直無法就緒。新增 `RAG_QDRANT_HTTPS` 與實際連線的測試（`ac7b4c7`）。

一般模式的使用流程（以演練用管理員帳號，請求另帶專案成員身分）：

| 流程 | 結果 |
| --- | --- |
| 登入與權限 | 未登入 401、錯誤密碼 401、正確密碼 200；登出後同一權杖 401 |
| 主要查詢 | 20 個查詢全部 200 |
| 背景清洗 | 一般模式啟動後自動接手資料庫裡 6 筆待處理工作（10 個檔），約 36 秒完成、0 錯誤，成果寫入儲存桶 |
| 聊天 | 三種模式都串流回答；標準模式引用 7 個知識庫來源，16 至 22 秒。知識庫檢索、OpenAI、搜尋服務都連得出去 |
| 知識庫搜尋與下載 | 搜尋回 10 筆；搬過來的歷史成果與新洗的成果都能下載 |
| 直傳與清洗 | 虛構測試檔：取得上傳批次、瀏覽器預檢、直傳儲存桶、完成批次、設定類型、清洗、下載成果，全部成功 |
| 即時進度 | 未登入的連線被中斷；登入後收到處理中與完成通知；登出後 8 秒內連線被中斷 |
| 同時使用 | 12 條即時進度連線開著，再同時送 4 個聊天、15 個查詢與 1 筆清洗，全部成功，12 條連線都收到完成通知 |

演練發現並修正：RAG 的 concurrency 原設 2，兩條即時進度連線就佔滿，其餘 30 個請求等 10 秒後被平台以 429 拒絕。改為 80 並寫進發布工具的部署參數與升版前檢查；上表「同時使用」是修正後的結果。

演練發現、未在本批修正（都是既有行為，不是搬移造成）：

- 中英混合的文件會被語言判定當成英文，只跑英文的偵測規則：虛構測試檔埋的 14 項個資清洗後仍有 10 項看得到（中文姓名、身分證字號、地址、電話）。同內容的純中文檔 12 項中清掉 10 項。
- 電話偵測不認帶分隔符號的寫法，`0987-654-321` 與 `(02) 2345-6789` 清洗後仍在。
- 混合檢索的關鍵字比對在事件迴圈內同步執行（`indexing/qdrant_store.py` 的 `hybrid_search`），同時查詢多時會拖慢其他請求；concurrency 提高後影響範圍變大。
- 搜尋服務從雲端連出去時，google 與 wikidata 兩個來源失敗，仍回 5 筆結果。

機器檢查與審查：分批寫入、`RAG_QDRANT_HTTPS`、concurrency 三項修改各自通過完整機器檢查（第 8、10、12 次六段全過；第 9 次因測試檔型別提示失敗，修正後重跑）與獨立審查（Critical 0、Major 0）。三項都以「改回舊寫法測試會失敗」確認測試有效。機器檢查與演練的逐步輸出存在操作者的工作紀錄資料夾，不在本程式庫。

即時進度連線超過平台時間上限（2026-12-16 00:16 至 00:22）：以管理前端相同的連線選項開著一條連線 330 秒，平台在第 301 秒切斷（transport close），用戶端 1 秒後自動重連；重連後送出的清洗工作，處理中與完成兩個通知都收到。也就是每條開著的連線每 5 分鐘會斷一次再接回，斷線那一秒內的通知不會補送；管理前端另外每 5 秒重新查詢工作列表、處理中的工作每 2 至 3 秒查詢一次（`apps/admin/src/hooks/useCleaningQueries.ts`、`useTasks.ts`），漏掉的通知由這個查詢補上。

這個階段沒有執行：審核通過後寫入向量（演練刻意不做，正式向量保持未被演練改動）；三個前端接上新 API 的實際畫面操作。故障與容量演練、正式切換於 2026-12-17 完成，見下一節。搬移工具的選用整合測試在操作主機上缺儲存模擬器，尚未執行。

## 故障與容量演練、正式切換（2026-12-17）

### 故障與容量演練

全部在演練資料庫與不接正式流量的版本上進行，使用虛構測試檔。

| 演練 | 結果 |
| --- | --- |
| 清洗中途停掉背景工作 | 另一個執行個體 29 秒後接手；150 KB 檔完成後 193 個個資與未中斷時相同，成果檔只有一份 |
| 資料庫中斷 60 秒 | 就緒檢查約 3 秒內轉 503，恢復後約 2 秒回 200；清洗自動接續完成，服務沒有重啟 |
| 向量主機停機再開機 | 停機期間搜尋回 500、聊天顯示知識庫暫時無法連線；開機後自動恢復，向量仍為 2,684 筆 |
| 閒置近 6 小時後使用 | 第一次搜尋與聊天都成功 |
| 5／10／20 人同時使用，同時背景清洗 150 KB | 每人約每 3 秒操作一次，錯誤 0。20 人時搜尋中位數 950 ms、P95 1,363 ms；工作清單中位數 146 ms；聊天中位數 11.9 秒、P95 15.9 秒；後端 CPU 最高 77% |

第一次量測只用一個帳號，大量請求被每人每分鐘 60 次的限制擋下（429），改用 10 個虛構帳號重測才是上表的數字。以上是單次 60 秒的小量測，不是長期穩定性或服務水準的保證。

演練發現並修正：

- 資料庫中斷恢復後，第一次聊天回 500：psycopg2 的連線池會把已斷線的連線交出來。改為使用前先檢查、斷線就換一條，歸還時斷線也會釋放名額，並開啟 TCP keepalive（`184af63`）。真 PostgreSQL 測試切斷連線後下一次呼叫直接成功；拿掉修正時測試失敗。
- 清洗速度：25 KB 測試檔在雲端要 53 秒，運算執行緒由 2 改 4 後約 35 秒（`56520f5`）。每份文件的時間大致隨文字量增加，個資很密集的文件更慢；600 KB 的密集測試檔超過 16 分鐘仍未完成（已取消）。真實資料到目前為止單檔最多 118 個個資。

機器檢查第 14、15 次六段全過；三次獨立審查 Critical 0、Major 0。

### 正式切換

| 時間 | 步驟 | 結果 |
| --- | --- | --- |
| 19:43 至 19:46 | 從 `oda-cyber` 重新複製，匯出、驗證、還原到新資料庫、升級到 `016`、檔案與索引、向量 | 副本與來源逐表相同；264 檔、2,684 筆向量逐筆核對相同。不搬的三筆依先前決定只在副本刪除 |
| 19:49 | Cloud SQL 隨選備份 | 成功 |
| 19:53 | 一筆交易內兩次改名：舊庫改為 `oda-cyber-old-20261217`，新庫改為 `oda-cyber` | 改名前後舊庫逐表相同，期間沒有寫入 |
| 19:53 至 19:58 | 發布工具：RAG 候選、啟用、切流量 | `oda-rag-c1b` 100%；積壓的 6 筆清洗（10 檔）自動完成 |
| 19:58 至 19:59 | 發布工具：API 候選、啟用、切流量，並對外開放 | `oda-api-c1b` 100%；未登入 401，RAG 從外部連回 404 |
| 20:01 | 三個前端發布 | 都已改連新 API；登入頁正常，錯誤帳號顯示「帳號或密碼錯誤」 |

切換過程的重點：

- 演練留下的備份包不能直接沿用：它的資料庫取自 12/15 20:20，之後還有一次登入（稽核 6 筆、登入工作階段 1 筆）。正式切換一律從來源重新複製。
- 資料庫改名要求沒有任何連線。第一次改名因原主機後端留著一條閒置連線而整筆取消，結束那一條閒置連線後成功。
- API 對外開放後，同一服務所有帶標籤的版本網址也會一起開放。演練版本的標籤在開放後約一分鐘內移除，紀錄中沒有其他人連過。下次要先移除標籤再開放。

負責人的決定（2026-12-17）：

- 4 個啟用帳號仍使用公開的預設密碼（一般使用者 2、基本使用者 1、審核者 1）。負責人被告知風險後決定維持原樣上線。發布證據如實記錄 `defaultCredentialsAbsent: false`，並以 `defaultCredentialsRiskAccepted: true` 記錄這個決定（`8c0408b`）。
- 原主機的後端不停止，接受新舊同時運作。它以同一個資料庫名稱連線，收到請求時會連進新的正式資料庫；經由它上傳的檔案只會留在原主機，新系統讀不到。到 20:02 為止沒有看到它的連線。

上線後觀察（20:03 至 20:43，每 2 分鐘一次，共 20 次）：就緒檢查與三個網站全部 200，後端錯誤 0，沒有原主機的連線。期間沒有使用者操作，只證明閒置時穩定。

尚未完成：負責人以真實帳號登入、清洗、審核入庫與聊天各走一次，其中「批准後寫入向量」在 GCP 還沒有實際執行過；一個完整業務週期的穩定性；實際費用。

## Docker 資源事件與限制

曾因Docker VM59GB磁碟滿導致PG進入recovery；停止寫入後，使用者三次明確批准限定本次資源清理：兩筆3.47GB快取；清單中5個停止無掛載容器＋2個已備份舊映像＋4筆快取；再補6個下游引用快取並重試原2模型層。全部僅依精確ID，沒有volume／資料庫／Qdrant／其他專案prune。第三批後實際free9.4GB，PG正常。

重新建置Linux amd64完整映像成功，image `sha256:364fa0d2447cb8fdbfd75958f28c02e369db7b17dddb515a950f6ff65a7d3aeb`，但它早於本輪016新增程式，不能當最後候選映像。Docker總RAM僅約3.824GiB，2.3GB有界full-model probe OOMKilled/137；沒有放任其影響DB。已請使用者調整Docker memory至少12GB、建議16GB，尚未回覆。現磁碟約4.3GB；下一次最終映像重建前必須再核對足夠容量，不盲目重建或擴大清理授權。

兩份舊映像host tar仍保留，mode0600：`/tmp/oda-gcp-first-runtime-20261025.tar`、`/tmp/oda-gcp-second-runtime-20261025.tar`。恢復用 `docker image load --input`；不刪備份。

## 真實來源與人工決定

來源唯讀盤點：localhost5234 `oda_cyber`、PG16.2/head014、31表、780檔案參照中777存在；Qdrant1910points/1536dims、作用中BM25 1802docs且IDs均在向量中、cache0列。SQLite active path依scripts/dev-start.sh實際CWD確認，沒有用其他空cache取代。

結尾以readonly／REPEATABLE READ重新比對31表筆數與內容雜湊，31表均與初盤相同，`/tmp/oda-gcp-source-final-readonly.json`。只輸出筆數／雜湊，未輸出來源row或密碼；此項不代表來源缺檔已找回，也不代表向量／檔案再次整份重算。

- 3筆 `個人資料保護法施行細則.pdf`（2026-04-09、各100000bytes、無TaskFile）原檔缺失。使用者選擇全部保留先找回；已查記錄位置、資料根、Job/Documents/Downloads同名檔、Spotlight及本機CloudStorage目錄仍未找到同名路徑。沒有排除／刪除／補造；完整真資料搬移仍被此阻擋。（已被下一行的決定取代）
- 2026-12-15 Jake 改決定：這三筆不搬，只在搬移用的副本刪除，正式來源不動（取代上一項的「全部保留先找回」）。
- 5個啟用帳號符合已知公開預設密碼（這是當時盤點開發機資料庫的數字；改以雲端資料庫為來源後，副本實測是 4 個，見上方演練段落）。使用者選擇保留帳號、僅在目標重設並要求首次變更；操作步驟已記搬移手冊。啟用管理員僅確認未使用該組公開預設密碼，不代表密碼強度已驗。
- 背景編輯已排隊後，登出／停權／降權是否停止發布：Jake 已決定採嚴格重驗，任何一項發生都停止發布。2026-12-15 補上登入階段撤銷、過期、屬於他人三種情境的行為測試。
- 2026-12-15 Jake 決定：三個服務沿用專案預設服務帳戶；沿用既有 Cloud SQL 執行個體、同一個資料庫名稱與連線字串（搬移完成後以資料庫改名切換）；沿用來源的 JWT 簽章密鑰；資料庫可隨時重啟。對應的做法與後果寫在兩份 GCP 手冊。
- 本機穩定性的三組人工產品判斷保持未驗收；因新跨層變動，客觀證據正在更新，不呈現為當前可操作驗收清單。

## 尚需完成

本批唯一 Final Review 及 Final Machine Re-gate 已於 2026-12-15 完成。50MiB 完整模型背景編輯的本機結果未再讀取，不列為通過；最終 Linux 完整模型容器因本機 Docker 記憶體不足未在本機執行，改以雲端建置的映像在 Cloud Run 候選版驗證。真 GCP IAM／CORS／費用／容量／實際資料傳輸／正式切流及部署後穩定性尚未執行，不能從本機成功推論。

2026-12-16 更新：完整模型容器已在 Cloud Run 實際執行並完成清洗；IAM、CORS、實際資料傳輸已在演練中驗證。正式切換、部署後穩定性、費用與容量仍未執行。

2026-12-17 更新：故障與容量演練、正式切換已完成，見「故障與容量演練、正式切換」。仍缺真實帳號的人工操作、上線後觀察、長期穩定性與實際費用。
