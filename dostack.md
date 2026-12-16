# DoStack 產品與技術設計文檔（Design Document）

> **版本**：v2.5（整合「去 AI 味」視覺設計系統、可選局域網 MCP 與 MySQL 8 + PowerSync 私有化雲端同步架構）  
> **產品定位**：DoStack — *The Project-First, Agent-Ready Todo*（以專案為維度，為 AI Agent 而生的跨平台任務中樞）  
> **支援平台**：Desktop（Windows、macOS、Ubuntu）｜Mobile（iOS、Android）  
> **核心技術棧**：Flutter、Dart Monorepo (Melos)、Riverpod、Drift (SQLite WAL + FTS5)、Embedded MCP (Streamable HTTP)

---

## 1. 產品概述與核心價值

### 1.1 產品願景
市面上的 Todo 應用多半是在現有清單中硬塞入 AI 聊天視窗，而 **DoStack** 的核心差異化在於**反過來讓任務系統成為 AI Agent 的外部大腦（Context Source）**。人類在五端以結構化的「專案維度」管理任務、缺陷（Bug）與程式碼審查（PR），AI Agent（Codex、Claude Code、Antigravity 等）則透過原生 MCP 協議即時讀取並完整維護整個工作區，直接參與開發協作。

### 1.2 核心設計原則
1. **Project-First（專案優先）**：以專案（Project）為第一公民隔離上下文，每個專案自帶 Markdown 背景文件（`context_md`），兼具輕量研發專案管理與 TodoList 的低門檻。
2. **Local-First（本地優先）**：以本地 SQLite（WAL 模式）作為唯一事實來源（Single Source of Truth），確保五端離線秒開與資料隱私。
3. **Zero-Setup Embedded MCP（開箱即用內嵌 MCP）**：MCP 服務直接內嵌於 Desktop 端並隨 App 啟動，免獨立安裝 CLI 或註冊系統守護進程；同行程共享 Drift 實例，AI 寫入後 UI 零延遲自動刷新。
4. **Agent-Ready & Token-Efficient**：MCP 介面採「漸進式揭露（Progressive Disclosure）」與 Markdown 優先輸出，搭配人類可讀短代碼（如 `APP-12`），將全套工作區維護收斂在 15 支高內聚 Tools 內，節省 Token 並降低 LLM 幻覺。
5. **Anti-AI-Slop（原生工業工具美學）**：徹底摒棄紫藍漸層、閃光圖示與過度裝飾，以克制的紙墨灰階、原生字體與高密度資訊排版打造如 Things 3 / Linear / Zed 般的專業工具感。

---

## 2. 品牌與工程命名規範

| 項目 | 規範命名 | 說明與備註 |
| :--- | :--- | :--- |
| **應用顯示名稱** | `DoStack` | 五端視窗標題、圖示與系統應用程式名稱 |
| **Bundle ID / App ID** | `dev.dostack.app` | iOS、macOS、Android 統一反向域名識別碼 |
| **Linux 套件與指令** | `dostack` | Ubuntu `.deb` / AppImage 套件名稱 |
| **內嵌 MCP 端點** | `http://127.0.0.1:48321/mcp`（預設）<br>`http://<LAN_IP>:48321/mcp`（開啟局域網模式） | 僅 Desktop 端隨 App 啟動提供，採 Streamable HTTP；預設僅本機迴路，可於設定頁顯式開啟局域網存取 |
| **MCP URI Scheme** | `dostack://` | 如 `dostack://projects`、`dostack://tasks/APP-12` |
| **Windows 資料庫路徑** | `%APPDATA%\DoStack\dostack.sqlite` | 與 `-wal`、`-shm` 同目錄 |
| **macOS 資料庫路徑** | `~/Library/Application Support/DoStack/dostack.sqlite` | 內嵌 HTTP 亦相容未來沙盒環境 |
| **Ubuntu 資料庫路徑** | `~/.local/share/dostack/dostack.sqlite` | 遵循 XDG Base Directory 規範 |

---

## 3. 系統整體架構與 Monorepo 拆分

### 3.1 Melos Monorepo 目錄結構（Mobile / Desktop 嚴格隔離）
將領域模型、共享 UI 與內嵌 MCP 協議拆為三個 `packages`，Desktop 與 Mobile 拆分為兩個獨立 Flutter 應用工程，**由依賴邊界強制隔離，確保 Mobile 端完全不包含 MCP 服務與桌面系統套件**：

```text
dostack/
├── melos.yaml                          # Monorepo 統一指令（build_runner、l10n、test、build）
├── packages/
│   ├── dostack_core/                   # [純 Dart] Drift Schema、DAO、Models、UUIDv7、同步引擎
│   ├── dostack_ui/                     # [Flutter 共享] 去 AI 味主題、三語 ARB (l10n)、Riverpod Providers、核心元件
│   └── dostack_mcp_server/             # [純 Dart] 內嵌 Streamable HTTP MCP Server（5 Resources + 15 Tools）
└── apps/
    ├── dostack_desktop/                # [Windows / macOS / Ubuntu]
    │   ├── lib/main.dart               # 初始化 AppDatabase → 隨啟動拉起 EmbeddedMcpServer
    │   ├── lib/shell/                  # 三欄佈局、macOS 一體化頂欄、快捷鍵 (Cmd/Ctrl+K)
    │   ├── lib/tray/                   # 系統托盤常駐、關閉隱藏、開機靜默自啟
    │   └── lib/settings/mcp_page.dart  # 三級權限開關、白名單、一鍵複製 Codex / Claude Code / Antigravity 設定
    └── dostack_mobile/                 # [iOS / Android]（零 MCP 依賴）
        ├── lib/main.dart               # 初始化 AppDatabase + 共享主題與多語
        └── lib/shell/                  # 單欄佈局、Drawer、快速新增 FAB、滑動手勢
```

