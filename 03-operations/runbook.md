---
audience: both
purpose: runbook
status: approved
owner: ODA Cyber Konsult
---

# 運維手冊 (Runbook)

> **ODA Cyber Konsult - 資安助手 RAG 系統**
>
> 文件版本：1.3.0
> 建立日期：2026-03-01
> 最後更新：2026-10-21
> 文件類型：運維手冊（Operations Runbook）

> **TL;DR**：用 `/health/live` 判斷存活、`/health/ready` 判斷必要依賴是否可用；ready 503 時先查 DB／檢索，不以 `/health` 的 HTTP 200 宣告就緒。Access Token 60 分鐘到期會自動刷新；身分改變時保留原頁與草稿並鎖定原帳號，網路／429／5xx 不應清空頁面。

---

## 1. 服務拓撲與埠位

```
使用者 ──→ [Nginx/Caddy :80/443]
               │
               ├──→ NestJS API (:3051)
               │         │
               │         ├──→ RAG Service / FastAPI (:3502)
               │         │         │
               │         │         ├──→ Qdrant (:6333/6334)
               │         │         └──→ PostgreSQL (:5432)
               │         │
               │         ├──→ Gemini / OpenAI API (HTTPS)
               │         ├──→ SearXNG (:8080, Docker 內部)
               │         └──→ PostgreSQL (:5432)
               │
               ├──→ Admin Dashboard (靜態, :5501 dev)
               ├──→ Chatbot UI (靜態, :5502 dev)
               └──→ Cleaner App (靜態, :5503 dev)
```

### 服務清單

| 服務 | Port | 技術 | 管理方式 | 關鍵性 |
|------|------|------|---------|--------|
| NestJS API | 3051 | NestJS 11 | PM2 / Docker | 核心 |
| RAG Service | 3502 | FastAPI | Gunicorn + Uvicorn / Docker | 核心 |
| PostgreSQL | 5432 | PostgreSQL 17 | Docker / Cloud SQL | 核心 |
| Qdrant | 6333/6334 | Qdrant | Docker | 核心 |
| SearXNG | 8080 | SearXNG | Docker（僅內部） | 輔助 |
| Admin Dashboard | 5501 (dev) | React + Vite | Nginx 靜態 | 管理 |
| Chatbot UI | 5502 (dev) | React + Vite | Nginx 靜態 | 使用者面向 |
| Cleaner App | 5503 (dev) | React + Vite | Nginx 靜態 | 管理 |

---

## 2. 健康檢查端點

### 2.1 NestJS API

| 端點 | 方法 | 說明 | 預期回應 |
|------|------|------|---------|
| `GET /health` | HTTP | 綜合健康檢查（DB + RAG） | `{"status":"healthy"}` |
| `GET /health/live` | HTTP | 存活探針（Kubernetes） | `{"status":"ok"}` |
| `GET /health/ready` | HTTP | 就緒探針（DB + RAG 必要能力） | 全部可用 200／`ready`；任一不可用 503 |

```bash
# 快速檢查
curl -sSf http://localhost:3051/health/ready

# 預期回應
# {
#   "status": "ready",
#   "checks": {
#     "database": { "status": "up" },
#     "ragService": { "status": "up" }
#   }
# }
```

### 2.2 RAG Service (FastAPI)

```bash
curl -s http://localhost:3502/health
# {"status":"ok","service":"CyberKonsult RAG Service"}
curl -sSf http://localhost:3502/health/ready
# {"status":"ready","checks":{"database":"up","retrieval":"up"}}
```

`/health` 與 `/health/live` 是存活資訊。RAG ready 另驗證任務恢復必需的 DB 欄位、已初始化的檢索元件與 Qdrant 成功狀態；元件回傳 `error` 物件不能算成功。DB／Qdrant 暫時不可用時 ready 為 503，依賴恢復後重試；不需關閉驗證或重新建立使用者任務。這不代表外部 LLM 正確率或正式 SLA 已驗證。

### 本機啟動、遷移與任務恢復

