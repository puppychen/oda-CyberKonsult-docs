---
audience: both
purpose: decision
status: approved
owner: ODA Cyber Konsult
---

# 架構決策紀錄 (ADR)

> **ODA Cyber Konsult - 資安助手 RAG 系統**
>
> 文件版本：1.1.0
> 建立日期：2026-03-01
> 最後更新：2026-10-21
> 文件類型：架構決策紀錄（Architecture Decision Records）

---

## 文件目的

本文件以 ADR（Architecture Decision Record）格式，記錄系統關鍵架構決策的背景、理由與後果。每個 ADR 獨立且不可變（Immutable），新決策以新 ADR 追加或標記取代（Superseded）。

### 狀態定義

| 狀態 | 說明 |
|------|------|
| **Accepted** | 已採納並實作 |
| **Proposed** | 提議中，尚未實作 |
| **Superseded** | 已被後續 ADR 取代 |

### 相關文件

- 系統架構概述：[architecture/system-overview.md](./system-overview.md)
- RAG 系統藍圖：[architecture/rag-system-blueprint.md](./rag-system-blueprint.md)
- 技術規格書：[specs/SRS_TECHNICAL.md](../SRS_TECHNICAL.md)

---

## ADR-001：Monorepo 架構（pnpm workspaces + Turborepo）

| 項目 | 內容 |
|------|------|
| **狀態** | Accepted |
| **日期** | 2026-01 |
| **決策者** | 架構團隊 |

### 背景

系統包含 NestJS API、三個 React 前端（Admin / Chatbot / Cleaner）、共用型別套件，需要統一管理。

### 決策

採用 **pnpm workspaces + Turborepo** 管理 Monorepo，npm scope 為 `@oda-cyber/*`。

### 理由

1. **共用型別**：`@oda-cyber/shared-types` 可被所有 TypeScript 套件直接引用，確保前後端型別一致
2. **統一建置**：Turborepo 提供 pipeline 定義與快取，`pnpm dev` 一鍵啟動全部服務
3. **原子性變更**：跨套件的 breaking change 可在同一 commit 中修復
4. **pnpm 效能**：symlink 機制避免 node_modules 重複安裝，磁碟與安裝時間大幅降低

### 後果

- 正面：開發者體驗提升，新成員 onboarding 只需一次 `pnpm install`
- 負面：CI/CD 需處理 Turborepo 的 cache invalidation；Docker 建置需考慮 context 範圍
- 注意：Python 服務（uv workspace）獨立於 pnpm，需分別管理依賴

---

## ADR-002：NestJS 作為統一 API Gateway

| 項目 | 內容 |
|------|------|
| **狀態** | Accepted |
| **日期** | 2026-01 |
| **決策者** | 架構團隊 |

### 背景

系統有多個後端服務（NestJS 主 API + FastAPI RAG/Cleaning），前端需要統一的 API 入口。

### 決策

NestJS 作為**統一 API Gateway**，前端僅與 NestJS (port 3051) 通訊。清洗/資料來源請求由 NestJS **代理轉發**至 FastAPI (port 3502)，保持 `/api/v1/` 前綴。

### 理由

1. **單一入口**：前端不需知道後端服務拓撲，簡化部署與安全控制
2. **統一認證**：JWT 驗證集中在 NestJS，FastAPI 端透過 `X-Internal-Token` 進行內部認證
3. **LLM 編排**：NestJS 直接呼叫 Gemini/OpenAI API，FastAPI 僅負責檢索
4. **彈性擴展**：後端服務可獨立 scale，前端無感知

### 後果

- 正面：安全邊界清晰，一個 port 對外
- 負面：NestJS 成為單點，需確保高可用；代理層增加延遲（~5ms）
- 權衡：清洗 API 代理轉發保持 `/api/v1/` 路徑，不需前端修改

---

## ADR-003：雙 ORM 策略（Prisma + SQLAlchemy）

| 項目 | 內容 |
|------|------|
| **狀態** | Accepted |
| **日期** | 2026-01 |
| **決策者** | 架構團隊 |

### 背景

系統有兩種技術棧（NestJS TypeScript + FastAPI Python），都需要存取同一 PostgreSQL 資料庫。

### 決策