### 3.2 套件依賴矩陣

| 工程目錄 | 目標平台 | `dostack_core` | `dostack_ui` | `dostack_mcp_server` | 專屬系統能力 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `apps/dostack_desktop` | Win / macOS / Ubuntu | 是 | 是 | **是** | `window_manager`、`tray_manager`、`launch_at_startup`、`hotkey_manager` |
| `apps/dostack_mobile` | iOS / Android | 是 | 是 | **否** | 主畫面 Widget、背景靜默同步 |

### 3.3 同行程內嵌 MCP 與跨端同步拓撲

```text
+----------------------------------+
| Codex / Claude Code / Antigravity|
+----------------+-----------------+
                 | Streamable HTTP (127.0.0.1:48321 或選開 LAN IP + Bearer Token)
                 v
+--------------------------------------------------------+
|              DoStack Desktop (單一行程)                 |
|  +----------------------+    +----------------------+  |
|  |  EmbeddedMcpServer   |    |  Flutter UI (三欄)    |  |
|  |  (5 Res + 15 Tools)  |    |  + System Tray       |  |
|  +----------+-----------+    +----------+-----------+  |
|             |       同行程共享實例       |              |
|             +-------------+-------------+              |
|                           v                            |
|            Drift AppDatabase (SQLite WAL + FTS5)       |
+---------------------------+----------------------------+
                            | 背景增量同步 (Self-Hosted PowerSync + MySQL 8)
                            v
+--------------------------------------------------------+
|  Private Cloud Sync (DoStack Sync API + MySQL 8        |
|  Binlog/GTID + PowerSync Service，可選擴展 Remote MCP) |
+---------------------------+----------------------------+
                            |
                            v
+--------------------------------------------------------+
|       DoStack Mobile (iOS / Android，無 MCP 模組)       |
|            Drift AppDatabase (SQLite WAL + FTS5)       |
+--------------------------------------------------------+
```

---

## 4. MVP 功能範圍與迭代路線圖

### 4.1 v0.1 MVP 必備功能（Must-Have）
1. **專案工作區**：專案 CRUD、封存、拖曳排序；支援 `slug`、`key_prefix`（如 `APP`）、一句話摘要與專案脈絡文件（`context_md`）。
2. **任務、缺陷（Bug）與 PR 支援**：
   * 任務類型（`task` / `bug` / `pr`）、外部識別碼（`external_ref`，如 `PR #142`）與外部連結（`external_url`）。
   * 狀態流轉（`todo` / `in_progress` / `blocked` / `done` / `canceled`）、優先級（`P0`–`P3`）、到期日、Markdown 備註、**單層子任務**、標籤與任務關聯（`blocked_by` / `fixes` / `relates_to`）。
   * 快速輸入支援 `bug:` / `pr:` 前綴語法，貼上 GitHub / GitLab PR 網址自動解析為 `pr` 類型與 `PR #xxx`。
3. **焦點視圖與全文檢索**：
   * **Inbox（收件匣）**：內建系統專案（`slug = 'inbox'`），支援行動端 2 秒速記。
   * **今日焦點**：彙整今日到期、已逾期與 `P0/P1` 任務。
   * **SQLite FTS5 全文檢索**：採用 `trigram` 分詞器，支援中英文標題、備註與 `external_ref` 檢索。
4. **Desktop 原生系統體驗**：系統托盤常駐、點擊關閉隱藏至後台、開機靜默自啟（`--minimized`）、macOS 一體化隱藏標題欄。
5. **五端共享外觀與多語**：去 AI 味深淺色主題即時切換（`system` / `light` / `dark`）、**簡體中文 / 繁體中文 / English** 零重啟即時切換（同步刷新桌面托盤選單）。
6. **Desktop 內嵌 MCP（三級權限可控 + 可選局域網存取）**：隨 Desktop 啟動提供 `127.0.0.1:48321/mcp`，預設 `Read-Only` 檔位與僅本機迴路監聽；設定頁提供局域網（LAN）遠端存取開關（私網/CIDR 白名單 + 強制 Bearer Token）、三級權限切換、專案白名單與三大 AI 客戶端一鍵複製配置。

### 4.2 刻意排除項目（Non-Goals）
* 複雜週期性任務（RRULE 展開）。
* App 內嵌 AI 聊天視窗（專注服務外部 AI Agent 生態）。
* 看板（Kanban）、甘特圖、行事曆多視圖與多人團隊權限。

### 4.3 迭代路線圖
* **v0.1**：`dostack_desktop`（Win / macOS / Ubuntu）完整原生體驗 + 內嵌 MCP（Read-Only 讀取組 4 Tools + 5 Resources）+ 本地匯出備份。
* **v0.1.5**：接通私有化雲端同步（**MySQL 8 + Self-Hosted PowerSync**），交付 `dostack_mobile`（iOS / Android）。
* **v0.2**：開放內嵌 MCP 完整寫入組（Standard Write / Full Access，總計 15 Tools）、回收站還原 UI 與雲端 Remote MCP。

---

## 5. 資料庫 Schema 設計（`packages/dostack_core`）