先停止舊版清洗 worker，依既有備份流程保存資料，並在獨立 DB 預演升級及檢查差異。新增 Alembic `014` 是執行新版任務恢復的前提；不能把新版 worker 直接連到缺欄位的舊 DB。不要使用 `prisma migrate dev`／`db push` 重整共享 schema。

```bash
# 根目錄：只產生 Prisma 自己管理範圍的差異，不執行差異 SQL。
pnpm --filter @oda-cyber/api prisma:plan

# Python workspace：預檢不套用。
cd python
uv run --package rag-service python -m rag_service.db.migrate

# 僅在備份已驗證、隔離環境已演練升級到目前 head 後套用；值必須等於目前 head（現為 016）。
ODA_MIGRATION_BACKUP=/absolute/path/to/verified-backup.dump \
ODA_MIGRATION_REHEARSED=016 \
uv run --package rag-service python -m rag_service.db.migrate --apply
```

2026-10-21 本機已使用 PostgreSQL 16.2 容器內同版 `pg_dump`／`pg_restore` 完成私密全量備份與獨立DB還原，核對30表既有欄位資料後升級來源DB到014；未啟動來源資料處理。17.5 client 產生的備份因 `transaction_timeout` 與16.2不相容而中止過一次，來源當時未修改，失敗還原DB亦保留。執行時應優先用與伺服器相符的備份／還原工具。完整本機證據及限制見 [記錄](../02-testing/local-stability-evidence.ai.md)。

備份環境變數是操作者對已完成前提的聲明，工具不會替代備份還原驗證。既有 DB 的混合舊歷史未完整套用、版本不明或 Prisma migration 未完成時會停止，應先釐清基線。schema 已到 head 且無待套用項目時正常 no-op。全新 DB 重播須另驗，不以既有 DB 的 013→014 成功外推；目前證據狀態見 [本機穩定性記錄](../02-testing/local-stability-evidence.ai.md)。

所有 worker 使用相同 `RAG_MAX_WORKERS`。續期每 5 秒、lease 預設 30 秒到期、掃描每 2 秒；本機依賴初始化後的恢復目標 60 秒，排隊時間另計。取消提交共享 DB 後即生效；長同步步驟可以結束，但失效 worker 不得發布成果或倒退終態。完成／失敗檔保留原完成點，審核凍結與已取消／終止任務不復活。不要以手改 Task 狀態或刪除產物作為一般恢復方式。

`FASTAPI_BASE_URL` 與 `FASTAPI_WS_URL` 必須指向同一組本機 RAG 服務；獨立測試埠不能只改 HTTP 位址。上游進度斷線後會在重驗身分後重訂閱；單一登出會使該 session 的 HTTP 失效，WS 在轉發前及最遲下一次定期檢查時失效，其他 session 不應被撤銷。

啟動完成後，在根目錄執行 `pnpm smoke`。smoke 驗 ready 內文與依賴狀態，不只檢查 HTTP 200；測試環境可設定 `ODA_API_BASE_URL`／`ODA_RAG_BASE_URL`。大檔清洗若超出 NLP 能力須明確失敗，不以 pattern-only 降級冒充成功；目前吞吐限制及待確認取捨同見證據記錄。

### 2.3 Qdrant

```bash
curl -s http://localhost:6333/healthz
# healthz check passed
```

### 2.4 PostgreSQL

```bash
docker exec <container_name> psql -U postgres -c "SELECT 1"
# 或使用 pg_isready
pg_isready -h localhost -p 5432
```

### 2.5 Kubernetes 探針設定

```yaml
livenessProbe:
  httpGet:
    path: /health/live
    port: 3051
  initialDelaySeconds: 10
  periodSeconds: 30

readinessProbe:
  httpGet:
    path: /health/ready
    port: 3051
  initialDelaySeconds: 5
  periodSeconds: 10
```

---

## 3. 常見故障排除

### 3.1 NestJS API 無回應

**症狀**：`curl http://localhost:3051/health` 無回應或超時

**排查步驟**：
1. 檢查程序是否存在：`lsof -i :3051` 或 `pm2 status`
2. 檢查日誌：`pm2 logs oda-api --lines 50` 或 `docker logs <container>`
3. 檢查 DB 連線：確認 `DATABASE_URL` 環境變數正確
4. 檢查記憶體：`free -m`，NestJS 建議至少 512MB

