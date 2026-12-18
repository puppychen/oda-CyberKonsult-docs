---
audience: both
purpose: runbook
status: review
owner: ODA Cyber Konsult
updated: 2026-12-18
---

# GCP 部署操作手冊

**部署方向已確認：沿用 `cyberkonsult`／`asia-east1`、保留 Cloud Run，完整搬移本機資料。** 上線前補齊完整模型、持久物件儲存、50 MiB 直傳、管理員初始化、分段發布、常駐工作與 WebSocket；本機實作及客觀驗證完成後，才進行真 GCP 操作。

本手冊與 [資料搬移操作](./gcp-data-migration.md) 配套使用。需求與驗證契約見 [GCP 補齊範圍](../01-specs/gcp-readiness.ref.md)。本機品質完成、人工驗收、正式部署及雲端穩定性證據分開記錄；原三組人工待驗不會因程式測試通過而自動驗收。GDrive 維持停用。

## 1. 操作順序與七項補齊

依序完成：**固定版本及本機檢查 → 查核 GCP 既有資源 → 隔離演練 → 停寫與一致備份 → 新空目標 DB 還原／016 升級 → 檔案與索引轉換 → 候選探針 → 明確啟用背景工作 → 切換流量 → 發布三前端 → 真實 GCP 全流程及故障驗證。**

| 項目 | 本次實作 | 正式切換前的必要證據 |
| --- | --- | --- |
| 完整模型／容器 | 固定中英文 `*_trf` 3.8.0、CPU torch、libmagic、非 root 與可寫暫存目錄；缺能力拒絕啟動 | 最終 Linux 映像實際載入及中英文清洗、資源量測 |
| 檔案持久性 | 私有 GCS SDK、不可變物件與 generation 參照；過期 lease 不得發布 DB pointer | 跨程序／revision 讀取、斷線重試、接手後產物一致 |
| 50 MiB 上傳 | 前端直傳 resumable session，NestJS 驗 JWT／角色並注入身分，RAG 確認實際總量與 SHA 後單一交易建立；本機保留 multipart | 真 GCS CORS／IAM、50 MiB 邊界、取消／過期／換帳號、防重複 |
| 首位管理員 | `bootstrap-admin` 只接受空 DB，強制改密碼並留稽核；另有唯讀公開 demo 密碼檢查 | 既有搬移使用者不覆寫，啟用管理員及密碼檢查通過 |
| 建置／發布 | Cloud Build 僅建置與推送；`gcp-release.mjs` 分 candidate、activate、promote，預設只印計畫 | 固定 digest／secret 數字版本、目標 UID／revision、schema 與資料證據 |
| 持續工作 | 單一 Gunicorn／清洗 worker；RAG min 1、常駐 CPU；共用正式依賴的 candidate 只開 probes，無清洗／同步副作用 | 實際 CPU／RAM、儲存故障恢復、候選與啟用版本行為 |
| 多 API 連線 | Admin 與 API Socket.IO 強制 websocket-only，保留 session／角色撤銷檢查 | 斷線、token 輪換及換執行個體重連 |