- **NestJS 端**：Prisma ORM（管理 users、conversations、messages、prompt_templates、audit_logs、web_search_configs、password_histories）
- **Python 端**：SQLAlchemy + Alembic（管理 files、rule_profiles、anonymization_rules、tasks、task_files、cleaning_audit_logs、gdrive_*）
- 兩端共用同一 PostgreSQL 17 實例

### 理由

1. **技術棧適配**：Prisma 是 TypeScript 生態最佳 ORM；SQLAlchemy 是 Python 生態標準
2. **Migration 獨立**：`prisma migrate` 與 `alembic upgrade head` 各自管理，不互相干擾
3. **共用資料庫**：避免資料同步問題，兩端可透過 SQL JOIN 或 FK 關聯（如 `users.id`）

### 後果

- 正面：各技術棧使用最熟悉的 ORM，開發效率高
- 負面：部署時需分別執行兩端 migration；schema 變更需注意不衝突
- 注意：`_prisma_migrations` 與 `alembic_version` 兩張 migration tracking 表共存

---

## ADR-004：Hybrid Search（向量搜尋 + BM25 + Reranking）

| 項目 | 內容 |
|------|------|
| **狀態** | Accepted |
| **日期** | 2026-01 |
| **決策者** | RAG 團隊 |

### 背景

純向量搜尋對精確術語（如法條編號、ISO 標準號）的召回率不佳，需要補充關鍵字搜尋。

### 決策

採用 **Hybrid Search**：向量搜尋（Qdrant）+ BM25（SQLite FTS）+ 可選 Reranking，以 **RRF（Reciprocal Rank Fusion）** 融合排序。

### 理由

1. **互補性**：向量搜尋擅長語意匹配，BM25 擅長精確關鍵字匹配
2. **RRF 穩定**：無需調整權重超參數，天然抗噪
3. **Reranking 提升**：expert 模式啟用 Reranking（cross-encoder），topK=8 確保召回率
4. **分數過濾**：hybrid 模式 RRF < 0.005 自動過濾，vector 模式 cosine < 0.3 自動過濾

### 後果

- 正面：法規術語查詢召回率顯著提升
- 負面：BM25 索引需額外維護（SQLite 檔案）；Reranking 增加 1~2 秒延遲
- 相關文件：[architecture/rag-pipeline.md](./rag-pipeline.md)

---

## ADR-005：SSE 串流回應

| 項目 | 內容 |
|------|------|
| **狀態** | Accepted |
| **日期** | 2026-02 |
| **決策者** | 前後端團隊 |

### 背景

LLM 生成回答耗時 3~8 秒，使用者等待體驗差。需要逐字顯示回應。

### 決策

採用 **Server-Sent Events (SSE)** 實作串流回應，NestJS Chat 端點返回 `text/event-stream`。

### 備選方案

| 方案 | 優點 | 缺點 |
|------|------|------|
| **SSE** ✅ | HTTP 原生、自動重連、瀏覽器原生支援 | 單向通訊 |
| WebSocket | 雙向通訊 | 連線管理複雜、需心跳 |
| Long Polling | 最簡實作 | 延遲高、伺服器負載大 |

### 理由

1. **LLM 回應天然是單向串流**，不需雙向通訊
2. **HTTP 相容**：通過 Nginx、Load Balancer 無需特殊設定
3. **Chatbot UI 已實作 `EventSource` API**，瀏覽器原生支援自動重連

### 後果

- 正面：使用者感知延遲從 ~5 秒降至 < 0.5 秒（首個 token）
- 負面：WebSocket 已用於清洗任務進度，形成兩種即時通訊並存的狀態
- 注意：SSE 的 event type 分為 `message`（逐字）、`sources`（引用來源）、`done`（完成）

---

## ADR-006：三前端應用（Admin + Chatbot + Cleaner）

| 項目 | 內容 |
|------|------|
| **狀態** | Accepted |
| **日期** | 2026-02 |
| **決策者** | 產品與前端團隊 |

### 背景

系統有三種截然不同的使用場景：管理後台、AI 對話、清洗審核。

### 決策

拆分為三個獨立 React 應用，各自獨立部署。

