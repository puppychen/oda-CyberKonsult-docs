---
audience: both
purpose: runbook
status: draft
owner: ODA Cyber Konsult
updated: 2026-12-15
---

# 本機資料搬移至 GCP

本流程沿用 `cyberkonsult`／`asia-east1` 與 Cloud Run，搬移本機完整資料。工具預設只產生計畫；`--apply` 才寫入備份或目標，並要求 `--writes-frozen`。這是操作者對已停寫的確認，工具不會自行停止服務。

目前先完成本機實作及隔離驗證。真實資料上傳、雲端資源變更與正式切換，須先取得該次具體操作授權。完整發布前提見 [GCP 部署手冊](./gcp-deployment.md)。

## 1. 保留什麼

- PostgreSQL：ownership contract 內實際存在的全部表及 `_prisma_migrations`，包含帳號、角色、密碼歷史、認證 Session、對話、完整訊息、提示詞、額度、稽核、任務、檔案、審核、法規效期、測試及 GDrive 歷史。`005` 已移除的兩個舊規則表不補造；若來源實際仍保留，也一併盤點搬移。
- 檔案：來源、清洗產物與已完成編輯的持久輸入，以 SHA256 與大小逐份驗證。檔名、標籤、ZIP 來源等業務欄位保留；僅目標 DB 的三個儲存參照欄位改成固定 generation 的 GCS 參照。
- Qdrant：同版本、同 collection、同維度、全部 point ID、payload、向量及 payload 索引。不重新呼叫 Embedding API。
- 本機 SQLite：BM25 文件、tokens、詞頻、文件頻率與 IDF；Embedding cache 的內容 hash、模型、維度與向量，合併至目標 PostgreSQL 的對應表。相同 key 內容不同時停止。

來源僅讀取，不升級、改路徑、重洗或補造缺檔。GDrive 維持停用。時間欄位保留原值，不把既有 UTC 時間改成臺北時間；法規「今天」的判斷由程式使用 `Asia/Taipei`。

搬移後預設改用新的正式 JWT 簽章密鑰，要求所有使用者重新登入；原密碼與帳號歷史保留。舊 Session 不刪除來湊成一致，舊 JWT 因簽章不同而失效。

負責人明確核准時可沿用來源的簽章密鑰：發布證據填 `jwtSecretReuseApproved: true`，不得同時把 `jwtRotationVerified` 寫成已驗證。沿用的後果是切換前簽發、尚未過期的登入憑證在切換後仍然有效，使用者不會被強制重新登入；停用帳號、`tokenVersion` 遞增與 Session 撤銷仍照常生效。需要全員重新登入時另行規劃（例如在目標遞增使用者的 `tokenVersion`），並把該異動記為完整性比對後的核准差異。

負責人被告知風險後仍決定讓啟用帳號保留公開預設密碼時：發布證據如實填 `defaultCredentialsAbsent: false`，另填 `defaultCredentialsRiskAccepted: true`，並記下決定的人與時間。後果是知道該密碼的人可以從網路登入這些帳號。沒有明確決定時不得填寫，工具會拒絕發布。

## 2. 操作前準備