Cloud Run 的 HTTP/1 請求上限為 32 MiB，故大檔不經 API 中繼；WebSocket 仍需 HTTP/1。不可為了上傳改成整條服務 HTTP/2。參考 [配額](https://docs.cloud.google.com/run/quotas) 與 [WebSocket](https://docs.cloud.google.com/run/docs/triggering/websockets)。

**執行邊界：** 本機修正與工具已授權；雲端資源變更、真實資料傳輸、正式切流與新增外部模型用量，仍依具體操作內容授權。任何未完成的容器／資料／GCP 驗證均不得寫成已通過。

## 2. 確認部署目標與盤點

### 2.1 由環境負責人填妥

| 欄位 | 既有文件中的設定／本次狀態 |
| --- | --- |
| GCP 專案 | `cyberkonsult`；2026-12-15 已向雲端查證並建立所需資源，現況以驗證紀錄為準 |
| 區域／可用區 | `asia-east1` 已確認沿用；可用區以既有資源實際設定查核 |
| 部署型態 | 已確認：Cloud Run＋完整本機資料搬移；隔離演練用獨立資料資源 |
| 前端網站 | Chatbot `cyberkonsult`、Admin `cyberkonsult-admin`、Cleaner `cyberkonsult-cleaner`；依 `.firebaserc`，實際所有權待查核 |
| 網路／子網路 | 原規劃 `oda-vpc`、`oda-subnet-main`、`oda-subnet-run`；以實際資源為準 |
| 服務名稱 | 正式原規劃 `oda-api`、`oda-rag`、`oda-searxng`；預備環境必須用不同名稱與資料資源 |
| 資料庫 | 原規劃 `oda-cyber-db`／`oda_cyber`；PG 版本以實際為準，本機 PG 16.2 的證據不等於 PG 17 已驗證 |
| 資料是否搬移 | 已確認完整搬移，含使用者、對話、原始檔／產物、向量、SQLite BM25 及 cache；真實傳輸另經操作授權 |
| 外部模型 | 須填 LLM／Embedding 供應商、模型、維度、資料外送範圍與測試額度；本機既有額度不視為新的雲端測試授權 |
| 維護與復原 | 填停寫時間、發布人、故障聯絡人、可接受中斷及資料遺失時間；尚未核准正式 SLA |

所有命令使用 Bash。下列變數只是範例；在**獨立發布工作目錄**設定實際值，每次都明確指定 `--project`，避免依賴目前登入的預設專案。

```bash
set -euo pipefail
export PROJECT_ID='填入已確認的專案ID'
export REGION='asia-east1'
export ZONE='asia-east1-b'
export REPOSITORY='cyber-konsult'
export API_SERVICE='填入API服務名稱'
export RAG_SERVICE='填入RAG服務名稱'
export SEARCH_SERVICE='填入搜尋服務名稱'
export NETWORK='oda-vpc'
export RUN_SUBNET='oda-subnet-run'
export DATA_BUCKET='填入該環境的私有儲存桶名稱'
export SQL_INSTANCE='填入該環境的CloudSQL執行個體名稱'
export QDRANT_VM='填入Qdrant虛擬機名稱'
```

### 2.2 操作者先查核，不立即建立同名資源

在部署授權後，用有讀取權限的帳號執行；本次編寫手冊未執行這些雲端查詢。

```bash
gcloud auth list --filter=status:ACTIVE --format='value(account)'
gcloud projects describe "$PROJECT_ID" --format='value(projectId,projectNumber)'
gcloud services list --enabled --project="$PROJECT_ID" --format='value(config.name)'
gcloud run services list --project="$PROJECT_ID" --region="$REGION"
gcloud sql instances list --project="$PROJECT_ID"
gcloud compute instances list --project="$PROJECT_ID"
gcloud artifacts repositories list --project="$PROJECT_ID" --location="$REGION"
gcloud storage buckets describe "gs://$DATA_BUCKET" --project="$PROJECT_ID"
gcloud builds triggers list --project="$PROJECT_ID" --region="$REGION"
firebase hosting:sites:list --project "$PROJECT_ID"
```

有使用 global 區域的舊 Cloud Build 觸發器，也需另查該區域。確認哪些 branch／tag 會直接部署、建置服務帳戶、目的專案及服務名稱。不要執行 `firebase deploy --dry-run` 充當唯讀盤點；本機 CLI 說明指出它仍可能啟用 API。

**成功判斷**：專案 ID、服務、資料庫、儲存桶、網站與責任人全部能對應。缺資源進第 3 節；查到正式資源則保留，不照新建流程覆蓋。

## 3. 建立或補齊 GCP 基礎資源

本節由維運在 Console 操作。建立資源會產生費用；已有資源只檢查差異。先在頁面頂端確認專案 ID。

### 3.1 資源建立順序

| 順序／Console 位置 | 操作方式 | 成功判斷 |
| --- | --- | --- |
| 1. 帳單、API 和服務 | 確認帳單及預算通知；啟用 Run、Cloud Build、Artifact Registry、Compute、SQL Admin、Service Networking、Secret Manager、Storage、Logging、Monitoring API；Firebase Hosting 依第 7 節設定 | API 啟用，區域 CPU／記憶體配額足夠；預算通知不等於硬性費用上限 |
| 2. VPC 網路 | 自訂 VPC；建立 VM 子網路及 Cloud Run 子網路，後者至少 `/26`；開啟 Private Google Access，確認不與既有網段重疊 | Run 可到 SQL 私有 IP、Qdrant VM；不對網際網路開放 5432／6333／6334 |
| 3. 私人服務連線 | VPC 詳細頁 → 私人服務連線，配置不重疊的保留範圍並連接 Service Networking | Cloud SQL 可選此 VPC 私有 IP |
| 4. Cloud SQL → 建立執行個體 | 選 PostgreSQL，版本與還原演練一致；私有 IP、刪除保護、磁碟自動增加、備份及時間點復原。正式 HA 是否啟用依可接受中斷與預算決定 | 記錄私有 IP、PG 版本、備份保留、PITR 視窗及 HA 狀態；不是看到 Ready 就算還原已驗 |
| 5. SQL 資料庫／使用者 | 各環境獨立 DB；應用程式使用受限帳號，遷移使用另有 DDL 權限的帳號；連線強制 TLS 時配置相容的用戶端／連接器 | Prisma 與 SQLAlchemy 各自連線測試成功，不因 TLS 設定不同而只有其中一端可用 |
| 6. Compute Engine → VM 與磁碟 | 建 Qdrant 專用 Linux VM、獨立持久磁碟及服務帳戶。只在確認全新空磁碟後初始化檔案系統，再固定掛載與設定開機掛載 | 重啟 VM 後磁碟仍在，資料目錄沒有落在容器暫存層；不對既有磁碟執行格式化 |
| 7. Qdrant 容器 | 使用已驗證版本／digest，掛 `/qdrant/storage` 至資料磁碟，設定 API key、restart policy、快照及日誌輪替；私有 VM 的映像下載與更新需有 NAT 或受控出口 | 從 VPC 內驗證 collection 的維度／筆數、key 拒絕與快照還原；不自行建立不同維度的同名 collection |
| 8. Cloud Storage → 值區 | 建環境專用私有桶，啟用統一存取權與禁止公開存取；依資料保存政策設定 soft delete／版本保存及成本；上傳與清洗產出一併保護 | RAG 服務帳戶可以讀寫，非授權者無法下載；未批准前不加自動刪除原始檔規則 |
| 9. Artifact Registry | 建區域 Docker repository，保留發布及回退 digest；不要先啟用會刪除回退映像的清理規則 | 建置帳號可寫，執行環境可讀 |
| 10. 遷移用 VM | 同 VPC 的受控 Linux VM；Node 22、pnpm lock 指定版本、Python 3.12、uv、相容 pg_dump／pg_restore、完整發布來源及遷移檔 | 能私有連 SQL，且可執行第 4 節的檢查；無須開 SQL 公開 IP |

**沿用既有公開 IP 的 Cloud SQL 時**（不建立私人服務連線、連線字串不變）：順序 3 與「私有 IP」不適用。Cloud Run 以 Direct VPC egress `all-traffic` 經 Cloud NAT 的**保留靜態 IP** 連出，再把該 IP 加進 Cloud SQL 的授權網路；執行個體維持只接受加密連線。`gcloud sql instances patch --authorized-networks` 以傳入的清單設定授權網路，更新時要連同既有項目一起列出，漏列的既有來源會失去連線。這條路徑的資料庫流量經公開端點，保護來自 TLS、帳密與來源 IP 限制，弱於私有 IP；是否採用由負責人決定並記錄。成功判斷：從實際 Cloud Run 執行環境連線成功、Cloud SQL 看到的來源就是該靜態 IP、未列入的來源被拒絕。

**Qdrant 防火牆不能省略**：同 VPC 不會自動放行 VM 的輸入連線。Console → VPC 網路 → 防火牆 → 建立規則，選該環境 VPC、輸入方向、允許；目標限定 `qdrant` network tag，並在 Qdrant VM 的網路標記加上同一個 tag。來源填 **Cloud Run 子網路的實際完整 CIDR**（例如該環境確認為 `10.10.1.0/26` 時才填此值），通訊協定僅 `tcp:6333`。受控遷移／備份 VM 如需連線，另建立限定其來源與相同目標的規則；SSH 管理也依核准來源另設，不對 `0.0.0.0/0` 開放資料或管理埠。

成功判斷：從實際 RAG 執行環境可到 Qdrant 私有 `6333`，未授權網段被拒絕；若有上層組織 deny，須由網路管理者核准調整，不能放大來源繞過。參考 [VPC 防火牆規則](https://docs.cloud.google.com/firewall/docs/firewalls) 與 [Direct VPC 來源網段](https://docs.cloud.google.com/run/docs/configuring/vpc-direct-vpc)。

Qdrant VM 須先安裝並固定 Docker Engine 版本；Ubuntu 可依 [Docker 官方安裝方式](https://docs.docker.com/engine/install/ubuntu/) 操作。容器啟動前，確認資料磁碟已掛在選定主機目錄，再將該目錄 bind mount 到 `/qdrant/storage`。不要用 `docker-compose.prod.yml` 中的 `qdrant:latest` 當固定發布版本，也不要套用舊手冊會自行格式化磁碟的啟動腳本。

Cloud Shell 不在你的 VPC，不能直接連只有私有 IP 的 Cloud SQL；開 Cloud Shell 再 SSH 到受控 VM 才是在正確網路中執行。Cloud SQL Auth Proxy 也不能憑空提供缺少的私有網路路徑。參考 [私有 IP 連線限制](https://docs.cloud.google.com/sql/docs/postgres/configure-private-ip) 與 [Compute Engine 連線方式](https://docs.cloud.google.com/sql/docs/postgres/connect-compute-engine)。

### 3.2 Cloud Run 之間的私有呼叫

保留既有應用程式的 `X-Internal-Token` 驗證。RAG 與 SearXNG 設 **internal ingress**，API 則接收三前端的 HTTPS 請求。現有 API 的 HTTP、WS 與 health 呼叫**沒有**取得 Google OIDC ID token，SearXNG 也沒有此呼叫機制；不能直接把下游改成「要求 Google IAM 驗證」就期待它會通。

可先在預備環境驗證既有架構：下游 internal ingress＋平台允許未驗證叫用，RAG 另外檢查內部密鑰；所有內部服務限在正確網路路徑。若組織禁止此配置，停止並另做 OIDC／代理設計，不開放 RAG 公開 ingress 當作修復。

本手冊採用官方支援的一條明確路徑作預備環境範本：呼叫端 **Direct VPC egress `all-traffic`＋子網路 Private Google Access**；外部模型與網頁搜尋另由 Cloud NAT 出口。不要沿用舊建置設定的 `private-ranges-only`，卻假設一般 `run.app` 網址自然會被辨識為內部流量。其他 PSC／私有 DNS 方案需另驗。

Console 操作：VPC 建 Cloud Router → Cloud NAT，選相同區域、VPC 與需要出口的子網路；Run 部署頁 → Networking 選 Direct VPC、該子網路、全部流量。從 API 容器驗證 RAG HTTP／WebSocket 與 SearXNG；再驗證外部模型與受控搜尋能出去，外網直接呼叫 RAG／SearXNG 被拒絕。參考 [私有服務呼叫路徑](https://docs.cloud.google.com/run/docs/securing/private-networking)、[NAT 與 Run](https://docs.cloud.google.com/nat/docs/nat-product-interactions) 及 [Google IAM 呼叫所需的 token](https://docs.cloud.google.com/run/docs/authenticating/service-to-service)。

### 3.3 服務帳戶與機密

Console → IAM 與管理 → 服務帳戶，分開建立 API、RAG、SearXNG、建置及遷移身份。Secret Manager 的存取權按**單一機密**授予，Storage 讀寫按桶授予；不要給執行帳號 Owner。

負責人決定沿用專案既有的 Compute Engine 預設服務帳戶時，發布工具只接受**同一專案**的預設帳戶，套用前以服務所屬的專案編號核對。後果是各服務共用同一身份，任一服務取得的機密與值區權限其他服務也有；授權範圍要依此檢視並記錄。

| 注入位置 | 必要機密／設定 | 核對方式 |
| --- | --- | --- |
| API | `DATABASE_URL`、`JWT_SECRET`、`INTERNAL_API_KEY`、選定供應商的 `OPENAI_API_KEY` 或 `GEMINI_API_KEY` | 資料庫 URL 使用 `postgresql://`；內部 key 與 RAG 來源為同一份機密 |
| RAG | `RAG_DATABASE_URL`、`RAG_INTERNAL_API_KEY`、`RAG_QDRANT_API_KEY`、`RAG_OPENAI_API_KEY` 或 `RAG_GOOGLE_API_KEY` | Python URL 使用 `postgresql+asyncpg://`；Embedding 與 RAG reranker／LLM 實際需要的供應商 key 都要提供 |
| SearXNG | `SEARXNG_SECRET` | 獨立隨機值，不能沿用映像的示範預設 |
| 遷移 VM | 同一 DB 的遷移專用連線；必要備份位置 | 此身份可遷移，不給三前端；不要把遷移密碼放進映像 |
| GDrive | 本次不啟用同步、不新增服務帳戶 JSON | 搬移既有加密設定時仍須安全保留原 encryption key，但不得因此啟用同步 |

實際 Secret ID 不一定等於環境變數名稱，例如現有 API 建置檔寫 `PROD_DATABASE_URL`。先盤點再填對應，不另外建立同用途的矛盾版本。發布綁定**數字版本**，不使用 `latest`；兩端共享內部 key 需共同規劃輪換。

建置帳號需要 repository 寫入與 Logging 寫入；部署者需要 Run 部署權及指定服務帳戶的 actAs 權限；若另授予公開叫用 IAM，也需相應 IAM 修改權。跨專案映像另核對 repository reader 與 Cloud Run service agent。不要給僅建置的流程正式部署權。

## 4. 固定版本、備份與搬移

完整命令、前提及復原方式在 [本機資料搬移至 GCP](./gcp-data-migration.md)。使用 `move_data` 工具，預設唯讀；不得用只備份 PostgreSQL 的方式宣稱完整搬移。

1. 固定已審查來源 commit、docs commit、lockfile、模型及 Qdrant 版本；發布使用乾淨 checkout，不能把其他尚未提交變更混入。
2. 在隔離合成資料完成 DB＋檔案＋向量＋SQLite→PostgreSQL 的還原演練。停寫後用同一 PostgreSQL snapshot 產生 dump／盤點，跨儲存仍依賴停寫。
3. 使用新空目標 DB，不覆寫既有雲端資料。只在還原目標升級 Alembic `016`，來源保持原樣（來源低於 `014` 時依資料搬移手冊第 2.1 節改由中繼副本匯出）；Prisma 歷史不重建、不重跑 seed。
4. 逐表核對、不可變檔案與 generation、Qdrant IDs／payload／向量、BM25／cache 全數一致後，才可啟用受控服務；依資料搬移手冊在目標重設五個已知預設密碼帳號並要求首次變更，再開放入口。`014` 以後僅往前修復，不 downgrade。
5. 保留使用者與歷史；正式 JWT 用新密鑰並驗證舊 token 失效，或由負責人核准沿用來源密鑰（後果見資料搬移手冊第 1 節）。公開 demo 密碼或無啟用管理員時禁止發布，不自動升權或重設來源帳號。

全新空環境才可使用正式管理員工具。安全設定 `DATABASE_URL`、`BOOTSTRAP_EXPECT_HOST`、`BOOTSTRAP_EXPECT_DATABASE`、`BOOTSTRAP_ADMIN_EMAIL` 與 `BOOTSTRAP_PASSWORD_FILE`（檔案 `0600`）；在 API 最終映像或 `apps/api/` 已建置目錄執行：

```bash
node dist/operations/bootstrap-admin.js
# 確認目標及計畫後才執行建立：
node dist/operations/bootstrap-admin.js --apply
node dist/operations/check-credentials.js
```

工具不輸出密碼；已有任何使用者即拒絕 bootstrap。搬移既有帳號不可使用 `pnpm seed`。

## 5. 建置與驗證映像

三份 `cloudbuild.*.yaml` 現在只建置與推送唯一版本，不部署、不切正式流量，保留 `_IMAGE_PROJECT`、`_IMAGE_NAME` 與部署目標提示的分離。觸發器使用不可重打的版本 tag 或固定 commit；不刪遠端 tag、不推 `latest` 作為發布依據。

建置前用 Google Cloud CLI 的 `gcloud meta list-files-for-upload` 檢查 `.gcloudignore`，只上傳必要來源；不得出現 `.env`、data、備份、憑證、node_modules 或私有操作紀錄。`.dockerignore` 只控制 Docker context，不能取代此步。

```bash
# 已固定的乾淨 checkout，RELEASE_SHA 為完整 commit SHA。
gcloud builds submit . --project="$PROJECT_ID" --region="$REGION" \
  --config=cloudbuild.rag.yaml \
  --substitutions="COMMIT_SHA=$RELEASE_SHA,_IMAGE_PROJECT=$PROJECT_ID"
```

API／SearXNG 分別選 `cloudbuild.api.yaml`／`cloudbuild.searxng.yaml`。建置帳號只有 repository／logging 權限；發布使用另一個身份。記錄 Build ID、commit 與實際 Artifact Registry **digest**，不以 tag 當不可變版本。

在最終 Linux 映像執行無外部呼叫的完整模型／非 root／可寫目錄檢查：

```bash
docker run --platform linux/amd64 --memory=16g --cpus=4 \
  --entrypoint uv "$RAG_IMAGE" run --no-project --no-sync \
  --python /opt/venv/bin/python -m rag_service.operations.check_runtime
```

再接隔離 PostgreSQL、Qdrant、物件儲存，完成第 8 節。安裝成功或 `/health/ready` 不等於已走完真實清洗／模型供應商／下載流程。

## 6. Cloud Run 設定與分段發布

### 6.1 資源及持久儲存

| 服務 | 保守初始設定 | 注意事項 |
| --- | --- | --- |
| API | port 3051、1 CPU／1 GiB、min 1、初驗 max 1 | HTTP/1、HTTPS／WSS、驗證 JWT／SSE／WS 後再提高副本數 |
| RAG | port 3502、4 CPU／16 GiB、min 1、max 1、concurrency 80、timeout 300 秒 | 單一 Gunicorn／清洗 worker、`--no-cpu-throttling`；完整模型記憶體需實測；concurrency 不可調回 2，原因見下方 |
| SearXNG | port 8080、1 CPU／512 MiB、min 1、max 2 | internal ingress、獨立 secret 與受控出口 |

**API 實際設定（2026-12-17）**：1 CPU／512 MiB、常駐 1 台、最多 20 台。發布工具不管 API 的台數與記憶體，常駐台數要在服務層級另外設定（`gcloud run services update oda-api --min=1`，不會產生新版本）。20 人的量測中 API 只用到 1 台，記憶體最高 17%、CPU 最高 16%，所以沒有調到 1 GiB，也沒有把上限壓到 1 台。

容量量測（2026-12-17）：20 人同時使用並同時清洗一份檔案時錯誤為 0，後端 CPU 最高 77%；數字見驗證紀錄，不是長期容量或費用的承諾。運算執行緒 `OMP_NUM_THREADS` 設為 4，與 4 CPU、單一清洗 worker 相符。背景工作在 HTTP 回應後繼續，RAG 不可改 min 0 或只於請求時分配 CPU；min 1 也不保證永不重啟，仍須驗證 lease 接手。參考 [CPU](https://docs.cloud.google.com/run/docs/configuring/services/cpu) 與 [計費](https://docs.cloud.google.com/run/docs/configuring/billing-settings)。

**RAG 的 concurrency 不可調回 2。** RAG 只有一個執行個體，而 API 會為每位連線中的使用者各開一條 WebSocket 到 RAG（即時進度），每條連線都長期佔一個同時處理名額。2026-12-16 演練時，concurrency 為 2：兩條即時進度連線開著，其餘 30 個經 API 轉到 RAG 的查詢全部等 10 秒後被平台以 429 拒絕（紀錄訊息 `The request was aborted after waiting too long for an available instance`）。改為 80 後，12 條連線同時開著，再同時送 4 個聊天、15 個查詢與 1 筆清洗，全部成功，12 條連線都收到完成通知。清洗與個資偵測不靠這個數字節流：清洗由單一 worker 排隊，個資偵測由單一 NLP 子程序排隊。發布工具會拒絕把 concurrency 不是 80 的 RAG 版本切成正式流量。

80 是 Cloud Run 的預設值，遠高於目前十多個帳號會同時開著的連線數；上限沒有量測過。仍在單一事件迴圈內執行的工作（混合檢索的關鍵字比對、ZIP 解壓）與資料庫連線池（預設 5 條加 10 條溢出）才是實際的瓶頸，同時連線的使用者明顯增加前要重新評估。演練紀錄見 [GCP 上線準備證據](../02-testing/gcp-readiness-evidence.ai.md)。

完整模型由一個可重用的子程序執行，初次清洗、背景全文編輯及預覽共用；取消／續期失敗會終止子程序，下次工作重新載入模型。取消畫面成功後，容量可能短暫保留到舊程序確認停止，或最長到原 30 秒 lease 到期；這段時間新工作會等待，不代表取消失敗。續期單次最多 3 秒。不得只取消等待而保留舊模型運算，亦不可將 worker／Gunicorn 數量調高後沿用本次容量證據。

業務檔案使用 GCS SDK，不掛 FUSE。暫存只放 `/tmp/oda/*`；BM25 與 cache 都是 PostgreSQL。桶維持 private、uniform access、public access prevention；按桶授予 RAG `roles/storage.objectCreator`＋`roles/storage.objectViewer`，不需要廣泛刪除權。source／output 不加未核准的自動刪除規則。

Console → Storage → 桶 → 設定 CORS，或依 [官方 CORS 設定](https://docs.cloud.google.com/storage/docs/using-cors) 使用 JSON 檔。origin 明確填實際 Admin、Cleaner HTTPS 網域及需驗證的 preview origin；`RAG_UPLOAD_ALLOWED_ORIGINS` 填同一組允許來源，不使用 `*`：

```json
[{"origin":["https://實際Admin網域","https://實際Cleaner網域"],"method":["PUT","POST","GET","HEAD"],"responseHeader":["Content-Type","Range","ETag"],"maxAgeSeconds":3600}]
```

Resumable session URI 是機密，只放瀏覽器記憶體，不記日誌。登出後可能仍能傳到該私有暫存物件，**不能**繞過重新驗證的完成確認來建立業務檔；應用程式批次期限預設一小時。未完成孤兒保留在隔離 namespace，清理需另外依保存政策核准。參考 [resumable uploads](https://docs.cloud.google.com/storage/docs/resumable-uploads)。

### 6.2 明確填寫發布 manifest

`docker/release-manifest.example.json` 是結構範例，放到 repo 外私密發布目錄，依實際服務填妥；placeholder 不能直接執行。包含 project、region、service、服務 UID、預期目前 ready revision、新 revision suffix、image digest、service account、network／subnet、完整一般 env 及 secret **ID:數字版本**。API／RAG 的 `dataTarget.database` 填已驗證的 `projects/專案/instances/SQL執行個體/databases/資料庫`，`migrationManifestSha256` 填本次已比對的搬移包 checksum。不可存密鑰值。

| 位置 | 必要一般設定 |
| --- | --- |
| RAG | `RAG_DEBUG=false`、`RAG_STORAGE_BACKEND=gcs`、`RAG_GCS_BUCKET`／`RAG_GCS_PREFIX`、`RAG_UPLOAD_ALLOWED_ORIGINS`、`RAG_BM25_BACKEND=postgres`、`RAG_CACHE_BACKEND=postgres`、`RAG_REQUIRE_FULL_MODELS=true`、`RAG_MAX_WORKERS=1`、`RAG_GDRIVE_ENABLED=false`、私有 Qdrant host／port／collection 及 `RAG_QDRANT_HTTPS`、原本 Embedding 模型／維度及 LLM 設定 |
| API | `NODE_ENV=production`、`FASTAPI_BASE_URL=https://實際RAG主機`、`FASTAPI_WS_URL=wss://實際RAG主機`、`SEARXNG_URL`、三前端 `CORS_ORIGINS`、Admin／Cleaner `WS_CORS_ORIGINS`、原本 LLM 設定 |
| Secrets | API `DATABASE_URL`／`JWT_SECRET`／`INTERNAL_API_KEY`／模型 key；RAG `RAG_DATABASE_URL`／`RAG_INTERNAL_API_KEY`／Qdrant key／模型 key；SearXNG `SEARXNG_SECRET` |

向量主機沒有設 TLS 時，`RAG_QDRANT_HTTPS` 填 `false`。用戶端只要帶金鑰就走加密連線，本機位址以外不會自動改回一般連線；不填時 RAG 的就緒檢查會停在 `retrieval: down`。這個值只接受 `true`／`false`，留空會在啟動時被拒絕。填 `false` 代表金鑰在專用網路內以未加密方式傳送，防護來自防火牆只放行 Cloud Run 子網路；要加密須先替向量主機配置憑證，再改為 `true`。

`INTERNAL_API_KEY` 與 `RAG_INTERNAL_API_KEY` 指向相同內部密鑰。RAG 不接受本機 SQLite／local storage 當 Cloud Run 正式配置。`RAG_CANDIDATE_MODE`／`RAG_WORKER_ENABLED` 由發布階段自動設定，不能以流量 0% 推論無背景作業。

發布證據檔 `docker/release-evidence.example.json` 的各欄位預設不符合；必須以實際資料、檢查與授權更新，不能直接全改 true。工具核對 schema 016、品質／獨立審查、搬移、管理員／公開密碼、新 JWT 或經核准沿用、auth protocol 2，以及 24 小時內的證據。每階段先執行 `--plan`，將輸出的 `releaseProfileHash` 記入該階段證據；此雜湊綁定階段、revision、服務 UID、映像、全部設定／secret 版本、執行身分、網路與搬移目標。改設定或轉到下一階段都要重新核對，不能沿用舊雜湊或只更換 image。

工具保留既有設定，但若現有服務有 manifest 未宣告的環境變數，會在部署前拒絕。先盤點並補齊完整設定，不能為求通過逕自清除既有設定。

### 6.3 candidate → activate → promote

先在獨立資料資源完成完整功能預備驗證。正式服務若尚不存在，按第 3 節先由維運建立安全基線；發布工具只接受已查核的服務 UID，不自動建立缺乏網路／IAM 基線的新服務。

```bash
# 預設僅印出計畫，不執行 gcloud。
node scripts/gcp-release.mjs "$RELEASE_MANIFEST" candidate
# 具體操作獲授權、資料與品質前提完成後：
node scripts/gcp-release.mjs "$RELEASE_MANIFEST" candidate --apply
```

candidate 保留原流量，API／RAG 只開 probes；RAG 不派工、不啟 GDrive、不建立 collection、不接受 HTTP／WS 業務請求。Startup probe 用 ready，liveness 只用 live，避免依賴短暫故障造成無限重啟。

候選 probe 成功後，更新 manifest 的實際目前 ready revision、使用**新的 revision suffix**，補備份、停寫及背景工作啟用核准證據，明確執行：

```bash
node scripts/gcp-release.mjs "$RELEASE_MANIFEST" activate
node scripts/gcp-release.mjs "$RELEASE_MANIFEST" activate --apply
```

activate 仍不切 HTTP 流量，但會啟用背景 worker，因此已是有副作用的操作；必須先停寫、排空舊 worker，不能把它當唯讀測試。就緒及檢查成功後再更新目前 revision 證據，獨立切流：

```bash
node scripts/gcp-release.mjs "$RELEASE_MANIFEST" promote
node scripts/gcp-release.mjs "$RELEASE_MANIFEST" promote --apply
```

promote 會讀取指定 revision，核對 image digest、Ready、全部 env／secret 版本、執行身分、網路、連線逾時、HTTP 埠及 RAG 資源配置，符合該階段核准設定才切流；相同映像不能替代設定比對。順序採下游 SearXNG → RAG → API；每個服務各有 manifest、證據與操作核准。CLI 格式見 [gcloud run deploy](https://docs.cloud.google.com/sdk/gcloud/reference/run/deploy)。

### 6.4 大檔全文編輯操作與復原

Cleaner → 任務 → 檔案 → 切至「編輯」。大檔會分頁顯示，可切換頁面修改或貼上文字；按「儲存編輯」會儲存**完整全文**。上傳原檔仍是單檔／整批 50 MiB，編輯文字依既有 ZIP 解壓預算最多 200 MiB UTF-8 bytes。

畫面依序顯示準備、上傳、排隊、重新偵測。雲端正文從 Cleaner 直傳私有桶，API 僅傳 UUID、SHA256、大小與內容版本。完成前不可送審、預覽或審批；完成後正文、PII 計數及稽核一起更新。編輯與初次清洗共用一個 worker，不因新增佇列多開完整模型。

關閉／重整後可回同一任務查看背景狀態。上傳中斷時保留草稿並重試同一筆儲存；也可按「取消本次儲存」再重新儲存。偵測失敗或版本衝突會保留先前已發布內容；保留目前草稿，重新載入比較後再送出。取消已完成工作不會還原正文；不提供未核准的版本復原或自動清桶。

全文 GET 由 RAG→API→瀏覽器串流，避免 HTTP/1 非串流 32 MiB 回應限制；前方 CDN／反向代理亦須停用此路徑的緩衝。正式環境須實測超過 32 MiB 的完整讀取與尾端內容，不能只驗上傳。參考 [Cloud Run 限制](https://docs.cloud.google.com/run/quotas)。

正式網域須同時列入桶 CORS 與 `RAG_UPLOAD_ALLOWED_ORIGINS`。本機 HTTP emulator 僅供隔離測試，正式前端只接受 `https://storage.googleapis.com` 授權 URI。

## 7. 建置與部署三個前端

目前採 Firebase Hosting 三網站，前端**直接呼叫 API 網域**；`firebase.json` 只有 SPA 轉址，沒有 API 反向代理。

Console → Firebase → 選同一個已確認專案 → Hosting，確認三個網站；若新建環境，建立獨立網站並綁定 target。請在發布用乾淨 checkout 操作，避免改動原工作目錄的 `.firebaserc`。

```bash
firebase target:apply hosting chatbot '填入Chatbot網站ID' --project "$PROJECT_ID"
firebase target:apply hosting admin '填入Admin網站ID' --project "$PROJECT_ID"
firebase target:apply hosting cleaner '填入Cleaner網站ID' --project "$PROJECT_ID"
```

在**乾淨發布 checkout 根目錄**建立僅含公開網址的 `.env.production`，不可複製開發 `.env` 或整份正式機密檔：

```dotenv
VITE_API_BASE_URL=https://填入API主機
VITE_WS_URL=https://填入API主機
VITE_ADMIN_URL=https://填入Admin主機
VITE_CHATBOT_URL=https://填入Chatbot主機
VITE_CLEANER_URL=https://填入Cleaner主機
```

`VITE_WS_URL` 是 Socket.IO 的 HTTPS base URL；API 對 RAG 的 `FASTAPI_WS_URL` 才是 WSS。三個 Vite 設定都以根目錄為 envDir，漏填會可能沿用開發 localhost；`VITE_` 值會公開在瀏覽器，不得含 key。

```bash
pnpm install --frozen-lockfile
pnpm --filter @oda-cyber/contracts build
pnpm --filter @oda-cyber/admin --filter @oda-cyber/chatbot --filter @oda-cyber/cleaner build
firebase hosting:channel:deploy '填入候選頻道名稱' \
  --only chatbot,admin,cleaner --expires 7d --project "$PROJECT_ID"
```

Preview channel 仍會呼叫編譯進去的 API，不會自動隔離後端；應指向獨立預備 API。第一次取得三個頻道的實際網址後，回填 `VITE_ADMIN_URL`、`VITE_CHATBOT_URL`、`VITE_CLEANER_URL`，重新建置並再部署至同名頻道；把這三個實際 origins 加入 API HTTP／WS 白名單，跨網站 SSO 才會連到同一組預備介面。不能把測試寫入正式資料庫。

部署前核對三份 dist 沒有 localhost、私鑰或開發 API；在瀏覽器檢查 API 請求、SSE、Socket.IO、登入刷新與跨站跳轉。不能只測首頁 HTTP 200。正式切換後改用正式公開網址重建並完成同樣檢查，再發布：

```bash
firebase deploy --only hosting:chatbot,hosting:admin,hosting:cleaner --project "$PROJECT_ID"
```

多網站與 preview 命令依 [Firebase 官方說明](https://firebase.google.com/docs/hosting/multisites)。若要用自訂網域，先完成 DNS／TLS 與三端所有 URL、CORS、WS origins，再重建前端；不要只改 DNS。

## 8. GCP 必做驗證

### 8.1 機器與人工操作分開記錄

在 repo 根目錄檢查 API；RAG 從有權限及正確 VPC 路徑的操作者環境檢查。以下 `API_URL`／`RAG_URL` 是實際 HTTPS 網址：

```bash
export API_URL='填入API完整HTTPS網址'
export RAG_URL='填入RAG完整HTTPS網址'
curl --fail --silent --show-error "$API_URL/health/live"
curl --fail --silent --show-error "$API_URL/health/ready" | node scripts/check-readiness.mjs
curl --fail --silent --show-error "$RAG_URL/health/ready" | node scripts/check-readiness.mjs
curl --include --request OPTIONS "$API_URL/api/auth/login" \
  --header 'Origin: https://填入Admin主機' \
  --header 'Access-Control-Request-Method: POST' \
  --header 'Access-Control-Request-Headers: content-type,authorization,x-oda-auth-session-protocol'
```

記錄 HTTP 狀態及 JSON；`ready` 必須為 `status=ready` 且每項依賴 up。API `/health` 仍可能以 200 回報 degraded，不能當可用證據。登入路徑是 `/api/auth/login`，不是舊手冊的 `/api/v1/auth/login`。

| 驗證範圍 | 實際操作與預期 |
| --- | --- |
| 登入／角色 | 六角色登入、錯誤密碼／無權限拒絕、強制改密碼、Access Token 刷新；Admin 與 Cleaner 可各有不同帳號，切換不覆蓋原頁草稿 |
| 認證協定 | `/api/auth/refresh` 必須帶 `X-ODA-Auth-Session-Protocol: 2`；舊協定收到 426，新協定可刷新；跨分頁登出／撤銷後 HTTP、WS 都失效 |
| 完整清洗 | 上傳中英文合成資料，含不能只靠正規式辨識的人名；分類、完整模型偵測、大檔、下載內容正確；偵測／模型失效必須拒絕，不能顯示零風險成功 |
| 部分成功與復原 | 一成功一失敗批次只允許成功檔下載／送審／入庫；同一次操作重送不重建任務，取消及完成任務不復活 |
| 審核與知識庫 | 清洗者編輯正文／標籤／品質→送審→另一審核者退回→重送→批准→入庫；同人審批拒絕，審核中凍結，聊天引用只連到正確成功來源 |
| 聊天 | 三模式、多輪、真 Embedding／reranker／回答、SSE、來源、刷新後保存、全部本人標題歷史搜尋；不能看到其他人的歷史 |
| 上傳大小與下載 | 修正後的真實 GCP 全路徑驗證上限附近與超限檔案；雲端走直傳、批次確認、ZIP 及下載；本機 multipart 另驗，不只測 1 MB |
| WS／斷線 | 清洗進度、超時重連及換執行個體仍一致；核對選定的 Socket.IO transport／多機方案，Cloud Run session affinity 不能取代共享狀態或修復 polling session 遺失 |
| 資料保護 | 外網不能呼叫 RAG／搜尋，缺內部 token 的 HTTP／WS 拒絕；原始檔／桶不公開，日誌不含 token、正文或密碼 |
| GDrive | 沒有啟用同步、排程或繞過清洗審核的新入庫路徑 |

以上用合成資料，外部模型呼叫先確認供應商、金額／次數上限；禁止自行外送本機真實資料。正式功能品質與辨識準確度仍需業務判斷，不以健康檢查取代。

### 8.2 故障演練與容量

只在隔離預備環境做受控故障；不直接關閉正式 DB／刪 Pod／破壞真資料。

1. 清洗到中途停止一個工作行程；新行程應於 lease 到期後接手，保留已完成與失敗檔；記錄實測秒數，不把本機約 32 秒當雲端保證。
2. 中斷 DB／Qdrant 連線再恢復；ready 應反映不可用與恢復，不能宣告假就緒、無限重建任務或重複入庫。
3. 在不同 RAG 行程讀取相同產物並下載；驗證跨儲存的 DB pointer 與檔案實際存在。
4. WebSocket／SSE 斷線、JWT 到期、服務改版後重連；原帳號、草稿與聊天對象不串線。Cloud Run 串流仍有 request timeout，長連線不能假定永不中斷。
5. 以實際 GCP CPU／RAM 量測登入、查詢、聊天、完整模型清洗與混合負載，記錄 P95、錯誤率、RSS、佇列等待、DB connections 及成本；未確認吞吐目標前不擅訂達標結論。
6. 還原 DB＋Qdrant＋檔案至隔離目標，量測恢復時間與一致性；記錄可容忍的資料遺失時間是否符合已核准目標。

失敗時留在預備環境修復並重跑受影響路徑；不要為求通過關閉模型、權限檢查或縮小既有功能。

## 9. 正式發布及復原

### 9.1 正式切換順序

1. 發布負責人確認本機品質、隔離預備全流程、真實資料搬移演練與維護安排；另取得實際雲端操作授權。
2. 記錄三服務原 revision／digest／secret 版本及三個 Hosting release，選定相容的回退版本；完整 secret 值不得存入 docs。
3. 管制所有寫入入口、排空任務並停止舊 worker；沒有已驗證的一鍵維護模式，不可只封 UI 就假定停寫。
4. 依資料搬移手冊建立一致備份，在新空目標 DB／私有桶／向量資源還原、016 升級與比對，完成仍用預設密碼的啟用帳號的目標密碼重設（以雲端資料庫為來源時是 4 個）；負責人明確接受保留預設密碼的風險時，改以 `defaultCredentialsRiskAccepted` 記錄（見搬移手冊第 1 節）。舊資料與來源保留。三筆缺原始檔的紀錄依負責人 2026-12-15 的決定不搬（只在副本刪除），其餘缺檔仍須補齊才算通過。
5. 對 SearXNG、RAG、API 分別執行第 6.3 節的 candidate／activate／promote，逐次核對 manifest、證據與實際目前 revision。candidate 只作探針；activate 才啟用業務及背景工作，兩者不可混用。
6. API **一次切換至新版 100%**；確認舊 tag 入口及既有長連線已關閉，不留可接受舊認證協定的存活入口。對外開放（`allUsers` 的 `roles/run.invoker`）是整個服務一起生效，帶標籤的舊版本網址也會跟著開放，所以**先移除所有標籤，再開放**。
7. 使用正式網址重建／發布三前端，完成正式網域的登入、刷新、直傳、清洗審核、入庫及聊天，再恢復使用者入口。
8. 初期觀察 30～60 分鐘核心操作，並保留至少一個完整業務週期紀錄。此為觀察建議，不代表已有長期穩定性保證。

本版 refresh protocol 2 不能與缺少 rollout fence 的舊版一般 5%／95% 分流。相容回退版本也必須有同一認證拒絕邊界、GCS 參照、016 schema 及背景編輯鎖支援；見 [認證協定發布限制](./deployment.md#認證協定-rollout-fence)。不要繞過發布工具用 `latest` 或未驗證 revision 切流。

### 9.2 故障時怎麼處理

立即停止發布的情況：PII 漏處理卻顯示成功、越權／跨帳號資料、錯誤審批／重複入庫、資料遺失、持續 ready 失敗、核心功能不可用。保留受影響任務與證據，不批次刪檔／reset。

| 故障 | 復原方法與限制 |
| --- | --- |
| API 新版錯誤 | 僅切回已回補相同 protocol 2 fence、且與現有 schema 相容的 revision；沒有這個版本就停入口並往前修復，不回退任意舊版 |
| RAG 新版錯誤 | 先停止新任務與編輯並排空／停止候選 worker，再切至與 `016`、背景編輯鎖、完整模型及 GCS 儲存格式相容的版本。0% HTTP 流量不會自動停止背景工作 |
| 前端發布錯誤 | Firebase Console → 對應網站 → release history → 選已驗證相容版本 Rollback；三端各自處理且保持 protocol 2／正確 origins |
| `014` 以後資料庫問題 | 不 downgrade。保留 schema 往前修正；若必須還原，先停止寫入，將一致備份還原到另一組 DB／桶／Qdrant，驗證後再共同切換連線 |
| DB／向量／檔案不一致 | 保留來源環境，停止相關寫入；依同一停寫點的 manifest 還原及比對。不得只把 DB 復原到昨天卻仍指向今天覆寫的檔案 |
| 外部模型或搜尋異常 | 查額度、供應商狀態與網路出口；不得把空來源／零偵測冒充成功。供應商切換與重新嵌入需另評估相容性 |

相容 revision 的流量回退範例：

```bash
export COMPATIBLE_API_REVISION='填入已驗證相容的API修訂版本'
gcloud run services update-traffic "$API_SERVICE" --project="$PROJECT_ID" --region="$REGION" \
  --to-revisions="$COMPATIBLE_API_REVISION=100"
```

不要只把流量切回去就宣布結束：保留 0% 流量 revision 的最低執行個體、候選 tag、長連線或 worker 仍可能有作用。維運需在事先核准的停用流程中確認舊 worker 已停止；刪 revision 或改 IAM 等操作另核對影響與授權。Firebase 回退方法參考 [官方 CLI／Console 說明](https://firebase.google.com/docs/cli)。

## 10. 日常監控與備份

Console → Monitoring 建立儀表板／告警，指定實際收件人並送測試通知。至少監看：API 可用性與 5xx、ready 的 DB／retrieval、登入刷新失敗與 426、SSE／WS 重連、清洗失敗／佇列等待／lease 接手、記憶體與容器重啟、SQL connections／磁碟、Qdrant 容量、儲存存取失敗、外部模型額度及費用。

內部 RAG 不能靠任意公網 uptime check 直接測；由正確網路內的探測或 API ready 與受控合成操作監看。告警連到 [運維手冊](./runbook.md)，並填處置人與回應時間。只存在日誌、沒有人收到告警不算完成。

| 頻率 | 操作 |
| --- | --- |
| 每日 | 查備份／PITR 成功、核心錯誤、卡住任務、磁碟與費用；不以自動重試掩蓋一直失敗的同一檔 |
| 每次發布 | 保存來源 SHA、映像 digest、secret 版本、schema、前端 release、驗證及回退結果 |
| 定期還原演練 | DB／Qdrant／uploads／output 一起還原至隔離環境，記錄實際恢復時間、資料完整性與缺口；依正式核准頻率執行 |
| 機密輪換 | 在受控流程更新兩端 key／secret 版本，驗證登入、HTTP／WS 及現有 session 行為後才停用舊版本 |

### 目前設定（2026-12-18）

- **向量資料磁碟快照**：排程 `oda-qdrant-daily` 掛在 `oda-qdrant-data`，每天 19:00 UTC（台灣 03:00）拍一次，保留 14 天，存放 `asia-east1`；磁碟被刪除時，已拍的快照會保留。另有手動快照 `oda-qdrant-data-20261218-baseline`，不受保留期限制，不用時要另外刪除。快照拍的是執行中的磁碟，等同突然斷電當下的狀態，Qdrant 開機時會用寫入日誌補齊。
- **快照還原演練（2026-12-18）**：由 baseline 快照建立磁碟，掛到沒有服務帳戶、沒有對外 IP 的臨時主機，用同一個 Qdrant 映像（`sha256:d122138f…a4c6`）開起來。集合狀態 green、2,684 筆、1536 維、5 個欄位索引；把編號、內容雜湊與向量逐筆算成指紋，和正式主機相同。腳本在搬移工作紀錄的 `scripts/restoretest-startup.sh`、`scripts/qdrant_fingerprint.py`。
- **正式環境還原步驟**：由快照建立新磁碟 → 停止 `oda-qdrant` → 卸下 `oda-qdrant-data`（不要刪）→ 以裝置名稱 `qdrant-data` 掛上新磁碟 → 開機。開機腳本用裝置名稱找磁碟、用檔案系統 UUID 掛載，由快照還原的磁碟 UUID 與原磁碟相同。這段替換流程待演練。
- **停機通知**：可用性檢查「歐達 API 與知識庫就緒檢查」每 5 分鐘從多個地區呼叫 API 的 `/health/ready`。API 會一併檢查資料庫與 RAG，RAG 再檢查向量集合，所以向量主機、RAG、資料庫任一項異常都會讓檢查失敗。告警政策「歐達 API 或知識庫無法使用」在兩個以上地區失敗超過 1 分鐘時寄信給 Jake，恢復後自動結案。
- **尚未涵蓋**：Qdrant 磁碟用量、5xx 比例、清洗佇列、費用等其他監看項目；資料庫與上傳檔案的備份另依 Cloud SQL 與儲存桶的設定。

舊 [備份策略](./backup-strategy.md) 的 POC RTO 4 小時／RPO 24 小時、collection 名稱及路徑不能直接當 GCP 正式設定。RTO 是可接受的恢復時間，RPO 是最多可容忍的資料遺失時間；正式值、保留期、HA 與責任人需由 Jake／維運核准並完成演練。舊手冊的 US$100～110 月費不再適用完整模型配置，需以實際區域、常駐資源、NAT、SQL、備份、Storage、日誌及模型用量重估。

## 11. 發布紀錄與交接清單

以下欄位放在私密發布紀錄；可公開的摘要才附在文件，不保存 token／連線密碼／原始個資。

- 環境、專案／區域、發布人、核准人、維護開始／結束時間。
- 主程式／docs commit、lockfile、模型版本、三個 Build ID、image digest 及 Run revisions。
- 前端三個 site ID／release、實際 API／SSO／WS origins、secret **ID 與版本**。
- PG 版本、Prisma／Alembic 狀態、備份 ID／時間、隔離還原與資料比對結果。
- Qdrant collection／模型／維度、snapshot、uploads／output manifest、儲存方案驗證。
- 第 8 節實際操作／故障演練／容量結果、告警送達、相容回退版本與復原結果。
- 已知限制、人工待驗、負責人及未完成項；未完成的功能不能標成正式驗收通過。

**目前狀態（2026-12-17）：已正式切換。資料庫、RAG、API 與三個前端都在 GCP 上運作，故障與容量演練已完成；真實帳號的人工操作、上線後觀察與長期穩定性尚未完成。** 實際品質完成與環境阻擋以最新驗證紀錄為準，不以本手冊代替執行證據。