### 5.1 核心設計規範
* **主鍵**：全表採用 **UUIDv7（`TEXT`）**，離線即可生成全域唯一且按時間遞增的 ID。
* **時間戳**：統一存 **UTC 毫秒整數（`INTEGER`）**；`due_date` 存純日期字串 `'YYYY-MM-DD'` 避免跨時區偏移。
* **軟刪除**：全表以 `deleted_at` 實作 Tombstone，相容多端增量同步與 MCP 復原。
* **短代碼防衝突**：`tasks.task_key`（如 `APP-12`）刻意不設 `UNIQUE`，所有外鍵與同步皆認 `id`（UUIDv7）。

### 5.2 DDL 定義（相容 Drift `.drift` 檔案）

```sql
-- 連線初始化必設參數
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 5000;

-- 1. 專案表
CREATE TABLE projects (
    id             TEXT    PRIMARY KEY,                    -- UUIDv7
    slug           TEXT    NOT NULL,                       -- 如 'dostack-v1'、'inbox'
    key_prefix     TEXT    NOT NULL,                       -- 如 'APP'、'INB'（建立任務後鎖定不可改）
    name           TEXT    NOT NULL,
    summary        TEXT    NOT NULL DEFAULT '',
    context_md     TEXT    NOT NULL DEFAULT '',            -- 專案背景、技術棧與規範（Markdown）
    color_hex      TEXT    NOT NULL DEFAULT '#52525B',     -- 預設中性石板灰（去 AI 紫藍預設色）
    next_task_seq  INTEGER NOT NULL DEFAULT 1,
    status         TEXT    NOT NULL DEFAULT 'active'
                   CHECK (status IN ('active', 'archived')),
    is_system      INTEGER NOT NULL DEFAULT 0,             -- 1 代表內建系統專案（如 inbox，不可刪/封存/改 slug）
    sort_order     REAL    NOT NULL DEFAULT 0,             -- Fractional Indexing
    created_at     INTEGER NOT NULL,
    updated_at     INTEGER NOT NULL,
    deleted_at     INTEGER
);

CREATE UNIQUE INDEX idx_projects_slug_active
    ON projects(slug) WHERE deleted_at IS NULL;

-- 2. 任務表（支援一般任務、缺陷 Bug、PR；不可使用 WITHOUT ROWID）
CREATE TABLE tasks (
    id             TEXT    PRIMARY KEY,                    -- UUIDv7
    project_id     TEXT    NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    seq_num        INTEGER NOT NULL,
    task_key       TEXT    NOT NULL,                       -- 如 'APP-12'
    task_type      TEXT    NOT NULL DEFAULT 'task'
                   CHECK (task_type IN ('task', 'bug', 'pr')),
    title          TEXT    NOT NULL,
    notes_md       TEXT    NOT NULL DEFAULT '',
    external_ref   TEXT,                                   -- 如 'PR #142'、'fix/wal-lock'
    external_url   TEXT,                                   -- GitHub / GitLab PR 或 Issue 連結
    status         TEXT    NOT NULL DEFAULT 'todo'
                   CHECK (status IN ('todo', 'in_progress', 'blocked', 'done', 'canceled')),
    priority       TEXT    NOT NULL DEFAULT 'p2'
                   CHECK (priority IN ('p0', 'p1', 'p2', 'p3')),
    due_date       TEXT,                                   -- 'YYYY-MM-DD'
    sort_order     REAL    NOT NULL DEFAULT 0,
    completed_at   INTEGER,
    modified_by    TEXT    NOT NULL DEFAULT 'user'
                   CHECK (modified_by IN ('user', 'mcp', 'sync')),
    created_at     INTEGER NOT NULL,
    updated_at     INTEGER NOT NULL,
    deleted_at     INTEGER
);

CREATE INDEX idx_tasks_project_active
    ON tasks(project_id, status, task_type, priority, sort_order) WHERE deleted_at IS NULL;
CREATE INDEX idx_tasks_due_active
    ON tasks(due_date, status) WHERE deleted_at IS NULL AND due_date IS NOT NULL;
CREATE INDEX idx_tasks_key_lookup
    ON tasks(task_key) WHERE deleted_at IS NULL;
CREATE INDEX idx_tasks_updated_at
    ON tasks(updated_at);

-- 3. 子任務表（單層）
CREATE TABLE subtasks (
    id             TEXT    PRIMARY KEY,
    task_id        TEXT    NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,
    title          TEXT    NOT NULL,
    is_done        INTEGER NOT NULL DEFAULT 0 CHECK (is_done IN (0, 1)),
    sort_order     REAL    NOT NULL DEFAULT 0,
    created_at     INTEGER NOT NULL,
    updated_at     INTEGER NOT NULL,
    deleted_at     INTEGER
);

CREATE INDEX idx_subtasks_task_active
    ON subtasks(task_id, sort_order) WHERE deleted_at IS NULL;

-- 4. 標籤與關聯表
CREATE TABLE tags (
    id             TEXT    PRIMARY KEY,
    name           TEXT    NOT NULL,
    color_hex      TEXT    NOT NULL DEFAULT '#71717A',
    created_at     INTEGER NOT NULL,
    updated_at     INTEGER NOT NULL,
    deleted_at     INTEGER
);

CREATE UNIQUE INDEX idx_tags_name_active
    ON tags(name) WHERE deleted_at IS NULL;

CREATE TABLE task_tags (
    task_id        TEXT    NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,
    tag_id         TEXT    NOT NULL REFERENCES tags(id)  ON DELETE CASCADE,
    created_at     INTEGER NOT NULL,
    PRIMARY KEY (task_id, tag_id)
);

CREATE INDEX idx_task_tags_tag_id ON task_tags(tag_id);

-- 5. 任務關聯表（支援阻塞依賴與 PR 修復 Bug 關聯）
CREATE TABLE task_relations (
    source_task_id TEXT    NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,
    target_task_id TEXT    NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,
    relation_type  TEXT    NOT NULL DEFAULT 'blocked_by'
                   CHECK (relation_type IN ('blocked_by', 'fixes', 'relates_to')),
    created_at     INTEGER NOT NULL,
    PRIMARY KEY (source_task_id, target_task_id, relation_type),
    CHECK (source_task_id != target_task_id)
);

-- 6. FTS5 全文檢索索引（查詢詞 < 3 字元時於 Dart 層自動降級為 LIKE）
CREATE VIRTUAL TABLE tasks_fts USING fts5(
    title,
    notes_md,
    external_ref,
    content='tasks',
    content_rowid='rowid',
    tokenize='trigram'
);

CREATE TRIGGER trg_tasks_fts_insert AFTER INSERT ON tasks
WHEN NEW.deleted_at IS NULL
BEGIN
    INSERT INTO tasks_fts(rowid, title, notes_md, external_ref)
    VALUES (NEW.rowid, NEW.title, NEW.notes_md, COALESCE(NEW.external_ref, ''));
END;

CREATE TRIGGER trg_tasks_fts_delete AFTER DELETE ON tasks
BEGIN
    INSERT INTO tasks_fts(tasks_fts, rowid, title, notes_md, external_ref)
    VALUES ('delete', OLD.rowid, OLD.title, OLD.notes_md, COALESCE(OLD.external_ref, ''));
END;

CREATE TRIGGER trg_tasks_fts_update AFTER UPDATE OF title, notes_md, external_ref, deleted_at ON tasks
BEGIN
    INSERT INTO tasks_fts(tasks_fts, rowid, title, notes_md, external_ref)
    SELECT 'delete', OLD.rowid, OLD.title, OLD.notes_md, COALESCE(OLD.external_ref, '')
    WHERE OLD.deleted_at IS NULL;

    INSERT INTO tasks_fts(rowid, title, notes_md, external_ref)
    SELECT NEW.rowid, NEW.title, NEW.notes_md, COALESCE(NEW.external_ref, '')
    WHERE NEW.deleted_at IS NULL;
END;
```