**解決方案**：
```bash
# 重啟服務
pm2 restart oda-api
# 或 Docker
docker restart oda-api
```

### 3.2 RAG Service 連線失敗

**症狀**：`/health` 回傳 `ragService: { status: "down" }`

**排查步驟**：
1. 確認 RAG Service 運行中：`lsof -i :3502`
2. 確認 `FASTAPI_BASE_URL` 環境變數指向正確位址
3. 檢查 RAG Service 日誌：查看是否有 Qdrant 連線錯誤
4. 確認 Qdrant 運行中：`curl http://localhost:6333/healthz`

**解決方案**：
```bash
# 重啟 RAG Service
cd python/rag-service
uv run uvicorn rag_service.api.main:app --reload --host 127.0.0.1 --port 3502

# 重啟 Qdrant
docker restart qdrant
```

### 3.3 PostgreSQL 連線拒絕

**症狀**：`Prisma: Can't reach database server`

**排查步驟**：
1. 確認 Docker 容器運行：`docker ps | grep postgres`
2. 確認 port mapping：`docker port <container_name>`
3. 確認 `DATABASE_URL` 中的 host/port/password 正確
4. 測試連線：`psql -h localhost -p 5432 -U postgres -d oda_cyber`

**解決方案**：
```bash
# 啟動 PostgreSQL
docker start <container_name>

# 檢查 Prisma migration
pnpm exec dotenv -e .env -- pnpm --filter @oda-cyber/api exec prisma migrate status
```

### 3.4 使用期間突然要求重新登入

**正常機制**：Access Token 效期 60 分鐘。下一次 API 請求收到 401 時，前端自動以 Refresh Token 輪替並重送；使用者持續打字本身不會呼叫 API，但 Chatbot 草稿與目前對話 ID 會保留在 `sessionStorage`。

**異常症狀**：短暫停留後整頁重載、資料消失，或 FastAPI 故障時被誤判登出。

**排查步驟**：

1. 在瀏覽器 Network 確認 `/api/auth/refresh` 的狀態碼。只有 400／401 代表 Refresh 已失效；426 代表頁面認證協定過舊，應保留目前內容並重新整理；429、5xx 或網路錯誤屬暫時性問題。新版請求應帶 `X-ODA-Auth-Session-Protocol: 2`。
2. 在「操作紀錄」查看 `details.sessionId` 與 `details.failureReason`，確認是否為 `SESSION_EXPIRED`、`SESSION_REVOKED` 或 `SESSION_REUSE_DETECTED`。
3. 以唯讀 SQL 檢查該帳號工作階段：

```sql
SELECT id, client_type, expires_at, revoked_at, last_used_at
FROM auth_sessions
WHERE user_id = '<user-id>'
ORDER BY last_used_at DESC;
```

4. 若清洗代理收到 FastAPI 內部 401，對 UI 應回 502「清洗服務認證失敗」，不可回 401。檢查 `INTERNAL_API_KEY` 與 `RAG_INTERNAL_API_KEY` 是否一致。
5. 若多分頁同時刷新，確認瀏覽器支援 Web Locks；不支援時應看到 `oda_*_refresh_lease:contender:*` 競爭者紀錄與 `oda_*_refresh_lease` 短期租約，不能出現多個 Refresh 請求同時送出。若滾動部署期間舊版分頁在競爭末段寫入單鍵 lease，或新版分頁寫入 lease 後未讀回自己的 owner，新版分頁應移除自己的 contender、等待 lease 釋放後重新競爭。
6. 解碼測試 Token 的 Payload：Access 應為 `tokenUse=access`，Refresh 應為 `tokenUse=refresh`。若 Refresh Token 可呼叫 `/api/users/me`，代表 API 尚未部署用途隔離修正。
7. 重新登入視窗應唯讀顯示原帳號；若另一分頁已切換帳號，舊分頁應保留現況並提示，不得覆寫新帳號 Token。登入、重新驗證、SSO、密碼變更與登出也必須和 Refresh 使用同一跨分頁互斥鎖。
8. 在 API 與 PostgreSQL 可連線的環境執行 `pnpm --filter @oda-cyber/api test:auth-session-integration`；結果應顯示 `accessLifetimeSeconds=3600`、`refreshLifetimeSeconds=604800`、`refreshedAccessLifetimeSeconds=3600`、`refreshedRefreshLifetimeSeconds=604800`、`staleProtocolStatus=426`、平行狀態 `[200,401]`、`currentJtiRotated=true`、`refreshHashRotated=true` 與 `replayedSessionStatus=401`。