1. 固定主程式與 docs commit、Node／pnpm／uv lockfile、模型與 Qdrant 版本。
2. 先用合成資料在全新隔離 DB、私有測試桶與獨立 Qdrant 演練本流程。
3. 為正式搬移安排停寫：先停止新增任務／編輯的入口，讓現有清洗 lease 排空、背景編輯完成或由擁有者正常取消，再停止 API、RAG worker、同步與其他寫入者。不要直接改任務狀態或刪 lease。
4. 目標 API、worker、同步保持關閉。既有 Cloud SQL 執行個體可沿用，但還原要使用**新的空資料庫**；不得清空既有雲端資料。若雲端已有業務資料，先確認保留／合併需求。來源本身就在同一個執行個體時，切換依第 8 節以資料庫改名交換。
5. 備份工作目錄位於 repo 外，目錄權限 `0700`，檔案 `0600`。不得放進 Git、文件同步或公開下載位置。
6. 安裝與來源相容的 `pg_dump`、`pg_restore`；原生工具不在 PATH 時，可明確指定本機既有 PostgreSQL 容器作為工具來源。
7. 搬移角色必須能唯讀執行 `pg_control_system()`；工具以 PostgreSQL 初始化時的 system identifier、DB OID 與名稱辨識來源，不依賴可變 IP。若權限不足就停止，由管理者安排最小必要權限，不降級為網址字串比對。參考 [PostgreSQL control data functions](https://www.postgresql.org/docs/16/functions-info.html#FUNCTIONS-PG-CONTROL)。

密鑰只透過安全環境變數／Secret Manager 注入，不寫進命令列值、文件、映像或發布 manifest。`ODA_SOURCE_DATABASE_URL`／`ODA_TARGET_DATABASE_URL` 使用 PostgreSQL URL；帳密特殊字元必須 URL encode。不要開啟 `set -x`。

已安裝依賴後，在 repo 的 `python/` 目錄操作：

```bash
uv sync --frozen --inexact --package rag-service
uv run --no-sync --package rag-service -m rag_service.operations.move_data --help
```

`--inexact` 保留本機另裝的完整模型。正式容器已包含模型，不執行小模型替換。

### 2.1 來源 schema 低於 014 時：先建立中繼副本

匯出工具只接受 schema `014`～`016` 的來源，而來源依第 1 節不得升級。來源仍在較舊版本（例如 `012`）時，改對一份**內容相同的中繼副本**升級與匯出，來源本身維持唯讀。完整性的保證因此分成三段，缺一段就停止：

| 段落 | 證明什麼 | 證據 |
| --- | --- | --- |
| 來源 → 中繼副本 | 副本升級前與來源逐表相同 | 兩份指紋比對結果為 `identical: true` |
| 中繼副本 → 備份包 → 目標 | 匯出、還原與調整沒有改到內容 | `move_data` 既有的盤點、checksum 與逐表比對 |
| 匯出期間的來源 | 停寫確實生效，沒有晚到的寫入 | 匯出前後兩份來源指紋相同 |

指紋工具只讀取：在單一 repeatable-read 唯讀交易內，對 `public` 全部資料表計算筆數與內容雜湊。輸出檔只有表名、筆數、雜湊與任務狀態統計，不含資料內容；檔案以 `0600` 建立，不覆寫既有檔。連線字串由 `ODA_FINGERPRINT_DATABASE_URL` 安全注入，`EVIDENCE_DIR` 與備份目錄同樣放在 repo 外。

1. 依本節第 3 點停寫後，先對來源取指紋。`--require-idle` 在仍有處理中的清洗任務或未完成的背景編輯時以非零結束，此時不得繼續：

   ```bash
   uv run --no-sync --package rag-service -m rag_service.operations.db_fingerprint \
     snapshot --require-idle --out "$EVIDENCE_DIR/source-before.json"
   ```

   來源低於 `014` 時還沒有 lease 欄位，匯出工具的 lease 檢查對升級後的副本一定通過；「處理中任務為 0」要以這一步為準。
2. 用與伺服器相同主版本的 `pg_dump` 匯出來源，還原到**新的空資料庫**（中繼副本）。不沿用既有資料庫，不覆寫來源。
   Cloud SQL 會在每個新資料庫預先建立自己的 schema 與擴充套件，整庫還原會因物件已存在而整筆取消；只匯出 `public` 也會因匯出檔帶有 `CREATE SCHEMA public` 而失敗。做法是整庫匯出、還原時只取應用程式所在的 `public`：

   ```bash
   set -o pipefail   # 匯出失敗時整行要回報失敗，不能只看還原的結束碼；做完用 set +o pipefail 還原
   # SOURCE_DB 是來源資料庫名稱，COPY_DB 是剛建立的中繼副本名稱（同一個執行個體、同一組帳號）
   pg_dump --format=custom --no-owner --no-acl --dbname "$SOURCE_DB" \
     | pg_restore --exit-on-error --single-transaction --no-owner --no-acl --schema=public --dbname "$COPY_DB"
   ```

   連線位址、帳號與密碼由 `PGHOST`／`PGPORT`／`PGUSER`／`PGPASSWORD` 安全注入，不寫在命令列。
3. 把 `ODA_FINGERPRINT_DATABASE_URL` 改指向中繼副本，取指紋並比對。有任何差異就停止，保留兩個資料庫供查，不升級副本：

   ```bash
   uv run --no-sync --package rag-service -m rag_service.operations.db_fingerprint \
     snapshot --out "$EVIDENCE_DIR/copy-before-upgrade.json"
   uv run --no-sync --package rag-service -m rag_service.operations.db_fingerprint \
     compare "$EVIDENCE_DIR/source-before.json" "$EVIDENCE_DIR/copy-before-upgrade.json"
   ```

4. **只對中繼副本**升級到 `014`。安全注入指向副本的 `RAG_DATABASE_URL`，在 `python/rag-service/` 直接執行 Alembic。這裡不走共同遷移入口：該入口一律升到最新版，要求的也是既有正式庫的備份與演練證明。

   ```bash
   uv run --no-sync --package rag-service alembic current
   uv run --no-sync --package rag-service alembic upgrade 014
   uv run --no-sync --package rag-service alembic current
   ```

5. 以中繼副本作為 `ODA_SOURCE_DATABASE_URL` 執行第 3、4 節；檔案、SQLite 與 Qdrant 仍取自原環境。
6. 備份包驗證通過後，把 `ODA_FINGERPRINT_DATABASE_URL` 改回來源，再取一次指紋並與第 1 步比對，確認匯出期間來源沒有被寫入：

   ```bash
   uv run --no-sync --package rag-service -m rag_service.operations.db_fingerprint \
     snapshot --require-idle --out "$EVIDENCE_DIR/source-after-export.json"
   uv run --no-sync --package rag-service -m rag_service.operations.db_fingerprint \
     compare "$EVIDENCE_DIR/source-before.json" "$EVIDENCE_DIR/source-after-export.json"
   ```

三份指紋檔的 SHA-256、兩次比對結果與中繼副本的資料庫名稱記入發布紀錄；兩次比對都通過，發布證據的 `migrationVerified` 才可填 true。中繼副本與來源都保留，不因搬移完成而刪除。

舊版本升到 `014` 對真實資料列是否全部成功，以演練時在副本上的實際執行結果為準，不以合成資料的結果代替。

## 3. 先做帳號與來源盤點

將 `DATABASE_URL` 安全設定為欲檢查的來源 DB，在 `apps/api/` 執行已建置的唯讀工具：

```bash
node dist/operations/check-credentials.js
```

有使用者但無啟用中的管理員，或仍有啟用中的公開 demo 密碼，必須先處理再上線。工具只回報 ID，不改角色、不重設帳號。此檢查僅辨識目前 seed 的公開密碼，不能證明所有既有密碼都足夠強。

新空環境可使用 `bootstrap-admin`；完整搬移已有使用者時**不可**執行 seed 或 bootstrap。處理例外要走正常帳號／改密碼流程，來源與目標的任何修正另留紀錄。

填妥實際絕對路徑：

```bash
export BUNDLE_DIR='/私密備份目錄/oda-move-時間戳'
export SOURCE_BASE='/原RAG服務的工作目錄'
export SOURCE_UPLOAD_DIR='/原RAG來源檔目錄'
export SOURCE_OUTPUT_DIR='/原RAG清洗成果目錄'
export SOURCE_BM25='/原RAG快取目錄/bm25_index.db'
export SOURCE_CACHE='/原RAG快取目錄/embedding_cache.db'
export SOURCE_QDRANT_URL='http://127.0.0.1:6333'
export SOURCE_COLLECTION='oda_documents'
```

`SOURCE_BASE` 是資料庫內相對路徑的基準，不能只用目前 shell 目錄猜。SQLite 檔案缺少時會停止；只有確認來源本來就是空索引／快取時，才可對該欄位明確填 `-`，不得用此方式跳過未知或遺失資料。

先執行預設唯讀計畫，不帶 `--apply`：

```bash
uv run --no-sync --package rag-service -m rag_service.operations.move_data export \
  --bundle "$BUNDLE_DIR" --source-base "$SOURCE_BASE" \
  --file-root "$SOURCE_UPLOAD_DIR" --file-root "$SOURCE_OUTPUT_DIR" \
  --bm25 "$SOURCE_BM25" --cache "$SOURCE_CACHE" \
  --qdrant-url "$SOURCE_QDRANT_URL" --collection "$SOURCE_COLLECTION"
```

遇到未知資料表、不完整 schema、無管理員、未排空 lease、缺檔、越界路徑、索引衝突或向量不一致，立即停止。不要略過錯誤重新產生一份看似完整的備份。

資料庫記錄的檔案不一定都在原主機上。匯出前逐筆核對路徑存在、大小與資料庫記錄相符；缺的檔從其他已確認的來源補齊到同一個暫存目錄，再以該目錄作為 `--source-base`，並留下每個檔取自哪裡的清單。2026-12-15 的盤點有 49 個檔（2026 年 2、3 月建立的 22 筆上傳與其 27 筆清洗成果）只存在開發機的程式庫資料目錄。

## 4. 建立一致備份包

同一條 export 命令加 `--apply --writes-frozen`。工具在同一個 PostgreSQL 唯讀快照內盤點並執行 `pg_dump`；Qdrant 與 SQLite 的跨儲存一致性仍依賴已停寫。

如果 PostgreSQL 原生工具僅在本機容器內，export／restore-db 另外加上：

```bash
--pg-tools-container '實際PostgreSQL容器名稱' \
--pg-tool-host '127.0.0.1' --pg-tool-port 5432
```

這裡的 host／port 是**容器內**看見的資料庫位址，與主機的 `5234` 映射埠不同；資料庫名稱及使用者仍取自明確的來源／目標 URL。工具不刪除容器或備份。

成功回應包含 `manifest_sha256`，存於私密發布紀錄。備份包格式為 2，內有 `database.dump`、全部資料表盤點、索引／快取、完整向量、檔案與 `manifest.json`，並記錄來源 PostgreSQL 身分及 Qdrant 行程 UUID。後續每一步必須提供當時記錄的 checksum，不以「重新算一個值」掩蓋被修改的備份。

```bash
uv run --no-sync --package rag-service -m rag_service.operations.move_data verify \
  --bundle "$BUNDLE_DIR" --manifest-sha256 "$MANIFEST_SHA256"
```

驗證後，才以核准的加密傳輸方式送至 VPC 內受控遷移 VM。不要寄出備份或上傳公開桶；不要把本機真實資料送至模型測試。

## 5. 還原目標 DB，再升級 016

安全注入目標 `ODA_TARGET_DATABASE_URL`。每次明確填預期 host、port、database；工具同時比對實際 DB 身分，拒絕以主機別名繞回來源。

```bash
uv run --no-sync --package rag-service -m rag_service.operations.move_data restore-db \
  --bundle "$BUNDLE_DIR" --manifest-sha256 "$MANIFEST_SHA256" \
  --expect-host "$TARGET_DB_HOST" --expect-port "$TARGET_DB_PORT" \
  --expect-database "$TARGET_DB_NAME"
```

確認計畫後，同一命令加 `--apply --writes-frozen`。只接受空 DB（`public` 內沒有任何資料表），以單一交易還原 `public` 內的全部 schema／資料；代管服務在新資料庫預先建立的 schema 與擴充套件不還原、也不覆寫。隨後逐表核對筆數與內容。

加 `--apply` 之前先看備份檔裡 `public` 以外還有什麼。只還原 `public` 代表其他項目會被略過且不會報錯，逐表核對也看不出來：

```bash
pg_restore --list "$BUNDLE/database.dump" | grep -vE '^;| public '
```

列出的只能是代管服務自己的 schema／擴充套件（Cloud SQL 實測是 `google_vacuum_mgmt` 的三項）；來源不是 Cloud SQL 時可能多一項內建的 `plpgsql`，可以忽略。出現應用程式用到的擴充套件或其他 schema 的物件就停下，先在目標資料庫補齊再還原。還原後另外比對來源與目標 `public` 的欄位、索引、限制條件定義與資料表擁有者；這幾項不在工具的核對範圍內。重複 restore-db 會拒絕覆寫既有 DB，應先確認第一次結果。

來源 head `014` 保持原樣；工具也接受完整的 `015`／`016` 來源，更舊的來源依第 2.1 節改由中繼副本匯出。**只對還原後的目標**升級 `016`，新增直傳批次、背景編輯工作及內容版本欄位，不重洗歷史。安全注入指向同一目標的 `RAG_DATABASE_URL`，進入 `python/rag-service/`：

```bash
uv run --no-sync --package rag-service alembic current
uv run --no-sync --package rag-service alembic upgrade head
uv run --no-sync --package rag-service alembic current
```

此處使用已還原、固定且完整的 Prisma 歷史，不重跑 seed／Prisma 初始化。一般共同遷移仍走 guarded migration 入口；不可 `migrate dev`、`db push`、reset、downgrade 或覆寫歷史 SQL。`014` 以後採往前修復。

## 6. 搬移檔案及 SQLite 索引／快取

遷移身份只可存取指定私有桶／namespace。安全設定 `RAG_STORAGE_BACKEND=gcs`、`RAG_GCS_BUCKET`、`RAG_GCS_PREFIX`；不可配置正式 storage emulator。

```bash
uv run --no-sync --package rag-service -m rag_service.operations.move_data adapt \
  --bundle "$BUNDLE_DIR" --manifest-sha256 "$MANIFEST_SHA256" \
  --expect-host "$TARGET_DB_HOST" --expect-port "$TARGET_DB_PORT" \
  --expect-database "$TARGET_DB_NAME" --expect-bucket "$DATA_BUCKET"
```

確認後加 `--apply --writes-frozen`。工具先比對目標仍與來源一致，再以不可變物件寫入、固定 generation，單一 DB 交易更新檔案參照與匯入索引。只允許 `files.storage_path`、`task_files.output_path`、`review_edits.input_path` 三個參照欄位改變；舊 schema 新增的內容版本初始化為 0，工作參照為空，其餘歷史與業務內容不得跟著變動。來源已有編輯工作時全部保留；未完成的工作須完成或取消後才匯出。

中途失敗保留備份及私有孤兒物件，目標仍停止服務；修復原因後以**同一備份／namespace**重跑 adapt。不要廣泛刪桶或把重跑改成覆寫 DB。

索引與快取以每 1,000 筆一批寫入，寫入後逐表比對內容再提交。2026-12-15 實測：243,036 筆、單次往返約 14 毫秒的連線，檔案加索引共 57 秒（逐筆寫入時估計約 56 分鐘）。物件以內容雜湊命名且不覆寫，同一批內容重跑會直接沿用既有物件。

兩項已知限制：

- 在維運人員的電腦執行時，寫入值區用的是應用程式預設憑證；過期會在這一步才失敗，執行前先確認 `gcloud auth application-default print-access-token` 可用。
- 索引比對把來源 SQLite 的數值與資料庫讀回的數值以文字比較。`bm25_vocabulary.idf` 剛好是整數值（例如 `1.0`）時會被判為不一致而中止，不會寫入錯誤資料。2026-12-15 的來源這張表是空的，未觸發；來源有資料時先修比對方式再搬。

## 7. 還原 Qdrant

使用與來源完全相同的 Qdrant 版本及新／隔離 collection 目標。此步要能同時唯讀連到 manifest 記錄的來源與目標；來源是本機 localhost 時，回到原匯出主機，以已核准的 VPN／SSH tunnel 連目標私有端點，不能在另一台 VM 把 localhost 當成原來源。API key 分別由 `ODA_SOURCE_QDRANT_KEY`、`ODA_TARGET_QDRANT_KEY` 注入：

```bash
uv run --no-sync --package rag-service -m rag_service.operations.move_data restore-vectors \
  --bundle "$BUNDLE_DIR" --manifest-sha256 "$MANIFEST_SHA256" \
  --qdrant-url "$TARGET_QDRANT_URL" --expect-qdrant-url "$TARGET_QDRANT_URL"
```

確認後加 `--apply --writes-frozen`。寫入前先解析端點別名，再透過唯讀 telemetry 核對來源行程 UUID 與備份一致、目標為不同實例，並再次確認來源未重啟；來源不可連、身分不確定或兩端其實相同都會停止。Qdrant UUID 每次啟動重新產生，因此來源重啟後須重新停寫、匯出及驗證整份備份，不能改 manifest 繞過；見 [Qdrant usage statistics](https://qdrant.tech/documentation/ops-configuration/usage-statistics/)。

既有同 ID 資料若不同，或 collection 維度／設定不同，也會停止；不刪 collection。重跑可以補齊中斷的同一批向量；完成後逐份比對 ID、payload、向量。

從維運人員的電腦經 IAP 通道連私有向量主機時，`gcloud compute start-iap-tunnel` 在 SDK 531 會停在內建的連線測試（通道本身可用），加上 `--iap-tunnel-disable-connection-check` 啟動。來源與目標用不同的本機連接埠，兩端都要從同一台電腦連得到。

## 8. 交接與復原

### 本次既有資料的必要處理

以下兩項是 2026-10 以本機資料盤點的結果。2026-12 起搬移來源改為正式雲端資料庫與原主機上的檔案、向量，缺檔與預設密碼帳號須以該來源重新盤點（第 3 節），結果另記；處理原則不變。

2026-10 時使用者要求三筆缺原始檔紀錄全部保留、先找回原檔再搬。三筆皆為 `個人資料保護法施行細則.pdf`，2026-04-09 上傳、各 100000 bytes、沒有關聯清洗任務；來源記錄路徑、專案資料目錄，以及 Job／Documents／Downloads 的同名檔案與 Spotlight 都找不到。

2026-12-15 以正式來源重新盤點後，負責人改定**這三筆不搬**：記錄路徑在 `/tmp`，原主機的上傳目錄與專案目錄沒有這些檔，關鍵字索引也沒有它們的內容。做法是只在中繼副本刪除這三筆 `files`，外鍵會連帶刪除 `migration_011_regulation_type_backfill` 的 3 筆；刪除前的內容另存。來源資料庫不動，切換後保留下來的舊資料庫仍有這三筆。目標比來源少這 6 列，屬核准差異。仍不得以網路下載的同名法規或自製空檔替代。

使用者亦確認五個仍使用已知公開預設密碼的啟用帳號（2 顧問、2 一般使用者、1 審核者）保留，**只在搬移目標**重設並要求首次變更。2026-12-15 以正式來源檢查的結果是 10 個帳號、啟用中的管理員存在，仍用公開預設密碼的啟用帳號 4 個（一般使用者 2、基本使用者 1、審核者 1），處理方式相同。先完成原始資料完整性比對，再在隔離目標啟用受控 API 及 Admin：

1. 以原有啟用管理員登入目標 Admin → 使用者管理 → 逐一確認五個對象並開啟編輯。
2. 在「重設密碼」及「確認新密碼」填入各帳號不同的新強密碼，保持「要求下次登入變更密碼」啟用後儲存。不要在聊天、docs 或一般日誌記錄密碼。
3. 在目標執行帳號唯讀檢查，確認啟用管理員存在、啟用帳號不再符合已知公開預設密碼；逐一驗證五個帳號登入後必須先變更密碼。
4. 將這五筆目標安全異動記為完整性比對後的核准差異，不改來源、不刪帳號／歷史，也不重跑資料 adapt 覆蓋安全異動。

管理員目前僅確認未使用該組已知公開預設密碼，未據此宣稱其密碼強度已通過。未完成目標安全處理前不得正式開放使用者入口。

### 來源與目標在同一個執行個體：以資料庫改名切換

應用程式的連線設定要維持不變時，搬移完成的目標先使用暫時名稱，切換時以改名交換，不搬動資料：

1. 進入維護時段並停寫，確認來源名稱上的連線數為 0（包含連線池）。`ALTER DATABASE … RENAME` 在仍有連線時會失敗；不強制中斷來源不明的連線。
2. 來源改為帶日期的保留名稱，目標改為原名稱。兩個資料庫都保留。
3. 改名後重跑第 6 節的 `adapt`，**不帶 `--apply`**，`--expect-database` 填最終名稱，確認工具仍接受這個目標、內容與備份包一致，再啟用服務。
4. 發布 manifest 的 `dataTarget.database` 填最終名稱。

復原：尚無新寫入時，停止服務後把兩個名稱改回即可。切換後已有新寫入時依下方判斷處理，不直接改回。保留名稱的來源與中繼副本在保存期滿後的刪除另行逐項核准。

### 發布與還原判斷

確認全部表、檔案、向量、BM25、快取一致，帳號唯讀檢查通過、JWT 使用新密鑰或已記錄核准沿用、GDrive 停用後，再進入候選探針與隔離合成操作。真實 GCP 必驗 50 MiB 邊界、CORS／IAM、跨 revision 讀取、工作程序中斷接手、三前端登入與全流程。

切換前失敗：來源保持原資料，目標繼續停用，保留證據修復／重演練。切換後有新寫入時，不直接切回舊 DB 造成資料遺失；先停寫、備份新增資料，再依核准復原方案處理。DB／桶／Qdrant 必須是同一組一致版本，不能只回退其中一個。

發布紀錄保存 backup checksum、指紋檔 checksum（使用中繼副本時）、來源／目標身分、schema、全部比對結果、實測恢復時間及操作者。正式 RTO／RPO、費用與容量仍依真 GCP 演練確認，不用本機數字代替。