---

## 6. 內嵌 MCP 協議與完整工作區維護（`packages/dostack_mcp_server`）

### 6.1 網路安全模型（預設本機迴路 + 可選局域網存取）與三級權限矩陣
* **雙模式監聽綁定（Opt-In 局域網存取）**：
  * **Loopback Only（預設）**：強制監聽 `InternetAddress.loopbackIPv4`（`127.0.0.1:48321`），不暴露於區網。
  * **LAN Access（顯式開啟）**：可於 Desktop 設定頁開啟「允許局域網存取（Allow LAN Access）」，原地重啟內嵌 `HttpServer`（免重啟 App）並綁定 `InternetAddress.anyIPv4`（`0.0.0.0:48321`）或指定局域網網卡 IPv4；僅建議於可信私網使用，跨網段或不可信網路建議搭配 Tailscale / WireGuard 加密通道。
* **私網與 CIDR 來源 IP 白名單**：開啟局域網模式時，預設僅放行本機與標準私網段（`127.0.0.0/8`、`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、`100.64.0.0/10` Tailscale 網段），並支援在設定頁收窄為指定客戶端 IP／CIDR 清單；非白名單來源一律回傳 `403 Forbidden`。
* **防 DNS Rebinding（Origin 安全校驗）**：若請求包含 `Origin` 標頭且非 `localhost` / `127.0.0.1`，一律回傳 `403 Forbidden`，防止瀏覽器頁面透過 DNS Rebinding 存取本機或局域網 MCP。
* **強制高熵 Bearer Token 與失敗限流**：Desktop 首次啟動自動產生 32-byte 隨機 Token 存於本地設定，所有請求皆以恆定時間比對（Constant-Time Compare）驗證 `Authorization: Bearer <token>`，支援一鍵輪換且舊 Token 立即失效。單一來源 IP 連續鑑權失敗（`401`）達閾值（如 10 次／分鐘）自動暫時封鎖 5 分鐘（`429 Too Many Requests`），設定頁同步顯示最近活躍連線 IP 與時間。
* **Server Instructions**：初始化回應內建 512 字元內的精煉說明，引導 Codex、Claude Code 與 Antigravity 正確調用工具。

**桌面端三級權限開關（動態控制 `tools/list` 暴露清單與執行攔截）**：

| 桌面端權限層級 | 暴露工具數 | 專案層級 Tools（5 支） | 任務層級 Tools（10 支） |
| :--- | :---: | :--- | :--- |
| **Read-Only（唯讀，預設）** | 4 | `list_projects`、`get_project` | `query_tasks`、`get_tasks_detail` |
| **Standard Write（標準協作）** | 11 | 上述 + `create_project`、`update_project` | 上述 + `create_task`、`update_task`、`manage_subtasks`、`manage_task_relations`、`batch_update_tasks` |
| **Full Access（完整維護）** | 15 | 上述 + `delete_project`、`restore_project` | 上述 + `delete_task`、`restore_task` |

### 6.2 MCP Resources（5 個唯讀脈絡視圖，Markdown 優先省 Token）

| URI / Template | 用途與輸出重點 |
| :--- | :--- |
| `dostack://projects` | 所有進行中專案鳥瞰清單（Slug、名稱、一句話摘要、待辦／缺陷／阻塞計數）。 |
| `dostack://focus/today` | 跨專案「今日焦點」（今日到期、逾期、`P0/P1` 任務）。 |
| `dostack://projects/{project_ref}/context` | **核心專案脈絡頁**：`context_md` + 統計摘要 + 精簡版活躍任務樹。 |
| `dostack://projects/{project_ref}/tasks{?status,type,priority,limit}` | 依條件過濾的專案任務清單（單行壓縮格式）。 |
| `dostack://tasks/{task_ref}` | 單一任務完整詳情（`notes_md`、子任務、標籤、`external_url`、關聯鏈）。 |