**預期畫面**：

| 狀況 | 使用者看到 | 資料處理 |
|------|------------|----------|
| Refresh 400／401 | 原頁重新登入視窗，可「稍後處理」或「重新登入」 | 清 Access／Refresh Token，保留使用者資料與頁面 |
| Refresh 426 | 系統已更新提示 | 保留 Token、頁面與輸入；重新整理後使用新版認證協定 |
| 網路／429／5xx | 頂部暫時性連線提示 | 保留 Token、頁面、草稿與對話 |
| 重新登入成功 | 視窗關閉，停留原頁 | 寫入新的獨立 Session Token |
| 選擇稍後處理後再次 401 | 保留頂部提示，不自行重開視窗 | 保留頁面；可由「重新登入」手動開啟 |

### 3.5 SSE 串流中斷

**症狀**：Chatbot 回覆中途停止，無 `done` 事件

**排查步驟**：
1. 檢查 NestJS 日誌是否有 LLM API 超時錯誤
2. 確認 LLM API Key 有效且配額充足
3. 檢查 Nginx/反向代理的超時設定（需 > 30 秒）

**解決方案**：
```nginx
# Nginx 設定加大 proxy 超時
proxy_read_timeout 120s;
proxy_send_timeout 120s;
```

### 3.6 清洗任務卡在 processing

**症狀**：任務進度不更新，一直在 processing 狀態

**排查步驟**：
1. 檢查 RAG Service 日誌：是否有 Presidio/spaCy 錯誤
2. 確認 WebSocket 連線正常
3. 檢查檔案是否可讀取（磁碟空間、檔案權限）

**解決方案**：
```bash
# 檢查磁碟空間
df -h

# 檢查上傳目錄權限
ls -la uploads/

# 手動取消卡住的任務
curl -X DELETE http://localhost:3051/api/v1/tasks/<task_id> \
  -H "Authorization: Bearer <token>"
```

### 3.7 Qdrant 向量搜尋無結果

**症狀**：RAG 查詢無引用來源，LLM 回答為通用內容

**排查步驟**：
1. 確認知識庫非空：`curl http://localhost:6333/collections`
2. 檢查 collection 的 vector count
3. 測試直接搜尋：透過 Cleaner App 知識庫 → 語意搜尋 Tab
4. 檢查 embedding model 是否可用

**解決方案**：
```bash
# 查看 collection 資訊
curl -s http://localhost:6333/collections/cyberkonsult | python3 -m json.tool

# 確認向量數量
# 如果 vectors_count = 0，需要重新 ingest 資料
```

### 3.8 回答沒有顯示網路參考來源

**正常機制**：只有 RAG 結果未達後台門檻、網路搜尋已啟用且 SearXNG 有回傳結果時，回答才會包含 `source_type=web_search`。Chatbot 在回答下方顯示預設收合的「N 個引用來源」；沒有來源時不顯示此區塊。

**排查步驟**：

1. 在管理後台「系統設定」確認網路搜尋已啟用，且 SearXNG URL 是目前環境可連線的位址。
2. 本機 Docker 通常為 `http://localhost:8080`；容器彼此連線通常為 `http://searxng:8080`。不要沿用舊版 `http://localhost:8888`。
3. 直接測試 SearXNG：

```bash
curl -fsS 'http://localhost:8080/search?q=ISO+27001&format=json&language=zh-TW'
```

4. 確認 `0010_remove_websearch_url_default` 已套用：

```bash
./scripts/verify-migration-0010.sh
```