| 應用 | Port | UI 框架 | 目標使用者 |
|------|------|---------|-----------|
| Admin Dashboard | 5501 | Ant Design v6 | 系統管理員 |
| Chatbot UI | 5502 | TailwindCSS v4 | 所有角色 |
| Cleaner App | 5503 | Ant Design v6 + TanStack Query | data_cleaner + admin |

### 理由

1. **關注點分離**：每個應用有獨立的路由、狀態管理、權限邏輯
2. **獨立部署**：可依使用頻率獨立 scale（如 Chatbot 高流量時）
3. **UI 框架適配**：Chatbot 需要輕量聊天介面（TailwindCSS），管理類需要表格/表單密集型 UI（Ant Design）
4. **安全隔離**：非授權角色無法存取對應應用（前端攔截 + 後端 Guard）

### 後果

- 正面：各應用可獨立演進，不互相干擾
- 負面：共用邏輯需抽至 `@oda-cyber/shared-types`；認證流程三個應用各自實作
- 注意：三個應用透過 Vite proxy 統一指向 NestJS API (port 3051)

---

## ADR-007：資通安全「普」級密碼政策

| 項目 | 內容 |
|------|------|
| **狀態** | Accepted |
| **日期** | 2026-02 |
| **決策者** | 安全團隊 |

### 背景

系統面向中小企業，需符合台灣《資通安全管理法》「普」級安全要求。

### 決策

實作以下密碼政策：

| 項目 | 規格 |
|------|------|
| 最低長度 | 8 碼 |
| 複雜度 | 大寫 + 小寫 + 數字 + 特殊字元 |
| 過期天數 | 90 天 |
| 歷史代數 | 2 代不重複 |
| 鎖定策略 | 連續 5 次失敗鎖定 15 分鐘 |
| 首次登入 | 強制變更密碼 |

### 理由

1. **法規合規**：資通安全管理法「普」級為中小企業基本要求
2. **bcrypt 12 rounds**：對抗暴力破解
3. **password_histories 表**：記錄歷史密碼 hash，防止重複使用
4. **PasswordChangeRequiredGuard**：全域攔截，確保過期密碼必須變更後才能使用系統

### 後果

- 正面：符合法規要求，提升系統安全性
- 負面：使用者體驗略有影響（定期換密碼）
- 實作位置：`apps/api/src/common/validators/IsStrongPassword.ts`、`apps/api/src/common/guards/`

---

## ADR-008：SearXNG 網路搜尋補充

| 項目 | 內容 |
|------|------|
| **狀態** | Accepted |
| **日期** | 2026-02 |
| **決策者** | RAG 團隊 |

### 背景

RAG 知識庫無法涵蓋所有資安知識（尤其是最新法規修正、新發現的漏洞等），需要即時網路搜尋補充。

### 決策

整合 **SearXNG**（開源元搜尋引擎），當 RAG 檢索結果不足時自動觸發網路搜尋，並將結果合併至 LLM 生成回答的上下文中。

### 備選方案

| 方案 | 優點 | 缺點 |
|------|------|------|
| **SearXNG** ✅ | 開源自建、無 API 成本、隱私保護 | 需自行部署 Docker |
| Google Custom Search | 品質穩定 | 收費、資料送出至第三方 |
| Bing Search API | 品質穩定 | 收費、資料送出至第三方 |

### 理由

1. **隱私保護**：查詢不離開內部網路（Docker 容器內部通訊）
2. **零成本**：無 API 調用費用
3. **可控性**：可自訂搜尋引擎來源、過濾規則
4. **NestJS WebFetcher**：搜尋結果的網頁內容由 NestJS Cheerio 爬取摘要

### 後果

- 正面：知識庫不足時仍能提供有參考價值的回答
- 負面：網路搜尋品質不如 Google；正式環境不對外開放 SearXNG port
- 配置：閾值可透過 Admin Dashboard Settings 頁面調整

---

## ADR-009：Microsoft Presidio + spaCy 實作 PII 偵測

| 項目 | 內容 |
|------|------|
| **狀態** | Accepted |
| **日期** | 2026-01 |
| **決策者** | 資料處理團隊 |

### 背景

系統核心功能之一為去識別化，需要高準確率的 PII 偵測引擎，且需支援台灣特有的實體格式。

### 決策

採用 **Microsoft Presidio Analyzer**（PII 偵測框架）+ **spaCy**（NLP/NER 模型），並自建 3 個台灣專屬 Recognizer。