**省 Token 輸出範例**（一般 `task` 省略前綴，僅標記 `[BUG]` 與 `[PR]`）：
```markdown
## Active Tasks
- [~] `APP-12` (P0) `[BUG]` 修正 SQLite WAL 並發寫入逾時 `#backend` *(has_notes)*
- [ ] `APP-19` (P1) `[PR]` feat: 內嵌 Streamable HTTP MCP `(PR #42)` `#mcp` *(fixes: APP-12)*
- [ ] `APP-21` (P2) 調整桌面端系統托盤圖示 `#ui`
```

### 6.3 完整 MCP Tools 規格（共 15 支）

#### A. 讀取組（4 支，皆標記 `readOnlyHint: true`）
| Tool 名稱 | 核心參數 | 用途與設計重點 |
| :--- | :--- | :--- |
| **`list_projects`** | `include_archived` | 列出專案 Slug、名稱、摘要與各狀態任務計數。 |
| **`get_project`** | `project_ref`, `include_active_tasks` | 讀取單一專案全文 `context_md`、`updated_at` 版本時間戳與統計；修改 `context_md` 前必先呼叫。 |
| **`query_tasks`** | `project_ref`, `task_types`, `statuses`, `priorities`, `tags`, `due_before`, `search`, `detail` (`compact`/`full`), `limit`, `cursor` | 主力查詢、分頁與 SQLite FTS5 全文檢索；支援 `task_types: ["bug"]` 或 `["pr"]` 精準篩選。 |
| **`get_tasks_detail`** | `task_refs` (1–10 筆), `include_project_context` | 批次深讀完整 Markdown 備註、子任務、標籤與關聯鏈。 |

#### B. 專案維護寫入組（4 支）
| Tool 名稱 | 核心參數 | Annotations 與設計重點 |
| :--- | :--- | :--- |
| **`create_project`** | `name`, `slug`, `key_prefix`, `summary`, `context_md`, `color_hex`（預設 `#52525B`） | 建立新專案工作區；省略 `slug` / `key_prefix` 時自動推導並確保唯一性。 |
| **`update_project`** | `project_ref`, `name`, `slug`, `summary`, `color_hex`, `status` (`active`/`archived`), `append_context_md`, `context_md`, `expected_updated_at`, `position` | 增量更新中繼資料、排序、**封存／解除封存**與脈絡文件；優先使用 `append_context_md`，整份覆寫支援 `expected_updated_at` 樂觀鎖。 |
| **`delete_project`** | `project_ref`, `task_handling` (`block_if_active` / `move_to_inbox` / `soft_delete_all`) | **`destructiveHint: true`**。軟刪除專案，預設若仍有未完成任務則攔截拒絕。 |
| **`restore_project`** | `project_id`, `new_slug`, `restore_tasks` | 復原被軟刪除的專案，支援避開 `slug` 衝突與選擇性同步還原連帶軟刪的任務。 |

#### C. 任務維護寫入組（7 支）
| Tool 名稱 | 核心參數 | Annotations 與設計重點 |
| :--- | :--- | :--- |
| **`create_task`** | `project_ref`, `title`, `task_type`, `external_ref`, `external_url`, `fixes_task_refs`, `notes_md`, `priority`, `due_date`, `tags`, `subtasks` | 單次呼叫建立任務／Bug／PR、自動 Upsert 標籤、拆解子任務並綁定 `fixes` 關聯。 |
| **`update_task`** | `task_ref`, `project_ref` (跨專案移動), `title`, `task_type`, `status`, `priority`, `due_date`, `external_ref`, `external_url`, `append_note`, `notes_md`, `add_tags`, `remove_tags`, `position` | 增量修改所有欄位、標籤、排序與跨專案移動；補充進度優先使用 `append_note`。 |
| **`manage_subtasks`** | `task_ref`, `operations` (`add`/`update`/`delete`, 1–30 筆), `reorder_ids` | 單一交易內完成子任務新增、改名、勾選、刪除與重排順序。 |
| **`manage_task_relations`** | `action` (`add`/`remove`), `source_task_ref`, `target_task_ref`, `relation_type` (`blocked_by`/`fixes`/`relates_to`) | 維護任務間阻塞與 PR 修復關聯，內建循環依賴檢查。 |
| **`batch_update_tasks`** | `task_refs` (1–30 筆), `project_ref`, `status`, `priority`, `add_tags`, `remove_tags`, `comment` | 單一原子交易批次改狀態、優先級、批次搬移專案、貼標／去標與附註說明。 |
| **`delete_task`** | `task_ref`, `reason` | **`destructiveHint: true`**。軟刪除任務（寫入 `deleted_at` 並移出 FTS5，保留子任務與關聯供復原）。 |
| **`restore_task`** | `task_id` (UUIDv7) | 無損復原先前被軟刪除的任務、子任務、標籤與關聯。 |