5. API 第一次讀取舊版 `localhost:8888` 設定時會依 `SEARXNG_URL` 校正；管理者自訂的其他 URL 不會被自動覆寫。若 SearXNG 正常但仍無網路來源，檢查 API 日誌中的搜尋／網頁擷取失敗與後台門檻設定。

---

## 4. 日誌查看

### 4.1 NestJS API

```bash
# PM2 環境
pm2 logs oda-api --lines 100
pm2 logs oda-api --err --lines 50  # 僅錯誤

# Docker 環境
docker logs oda-api --tail 100 -f

# 開發環境（stdout）
# 直接查看終端輸出
```

### 4.2 RAG Service (FastAPI)

```bash
# Docker 環境
docker logs oda-rag --tail 100 -f

# 開發環境
# RAG_DEBUG=true 啟用詳細日誌
RAG_DEBUG=true uv run uvicorn rag_service.api.main:app --reload
```

### 4.3 稽核日誌查詢

稽核日誌儲存於 PostgreSQL `audit_logs` 表：

```bash
# 透過 API 查詢（需 Admin JWT）
curl "http://localhost:3051/api/audit-logs?limit=20" \
  -H "Authorization: Bearer <admin_token>"

# 匯出 CSV
curl "http://localhost:3051/api/audit-logs/export?format=csv&start_date=2026-03-01" \
  -H "Authorization: Bearer <admin_token>" -o audit_logs.csv

# 直接 SQL 查詢
psql -h localhost -p 5432 -U postgres -d oda_cyber \
  -c "SELECT timestamp, action, user_id, details FROM audit_logs ORDER BY timestamp DESC LIMIT 20"
```

---

## 5. 備份與還原

### 5.1 PostgreSQL 備份

```bash
# 全量備份
pg_dump -h localhost -p 5432 -U postgres -d oda_cyber -F c -f backup_$(date +%Y%m%d).dump

# 還原
pg_restore -h localhost -p 5432 -U postgres -d oda_cyber -c backup_20260301.dump

# 僅備份特定表（如清洗資料）
pg_dump -h localhost -p 5432 -U postgres -d oda_cyber \
  -t files -t tasks -t task_files -t rule_profiles -t anonymization_rules \
  -F c -f cleaning_backup_$(date +%Y%m%d).dump
```

### 5.2 Qdrant 備份

```bash
# 建立 Snapshot
curl -X POST "http://localhost:6333/collections/cyberkonsult/snapshots"
# 回傳 snapshot 檔名

# 列出 Snapshots
curl "http://localhost:6333/collections/cyberkonsult/snapshots"

# 下載 Snapshot
curl "http://localhost:6333/collections/cyberkonsult/snapshots/<snapshot_name>" \
  -o qdrant_snapshot_$(date +%Y%m%d).snapshot

# 從 Snapshot 還原
curl -X PUT "http://localhost:6333/collections/cyberkonsult/snapshots/recover" \
  -H "Content-Type: application/json" \
  -d '{"location": "file:///qdrant/snapshots/<snapshot_name>"}'
```

### 5.3 備份排程建議

| 資料 | 備份方式 | 頻率 | 保留期限 |
|------|----------|------|---------|
| PostgreSQL | `pg_dump` / Cloud SQL 自動 | 每日 | 30 天 |
| Qdrant Snapshots | REST API | 每週 | 4 週 |
| 上傳檔案 | rsync / Cloud Storage | 每日 | 90 天 |
| .env 設定 | 加密保存於密碼管理器 | 變更時 | 永久 |

---

## 6. 安全事件應變

### 6.1 JWT Token 洩漏

**嚴重性**：高

**應變步驟**：
1. **立即**：更換 `JWT_SECRET` 環境變數（所有已發行 token 立即失效）
2. **重啟** NestJS API 服務以套用新 secret
3. **通知**受影響使用者重新登入
4. **查閱**稽核日誌，確認洩漏期間是否有異常操作
5. **記錄**事件至安全日誌

```bash
# 1. 產生新 JWT_SECRET
openssl rand -base64 64

# 2. 更新 .env 中的 JWT_SECRET

# 3. 重啟服務
pm2 restart oda-api

# 4. 查閱異常操作
curl "http://localhost:3051/api/audit-logs?start_date=<leak_time>" \
  -H "Authorization: Bearer <new_admin_token>"
```