### 理由

1. **業界標準**：Presidio 是 Microsoft 開源的企業級 PII 偵測框架
2. **可擴展**：透過 RecognizerRegistry 可自訂 Recognizer，已新增 TW_ID / TW_PHONE / TW_UNIFIED_BUSINESS_NO
3. **spaCy 中文支援**：搭配 `zh_core_web_sm` 模型處理中文人名、地址
4. **20 種實體**：涵蓋標準 PII（10 種）+ 台灣專屬（3 種）+ 企業機密（6 種）+ 地址辨識器

### 後果

- 正面：偵測準確率 > 95%，可持續擴充新實體類型
- 負面：spaCy 模型載入需時（首次 ~3 秒）；中文人名辨識存在 false positive（已做排除規則）
- 相關文件：[architecture/data-cleaning-workflow.md](./data-cleaning-workflow.md)

---

## ADR-010：階層式 Chunking 策略

| 項目 | 內容 |
|------|------|
| **狀態** | Accepted |
| **日期** | 2026-02 |
| **決策者** | RAG 團隊 |

### 背景

文件切塊（Chunking）直接影響 RAG 檢索品質。過大的 chunk 導致噪音，過小的 chunk 失去上下文。

### 決策

採用 **DocumentPreprocessor 階層式 Chunking**：

1. **標題偵測**：正則表達式偵測 Markdown 標題、法規條文編號
2. **語意邊界**：優先在段落、句子邊界切割
3. **階層參數調優**：依三層回應模式差異化
   - beginner：較大 chunk（保留完整段落），topK=3
   - standard：中等 chunk，topK=5
   - expert：較小 chunk（精細檢索），topK=8 + Reranking
4. **Metadata 保留**：每個 chunk 保留來源文件名、標題階層、頁碼

### 理由

1. **法規文件特性**：法規條文有明確的編號與階層結構，需保留
2. **回應模式適配**：不同模式需要不同粒度的檢索結果
3. **Metadata 追溯**：使用者可追溯回答的精確來源位置

### 後果

- 正面：法規條文檢索精度提升；使用者可追溯至具體條文
- 負面：Chunking 策略調優需要持續迭代
- 相關文件：[architecture/rag-enhancements.md](./rag-enhancements.md)

---

## ADR-011：契約即程式碼（Contracts as Code）— 跨層常數 SSoT

| 項目 | 內容 |
|------|------|
| **狀態** | Accepted |
| **日期** | 2026-04-29 |
| **決策者** | 平台架構 + 後端 + Python |

### 背景

4/13 系統稽核 + 4/18 cross-validation 揭露 6 項規格-實作數值漂移：Expert maxTokens 8192 vs 4096、ZIP 限制、history 注入輪數 2 vs 5、tokenVersion 失效、RRF 閾值「過濾 vs 信心度」雙語意混淆等。已修 4 項，但根因「PRD 數值由開發者人工複製到代碼」未解；未來必再發生。同時 cross-language 場景（NestJS + Python rag-service）下，TS `as const` 與 Python TypedDict 各自定義導致跨端值不一致風險。

### 決策

建立**三層常數管理機制**：

1. **規格 SSoT**（root `contracts/*.yml`）
   - `contracts/thresholds.yml` 收 7 個 RAG 閾值（hybrid/cosine_filter_min、rrf_detect_max、web_search_score_min、rrf/cosine_high/low_confidence）
   - `contracts/enums.yml` 收現行 user_roles 6 角色
   - 開頭註解明列規格來源（PRD 行號）+ 實作對應位置 + 雙語意警告

2. **TS workspace**（`packages/contracts/` 套件 `@oda-cyber/contracts`）
   - 用 Zod schema 啟動期驗證 yml + 凍結匯出 `RAG_THRESHOLDS` / `USER_ROLES`
   - `apps/api/tsconfig.json` paths 解析；NestJS 模組透過 `import { RAG_THRESHOLDS } from '@oda-cyber/contracts'` 使用

3. **Python loader**（`python/shared/contracts.py` + `python/tests/test_contract_parity.py`）
   - 載入相同 yml 並轉 TypedDict
   - 跨語言 parity test：deep-equal 比對 TS 端與 Python 端載入結果

### 邊界明確（不遷移）