### 6.4 完整維護能力的關鍵工程防護
1. **系統專案（`inbox`）保護**：強制攔截針對 `is_system == 1` 的 `slug` 修改、`archived` 封存與 `delete_project` 刪除；僅允許維護其 `summary` 與 `context_md`（可存放收件匣自動分類規則）。
2. **`key_prefix` 鎖定與跨專案移動**：專案一旦產生任務（`next_task_seq > 1`）即鎖定 `key_prefix`；任務跨專案移動時保留 UUIDv7 不變，重配目標專案 `task_key` 並在回傳中附帶 `old_task_key` 與新 `task_key`。
3. **依賴防環與排序重平衡**：新增 `blocked_by` 前執行 DFS 防環檢查；調整 `sort_order` 時若相鄰間距小於 `0.000001`，同交易內以 `1000.0` 步長重新均分。
4. **專案白名單（Scope 隔離）邊界**：啟用白名單時，`update_project` / `delete_project` 與所有任務 Tool 嚴格受限於白名單內專案；並提供獨立勾選「允許 AI 新建專案（建立後自動加入白名單）」，預設關閉。

### 6.5 三大 AI 客戶端對接配置（Desktop 設定頁一鍵生成）

> Desktop 設定頁支援一鍵切換複製「本機端點（`127.0.0.1`）」或「局域網端點（自動偵測活躍局域網 IPv4，如 `192.168.x.x`）」，以下以本機端點為例，開啟局域網模式時替換主機位址即可。

* **Codex**（`~/.codex/config.toml`）：
  ```toml
  [mcp_servers.dostack]
  url = "http://127.0.0.1:48321/mcp"
  http_headers = { "Authorization" = "Bearer YOUR_LOCAL_TOKEN" }
  ```
* **Claude Code**（CLI 一鍵註冊全域 User 作用域）：
  ```bash
  claude mcp add --transport http --scope user dostack http://127.0.0.1:48321/mcp \
    --header "Authorization: Bearer YOUR_LOCAL_TOKEN"
  ```
* **Antigravity**（`~/.gemini/config/mcp_config.json`）：
  ```json
  {
    "mcpServers": {
      "dostack": {
        "serverUrl": "http://127.0.0.1:48321/mcp",
        "headers": {
          "Authorization": "Bearer YOUR_LOCAL_TOKEN"
        }
      }
    }
  }
  ```

---

## 7. 共享 UI 架構、狀態流與三語即時切換（`packages/dostack_ui`）

### 7.1 Riverpod 四層狀態流（Drift SSOT）
1. **Infrastructure**：`appDatabaseProvider`、`sharedPrefsProvider`。
2. **Ephemeral UI State**：`activeScopeProvider`（`TodayFocusScope` / `ProjectScope`）、`taskFilterProvider`（含 `Set<TaskType> types` 分段篩選）、`selectedTaskIdProvider`、`themeModeProvider`、`appLanguageProvider`。
3. **Reactive Read（`StreamProvider`）**：`projectsStreamProvider`、`currentTasksStreamProvider`、`taskDetailStreamProvider.family`，全數直接訂閱 Drift `.watch()`。
4. **Command / Mutation**：`taskActionsProvider`，所有寫入僅操作 SQLite，由 Drift 自動驅動 UI 刷新。

### 7.2 深淺色主題與簡繁英三語即時切換
* **深淺色主題**：支援 `system` / `light` / `dark` 三態，持久化於 `SharedPreferences`；Desktop 端監聽 `themeModeProvider` 並同步呼叫 `windowManager.setBrightness(...)`。
* **簡繁英三語（零重啟）**：採用 ISO 15924 `scriptCode` 區分簡繁，避免香港／新加坡地區回退錯亂：
  * `app_en.arb`（English，模板）
  * `app_zh_Hans.arb`（简体中文）
  * `app_zh_Hant.arb`（繁體中文）
  * `app_zh.arb`（兜底）
  * Desktop 端監聽 `appLanguageProvider`，切換語言時即時載入對應 `AppLocalizations` 並重建系統托盤選單文案。

### 7.3 關鍵互動防抖與體驗設計
* **防切換閃爍**：列表讀取 `tasksAsync.valueOrNull`，切換專案或類型篩選時保留上一筆畫面直到新串流落地。
* **防編輯器游標跳動**：`TaskDetailView` 以 `ValueKey(taskId)` 重建 Controller，打字採 400ms Debounce 寫入；若偵測到 `modified_by == 'mcp'`，僅在詳情區更新時間旁顯示極小單色提示，不強制覆蓋正在焦點輸入的編輯器。
* **類型快速篩選與範本**：列表上方提供 `全部 | 任務 | 缺陷 | PR` 分段篩選；新建 `bug` / `pr` 提供一鍵套用 Markdown 輕量範本。

---

## 8. 視覺設計系統（去 AI 味／原生工業工具美學）

DoStack 的視覺基準鎖定在 **Things 3、Linear、Zed、Apple Notes** 的克制工具美學：讓專案結構、任務文字與短代碼成為唯一主角，MCP 則像 IDE 底部的 Git / LSP 狀態一樣安靜存在。