### 6.2 資料外洩（PII 暴露）

**嚴重性**：極高

**應變步驟**：
1. **隔離**：立即停止對外服務，阻斷存取
2. **評估**：確認外洩範圍（哪些檔案、哪些 PII 類型）
3. **通知**：依《個人資料保護法》通知主管機關與當事人
4. **修復**：
   - 檢查去識別化規則是否有漏洞
   - 重新執行受影響檔案的去識別化
   - 更新知識庫（刪除含 PII 的向量）
5. **事後**：更新安全政策與測試案例

```bash
# 刪除含 PII 的知識庫向量（透過 Cleaner App 或 API）
curl -X DELETE "http://localhost:3502/api/v1/rag/documents/by-source/<source>" \
  -H "X-Internal-Token: <token>"
```

### 6.3 暴力破解攻擊

**嚴重性**：中

**偵測指標**：
- 稽核日誌中大量 `user.login` 失敗記錄
- 同一 IP 在短時間內多次嘗試

**應變步驟**：
1. **確認** ThrottlerModule (60 req/min) 是否生效
2. **檢查**帳號鎖定機制是否正常（5 次失敗 → 15 分鐘鎖定）
3. **封鎖**來源 IP（Nginx / 防火牆層）
4. **加強**：考慮引入 CAPTCHA 或 2FA

---

## 7. 定期維護清單

### 7.1 每日

- [ ] 檢查 `/health` 端點回應正常
- [ ] 查看錯誤日誌是否有異常
- [ ] 確認 PostgreSQL 自動備份完成

### 7.2 每週

- [ ] 建立 Qdrant Snapshot
- [ ] 查看磁碟使用量（上傳檔案目錄）
- [ ] 查看稽核日誌是否有異常操作
- [ ] 檢查 SSL 憑證到期日

### 7.3 每月

- [ ] 更新相依套件（安全性修補）
- [ ] 清理過期的暫存檔案
- [ ] 檢視 Rate Limiting 設定是否需調整
- [ ] 覆核使用者帳號（停用不活躍帳號）

### 7.4 每季

- [ ] 密碼政策覆核（90 天過期已由系統強制）
- [ ] 資料庫效能調校（VACUUM、REINDEX）
- [ ] 安全性滲透測試
- [ ] 災難復原演練

---

## 8. 環境變數參考

> 完整設定請參閱 [setup/deployment.md](./deployment.md)

| 變數 | 說明 | 關鍵性 |
|------|------|--------|
| `JWT_SECRET` | JWT 簽署金鑰（≥64 字元） | 核心安全 |
| `DATABASE_URL` | PostgreSQL 連線字串 | 核心 |
| `RAG_DATABASE_URL` | Python 端 PostgreSQL 連線（asyncpg） | 核心 |
| `FASTAPI_BASE_URL` | RAG Service 位址 | 核心 |
| `RAG_QDRANT_HOST` | Qdrant 主機位址 | 核心 |
| `RAG_GOOGLE_API_KEY` | Gemini API Key | LLM |
| `RAG_DEBUG` | 詳細日誌開關（正式環境設 false） | 除錯 |
| `INTERNAL_API_TOKEN` | NestJS↔FastAPI 內部認證 Token | 安全 |

---

## 相關文件

| 文件 | 說明 | 路徑 |
|------|------|------|
| 部署指南 | 編譯、部署方式、Nginx 設定 | [setup/deployment.md](./deployment.md) |
| 開發環境 | 開發環境完整說明 | [setup/development.md](./development.md) |
| 測試指南 | 服務啟動與測試驗證 | [testing/test-guide.md](../02-testing/test-guide.md) |
| Health API | 健康檢查端點規格 | [api/health-api.md](../01-specs/api/health-api.md) |
| 系統架構 | 服務拓撲與通訊 | [architecture/system-overview.md](../01-specs/architecture/system-overview.md) |

---

> **文件結束**
>
> 本文件為 ODA Cyber Konsult 的運維手冊。
> 部署相關細節請參閱 `deployment.md`，架構細節請參閱 `system-overview.md`。