下列已 SSoT 化的常數**不**收進 contracts/，避免反向劣化：
- `chat.service.ts:18-31 MODE_CONFIG`（已 TS const，IDE jump 完整）
- `prompts/dto/create-prompt.dto.ts PROMPT_MODES`（提示詞直接依回應層級對應，不再區分角色）
- `packages/shared-types/src/cleaning.ts` 全部 enum（StrategyType / TaskStatus / ApprovalStatus / PipelineStatus）
- `audit-log.interceptor.ts AUDIT_ACTIONS`（已內聚於 `audit-actions.ts`）
- `password-strength.validator.ts` 密碼政策
- `python/.../config.py` 上傳/ZIP 限制（已 Pydantic dataclass 化）

完整邊界宣告見 `contracts/README.md`。

### 備選方案

| 方案 | 棄用理由 |
|------|---------|
| TS const 集中於 `packages/shared-types` | 失去跨語言能力；Python 端仍須各自定義 |
| JSON Schema + 各語言 codegen | 編譯期複雜度高；缺型別系統表達能力 |
| **YAML + Zod (TS) + TypedDict (Python)** | ✅ 入選：可讀性高、跨語言、parity test 即可驗證 |

### 反漂移驗證機制

1. **行為驗證測試**（`apps/api/src/modules/chat/services/chat.service.contract.spec.ts`）：jest.mock 注入 0.999 極端值，斷言 service 行為改變 → 證明真的從 contracts 載入而非硬編碼。5/5 ✅
2. **跨語言 parity test**（`python/tests/test_contract_parity.py`）：載入同一 yml 在兩端，deep-equal 驗證。7/7 ✅
3. **文件 lint**（`pnpm lint:docs`）：broken-link 檢查 + Tier 1 long-line copy 偵測（防 PRD 內容被複製到下游檔案）

### 理由

1. **根因解決**：「PRD 數值由開發者人工複製到代碼」鏈路被切斷 — 規格與實作共讀同一 yml
2. **跨語言 SSoT**：TS 與 Python 從同一檔案載入，parity test 自動驗
3. **邊界明確**：`contracts/README.md` 列出哪些**不**收進 yml，避免過度集中化（反向劣化）

### 後果

- **正面**：
  - 7 個 RAG 閾值漂移路徑被切斷；未來閾值微調 single-edit
  - 跨語言一致性自動驗證
  - 邊界文件化避免「大集中陷阱」
- **負面**：
  - 多一層 yaml runtime 載入（啟動期成本 ~10ms，可忽略）
  - 新增 mode 或 role 時需同步改 yml + Zod schema（流程稍長）
- **相關文件**：
  - `contracts/README.md`（邊界宣告）
  - RTM v1.6.0 變更記錄
  - `~/.claude/skills/process-ai-native-sdlc/references/two-tier-ssot-architecture.md`（跨專案通用設計）

---

## ADR-012：共享資料庫的遷移所有權防護

**狀態：Accepted（2026-10-21）**。補強 ADR-003 的實際遷移邊界，原 ADR 作為歷史決策保留。

兩個 ORM 共用 schema 時，單靠文件宣告各自管理，仍可能把對方或 raw-SQL 管理表判為應刪物件。採 `contracts/database-ownership.yml` 統一宣告表所有權；Prisma 移除未使用的 Python model 影子宣告，產生差異與部署都走受保護 wrapper。既有 migration SQL 固定 SHA，不改寫已套用歷史；新 SQL 要符合所有權白名單。Alembic autogenerate 排除外部表及反射存在但不在 ORM metadata 的表；執行 hook 拒絕跨所有權、複句、越界 rename/reference 及未審查的不透明 SQL。

本機使用 `rag_service.db.migrate` 協調預檢及套用。既有 DB 有未套用的混合所有權舊歷史或未完成 Prisma migration 時停止；需要升級時先取得備份及隔離預演證據。已在目前 head 且無待套用 migration 時正常 no-op，不要求每次開發啟動重做備份。全新 DB 重播與既有升級分開驗證，不能用其中一條路徑取代另一條。