### 8.1 視覺紅線（嚴格禁用清單）
1. **禁用紫藍漸層與霓虹發光**：全面淘汰 `#4F46E5` Indigo 與漸層背景，回歸紙墨中性灰階與單一克制強調色。
2. **禁用閃光 `✨`、機器人與大腦圖示**：MCP 僅以極簡線框插頭或 6px 實心狀態圓點表示，定位為基礎設施而非「AI 魔法」。
3. **禁用卡片套卡片與模糊陰影**：桌面三欄零卡片、零 Drop Shadow，純靠相鄰灰階差與 **1px 實線髮絲分隔線**建立層級；元件圓角壓縮在 **4px–6px**。
4. **禁用問候語橫幅與假儀表板**：開啟即直達任務列表，進度統計收斂為側欄等寬純數字計數。
5. **禁用彩虹膠囊標籤（Rainbow Pills）**：標籤採無背景或極淺灰底描邊；僅 `P0` 與 `[BUG]` 保留低飽和度警示色。
6. **禁用 Material 3 預設紫霧與閃爍水波紋**：徹底覆寫 Flutter 預設 `ThemeData`。

### 8.2 紙墨中性色與碳灰深色 Token（`DoStackColors`）

| 語意 Token | 淺色模式（紙感白） | 深色模式（碳墨灰） | 使用位置 |
| :--- | :--- | :--- | :--- |
| `bgSidebar` | `#F5F5F4` | `#111113` | 左側專案欄（macOS 可微疊原生視窗材質） |
| `bgCanvas` | `#FFFFFF` | `#161618` | 中間任務列與右側詳情編輯區 |
| `bgHover` | `#EFEFED` | `#202024` | 滑鼠懸停、選中項目的微底色 |
| `borderHairline` | `#E5E5E3` | `#26262A` | 三欄分隔線、輸入框與對話框邊框（統一 `1px`） |
| `textPrimary` | `#18181B` | `#ECECEE` | 任務標題、Markdown 正文 |
| `textSecondary` | `#71717A` | `#8E8E93` | 專案摘要、日期、等寬短代碼、停用文字 |
| `accent` | `#18181B`（輔色 `#2563EB`） | `#E4E4E7`（輔色 `#3B82F6`） | 主操作按鈕、焦點框（克制單色） |
| `semanticBug` | `#C83232` | `#E56B6F` | 低飽和度磚紅，僅用於 `[BUG]` 圖示與文字 |
| `semanticPr` | `#0F766E` | `#2DD4BF` | 低飽和度松綠／青色，刻意避開 AI 紫色系 |

### 8.3 排版、資訊密度與低調 MCP 狀態列
* **原生字體 + 等寬元資料**：正文嚴格走各平台原生字體（macOS `SF Pro`/蘋方、Windows `Segoe UI`/微軟雅黑、Ubuntu `Inter`/`Noto Sans CJK`）；`task_key`（`APP-12`）、`external_ref`（`PR #42`）、到期日、側欄計數與端口 `:48321` 一律採用 `11–12px` 等寬字體搭配 `FontFeature.tabularFigures()` 確保縱向精準對齊。
* **桌面緊湊密度**：桌面端任務單列高度控制在 **36px–40px**（單行可掃描 15–20 條任務）；行動端放寬至 **48px–52px** 兼顧觸控精準度。右側詳情區採無邊框文件紙張感。
* **靜音 MCP 狀態列**：不在側欄放大型「AI 中心」入口，僅於左側欄最底部固定 **28px 高狀態條**（本機模式顯示 `● MCP :48321 · RO`，開啟局域網模式時明確標示為 `● MCP LAN :48321 · RO`，6px 實心點、無脈衝發光動畫），點擊直接開啟設定面板；AI 修改任務後僅於更新時間旁顯示極小單色字樣 `Updated via MCP · 2m ago`。

### 8.4 Flutter 去 Material 3 預設感實作準則（`DoStackTheme`）
* **禁止使用 `ColorScheme.fromSeed`**：顯式建構純中性 `ColorScheme`，杜絕 M3 薰衣草紫霧染色。
* **桌面端關閉水波紋**：桌面端設 `splashFactory: NoSplash.splashFactory` 與 `highlightColor: Colors.transparent`，改用乾脆的 `hoverColor` 即時回饋。
* **零陰影與零 SurfaceTint**：`CardThemeData` 與 `DialogThemeData` 統一設 `elevation: 0`、`surfaceTintColor: Colors.transparent`，並加上 `1px` `borderHairline` 實線邊框。
* **克制元件密度**：桌面端設 `visualDensity: VisualDensity.compact`，Checkbox 採 `4px` 圓角與 `1.5px` 細描邊。

---

## 9. Desktop 專屬原生體驗與五端打包避坑

### 9.1 Desktop 原生系統能力（`apps/dostack_desktop`）
1. **關閉隱藏後台**：透過 `window_manager` 啟用 `setPreventClose(true)`，攔截 `onWindowClose` 改為 `hide()`（Windows 同步 `setSkipTaskbar(true)`），保持內嵌 MCP 在線。
2. **系統托盤常駐**：透過 `tray_manager` 顯示即時狀態（如 `MCP: Running on :48321 [Read-Only]`）、開機自啟勾選與「真正結束」（先關閉 `EmbeddedMcpServer` 與 `AppDatabase` 再結束進程）。macOS 使用純黑透明底 `@2x` 模板圖示並設 `isTemplate: true`。
3. **開機靜默自啟**：透過 `launch_at_startup` 註冊啟動參數 `--minimized`，開機後直接縮入托盤並啟動 MCP，不彈出主視窗。
4. **macOS 一體化隱藏標題欄**：
   * 原生側於 `MainFlutterWindow.swift` 設定 `titleVisibility = .hidden`、`titlebarAppearsTransparent = true`、`.fullSizeContentView` 消除冷啟動閃爍；於 `AppDelegate.swift` 實作 `applicationShouldHandleReopen` 支援點擊 Dock 恢復隱藏視窗。
   * Flutter 側於三欄頂部預留 `40px` `DragToMoveArea` 拖拽區，左欄於 macOS 下左側預留 `78px` 給原生紅黃綠交通燈。