此方案避免立即拆 DB 的資料搬移風險，代價是維護所有權契約及受保護命令。反論是以不同 DB/schema 或 DB role 強制隔離更強，但本批不引入資料搬移與新的部署邊界。wrapper 不是資料庫權限控制，直接使用管理者 SQL 或繞過命令不在其保證內。新增 `014` 採相容欄位與修正版前進，不宣稱刪欄位可無損回退。

## ADR-013：PostgreSQL 持久清洗派工與執行權隔離

**狀態：Accepted（2026-10-21）**。本機先確保恢復、取消及逐檔成果一致，再另驗正式環境負載。

以既有 `tasks`／`task_files` 保存工作與完成點，新增 lease token、以 DB 時間計算的到期點、`updated_at` 及 cleaning attempt UUID。claim 使用共享 advisory lock 搭配 Task row lock／skip locked，讓不同程序共同遵守相同併發上限。程序內 coroutine 與喚醒事件不是工作來源，程序消失後由其他 worker 接手過期工作。

CPU 工作移至執行緒，短 DB 交易先後檢查執行權；發布、逐檔更新、取消及終態使用 Task row lock。輸出放在 task／lease／file 專屬路徑，先暫存再原子發布，DB commit 後才可取得下載指標。中斷留下的未引用成果不對外可見；清理與保留期限需依維運政策另行確認，不能自動刪除使用者舊成果。

進度由各程序輪詢共享 DB 並發布權威快照；新連線取得目前狀態，NestJS 上游重連必須重新驗證目前身分及訂閱所有權。失效 worker 不直接發布進度。入庫跨 PG／Qdrant／BM25 不假設分散式原子交易，採失敗後重新鎖定與權威狀態確認，避免舊補償清除成功重試。

反論是引入專用訊息佇列能提供更多派工功能，但也增加本機依賴與操作面。本批沿用 PostgreSQL；代價是 polling 與共享鎖的負擔，正式容量仍須另量測。嚴格 NLP、逐檔 fail-closed 與部分成功流程維持不變；不以較弱辨識能力換取未經確認的吞吐通過。

## ADR-014：Cloud Run 直傳、不可變儲存與分段啟用

**狀態**：Jake 已確認保留 Cloud Run 及必要上傳／儲存改造（2026-10-25）；本機實作與驗證進行中，真 GCP 尚未部署。

**背景**：既有50 MiB上傳超過Cloud Run HTTP/1的32 MiB請求上限；本機檔案路徑／rename與SQLite不適合跨執行個體持久保存。完整中英文模型亦需高於舊POC的資源配置。

**決策**：瀏覽器向私有GCS進行resumable直傳；NestJS維持JWT、目前角色及actor注入；RAG持久化owner-bound批次，驗證固定generation的實際位元組、SHA、MIME／ZIP後，單一交易寫入檔案及最終結果。重放同批次回相同IDs。來源／產物採不可變物件，DB pointer由有效lease發布；讀取者共用storage boundary。BM25及Embedding cache改用既有PostgreSQL表，搬移工具保留本機SQLite內容。

Cloud Build只建置；共享正式依賴的candidate只開probes，禁止HTTP／WS業務及清洗／GDrive／collection建立；activate明確啟用背景工作，promote再切流。image digest、target UID／revision、數字secret版本、015schema與搬移／帳號／protocol2證據共同保護發布。

**後果及限制**：保留完整trf模型、50MiB與既有審核分工；CPU常駐、min1與單worker作為保守起點，成本／容量仍需GCP實測。暫存grant可持續較久，但沒有有效身分不能完成確認；私有孤兒物件清理由獨立保存政策處理。物件與DB不是分散式交易，以不可變物件＋交易指標／lease fencing恢復，不依賴FUSE鎖定／rename。

**替代方案**：常駐VM可保留multipart，但增加主機維運責任；Jake已選擇Cloud Run。縮小50MiB或改小模型不符合已確認需求。未發現其他需要捏造的反論。

**追溯**：[核准AC](../gcp-readiness.ref.md)、[驗證紀錄](../../02-testing/gcp-readiness-evidence.ai.md)、[部署](../../03-operations/gcp-deployment.md)、[完整搬移](../../03-operations/gcp-data-migration.md)。

## ADR-015：持久全文編輯與可終止的模型運算

**狀態**：Jake 已確認「需要完整編輯，採背景儲存與重新偵測」（2026-10-25）。實作與驗證進行中；排隊後登入身分撤銷的發布政策仍待確認，不視為既定需求。

**背景**：1 MiB 全文編輯已遇到同步 JSON 請求 413；原生大文字欄位亦無法穩定操作整份內容。只取消 `asyncio.to_thread()` 的等待，不會停止執行中的完整模型，可能在釋放名額後累積運算。

**決策**：編輯內容由私有物件儲存傳送，以大小、SHA、UTF-8、基準版本及操作者驗證。新增 `review_edits` 持久工作，與初次清洗共用 PostgreSQL 派工容量。發布時在 Task／Edit 鎖保護下，同時更新全文、版本、實體、統計與稽核；偵測失敗或來源刪除保留前版。來源邏輯刪除交易會取消工作並清除編輯指標，避免阻塞同批其他檔案。

完整中英文模型改由可重用的 spawn 子程序執行；初次清洗、背景編輯、同步相容編輯及預覽共用同一模型程序。取消或續期失敗會終止並回收子程序後才釋放本機容量。取消交易先保留未到期的資料庫容量預約，收到舊持有者已停止的確認後才釋放；續期每 5 秒執行、單次最多 3 秒，原 lease 維持 30 秒。父程序異常消失時，子程序監測父程序並退出。這不是新的吞吐承諾。

Cleaner 分頁顯示／編輯內容，大量貼上仍保留整份草稿；全文讀取採串流 JSON。離線 mutation 保存提交當下的身分與版本，切換帳號後拒絕重播；失敗重新取得工作狀態，提供取消／重試且不覆蓋草稿。

**遷移與復原**：Alembic `016` 新增工作、內容版本及指標；發布工具的 schema 門檻由 ADR-014 的 `015` 前進至 `016`。完整搬移支援 `014`／`015` 來源，先清空進行中的編輯。復原採往前修復，不回退至不認識編輯鎖的舊服務。

**反論及限制**：保留運算執行緒並等待結束可減少程序管理，但無法即時停止完整模型，也難以保證其他程序接手時的實際容量，因此採程序隔離。子程序重建會重新載入模型，IPC 亦增加記憶體複製；最終 Linux 容器與真 GCP 資源仍須實測。沒有變更完整模型或 50 MiB 上傳需求。

**追溯**：[E1–E7](../gcp-readiness.ref.md)、[驗證紀錄](../../02-testing/gcp-readiness-evidence.ai.md)、[部署操作](../../03-operations/gcp-deployment.md)。

## ADR 索引

| ADR | 標題 | 狀態 | 相關 FR |
|-----|------|------|---------|
| ADR-001 | Monorepo 架構 | Accepted | 全域 |
| ADR-002 | NestJS API Gateway | Accepted | FR-01~09 |
| ADR-003 | 雙 ORM 策略 | Accepted | FR-04, FR-09 |
| ADR-004 | Hybrid Search | Accepted | FR-02, FR-17 |
| ADR-005 | SSE 串流回應 | Accepted | FR-02, FR-16 |
| ADR-006 | 三前端應用 | Accepted | FR-18, FR-19 |
| ADR-007 | 密碼政策 | Accepted | FR-01 |
| ADR-008 | SearXNG 網路搜尋 | Accepted | FR-02 |
| ADR-009 | Presidio PII 偵測 | Accepted | FR-04 |
| ADR-010 | 階層式 Chunking | Accepted | FR-02, FR-17 |
| ADR-011 | Contracts as Code 跨層常數 SSoT | Accepted | FR-02, 全域 |
| ADR-012 | 共享資料庫的遷移所有權防護 | Accepted | 全域資料保護 |
| ADR-013 | PostgreSQL 持久清洗派工與執行權隔離 | Accepted | FR-04, FR-09, FR-18 |
| ADR-014 | Cloud Run 直傳、不可變儲存與分段啟用 | Accepted，實作驗證中 | FR-04, FR-05, FR-09, FR-18 |
| ADR-015 | 持久全文編輯與可終止的模型運算 | Accepted，政策分支及驗證待完成 | FR-04, FR-09, FR-18 |

---

> **文件結束**
>
> 本文件為 ODA Cyber Konsult 的架構決策紀錄。
> 新增 ADR 請沿用編號序列（ADR-011+），並保持既有 ADR 不可變。