### 9.2 五大平台打包與避坑清單

| 平台 | 發布格式 | 關鍵注意事項 |
| :--- | :--- | :--- |
| **Windows** | MSIX / Inno Setup | 必須實作**單實例鎖**（防開機縮入托盤後雙擊捷徑重複啟動導致 `48321` 端口衝突，重複啟動時自動喚起已有視窗）；開啟局域網 MCP 時需於 Windows Defender 防火牆允許私人網路入站連線。 |
| **macOS** | DMG + Notarization / MAS | 托盤圖示需設 `isTemplate: true`；點擊 Dock 需正確恢復隱藏視窗；開啟局域網 MCP 時需於系統應用防火牆放行入站連線。 |
| **Ubuntu** | `.deb` / AppImage | 打包需包含 `libayatana-appindicator3-dev` 依賴以支援 GNOME 系統托盤；開機自啟寫入 `~/.config/autostart/dostack.desktop`；若啟用 `ufw` 且開啟局域網 MCP，需放行 `48321/tcp`。 |
| **iOS** | App Store / TestFlight | 由 `apps/dostack_mobile` 獨立建置，零 MCP 依賴，專注離線秒開與雲端同步。 |
| **Android** | Google Play / APK | 同 iOS，專注快速記錄、滑動手勢與背景靜默同步。 |

---

## 10. 私有化雲端同步架構（MySQL 8 + Self-Hosted PowerSync）

DoStack 雲端同步採 **完全私有化自託管方案**：直接復用既有的 **MySQL 8** 作為雲端事實來源，搭配開源 **PowerSync Service Open Edition**（`powersync-ja/powersync-service`）與極薄的 **DoStack Sync API** 完成五端離線優先雙向即時同步。

### 10.1 雙向同步鏈路

```text
[Desktop / Mobile 本地 Drift SQLite]
   │
   ├── 1. 上傳本地變更（CRUD Upload Queue）
   │      ──▶ HTTPS (JWT / Bearer) ──▶ [DoStack Sync API] ──▶ 寫入 [MySQL 8]
   │                                                                │
   │                                                 (訂閱 Binlog ROW + GTID)
   │                                                                ▼
   └── 2. 增量即時下推（WebSocket Stream）◀──────────── [PowerSync Service]
```

1. **本地寫入與上傳（Upload）**：用戶或 Desktop 內嵌 MCP 寫入本地 SQLite 後，PowerSync Flutter SDK 自動將變更寫入本地上傳佇列；聯網時批次送往 `DoStack Sync API` 校驗權限並寫入 MySQL 8。
2. **Binlog 串流與下推（Download）**：PowerSync Service 直接讀取 MySQL 8 的 **Binlog（Row 模式 + GTID）**，依 `sync_rules.yaml` 過濾出對應 `user_id` 的資料分桶（Buckets），透過 WebSocket 毫秒級下推至所有在線設備的本地 SQLite；各端 `tasks_fts` 檢索索引僅在本地由 SQLite Triggers 自動維護，不進 MySQL 8。
3. **衝突處理**：多端離線同改同一筆任務時，預設依 UTC 毫秒 `updated_at` 採行級／欄位級 **LWW（Last-Write-Wins）** 合併；所有刪除走 `deleted_at` 軟刪除 Tombstone，防止離線資料復活。

### 10.2 MySQL 8 前置配置與雲端表差異
* **必開參數（`my.cnf`）**：
  ```ini
  log_bin = ON
  binlog_format = ROW
  binlog_row_image = FULL
  gtid_mode = ON
  enforce_gtid_consistency = ON
  ```
* **專用複製帳號**：為 PowerSync 建立僅具 `REPLICATION SLAVE`、`REPLICATION CLIENT` 與業務庫 `SELECT` 權限的專用帳號；`DoStack Sync API` 使用獨立讀寫帳號。
* **多租戶歸屬欄位**：雲端 MySQL 8 業務表（`projects`、`tasks`、`subtasks`、`tags`、`task_tags`、`task_relations`）與本地 SQLite 欄位對齊，主鍵採 `CHAR(36)` 存 UUIDv7，並統一增加 `user_id CHAR(36) NOT NULL` 供 PowerSync Sync Rules 做租戶隔離。

### 10.3 私有化公網部署與安全基線
* **伺服器資源要求**：排除既有 MySQL 8，額外運行 `PowerSync Service` + `DoStack Sync API`（Docker Compose）僅需 **1 vCPU / 2 GB RAM 起**（推薦 **2 vCPU / 2–4 GB RAM**）。
* **公網端口與 HTTPS**：僅透過 Caddy / Nginx 反向代理對公網開放單一 **HTTPS** 端口（滿足 iOS ATS 與 Android 安全傳輸規範，避免明文暴露 Token）；MySQL `3306` 與 PowerSync 內部端口嚴禁暴露公網。
* **鑑權與備份**：所有 Sync API 與 PowerSync WebSocket 連線統一驗證短效 JWT（由 `DoStack Sync API` 簽發並注入 `user_id` Claim）；配合每日 `mysqldump`／快照定時備份。