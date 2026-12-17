<p align="left">
  <img src="./design/logo/dostack-icon-dark.svg" alt="DoStack Logo" width="64" height="64" />
</p>

# DoStack

**以项目为维度、为 AI Agent 而生的跨平台本地优先任务中枢**（*The Project-First, Agent-Ready Todo*）。

[English](./README.md) | **简体中文**

> **当前状态**：设计与架构阶段（`v1.0`）。完整的产品与技术设计文档见 [`dostack.md`](./dostack.md)，全套 2K 高保真视觉设计稿归档于 [`design/`](./design/README.md)。

---

## 为什么做 DoStack？

市面上的 Todo 应用大多是在清单旁边硬塞一个 AI 聊天窗口，而 **DoStack 反过来让结构化的任务工作区成为 AI Agent 的外部大脑（Context Source）**。

人类在五端（Windows、macOS、Ubuntu、iOS、Android）以项目维度高效管理任务、缺陷（Bug）与代码审查（PR）；Codex、Claude Code、Antigravity 等 AI Agent 则通过桌面端内置的本地 MCP 服务实时读取项目脉络并协同维护工作区。

### 核心设计原则

1. **Project-First（项目优先）**：以项目（Project）作为第一公民隔离上下文，每个项目自带 Markdown 脉络文档（`context_md`）与人类可读短代码前缀（如 `APP-12`），兼顾轻量化研发管理与 TodoList 的低门槛。
2. **Local-First（本地优先）**：以本地 SQLite（WAL 模式 + FTS5 trigram 全文检索）作为唯一事实来源，五端离线秒开、数据完全自主可控。
3. **Zero-Setup Embedded MCP（开箱即用内嵌 MCP）**：MCP 服务直接内嵌于 Desktop 端并随应用启动（`http://127.0.0.1:48321/mcp`），免装独立 CLI；与 Flutter UI 同进程共享 Drift 实例，AI 写入后界面零延迟自动刷新。
4. **Agent-Ready & Token-Efficient**：采用渐进式揭露与 Markdown 优先输出，提供 5 个只读 MCP Resources 与 15 支高内聚 Tools，支持三级权限开关（`Read-Only` / `Standard Write` / `Full Access`）与项目白名单隔离。
5. **去 AI 味工业工具美学**：对标 Things 3 / Linear / Zed，采用纸感白与碳墨灰中性色板、1px 实线发丝分隔线、4–6px 紧凑圆角、原生字体搭配等宽数字元信息，以及左侧栏底部 28px 静音 MCP 状态条。

---

## 高保真视觉设计预览（全产品 14 张 2K 设计稿）

### Desktop 核心工作区

| 项目任务工作区（纸感白浅色） | 项目任务工作区（碳墨灰深色） |
| :---: | :---: |
| ![Desktop 浅色主工作区](./design/01-desktop-main-light.jpeg) | ![Desktop 深色主工作区](./design/02-desktop-main-dark.jpeg) |

| 今日焦点（跨项目逾期 / 今日 / 高优分组） | 项目脉络（`context_md`）与编辑项目弹窗 |
| :---: | :---: |
| ![Desktop 今日焦点](./design/07-desktop-today-focus-light.jpeg) | ![Desktop 项目脉络与弹窗](./design/08-desktop-project-context-dialog.jpeg) |

| 全局检索浮层（`Cmd+K` FTS5） | 回收站与软删除无损还原（v0.2） |
| :---: | :---: |
| ![Desktop 全局检索与项目脉络](./design/04-desktop-search-context-light.jpeg) | ![Desktop 回收站与还原](./design/12-desktop-trash-restore.jpeg) |

### Desktop 设置中心与原生系统托盘

| 内嵌 MCP 设置页（支持局域网访问） | macOS 原生系统托盘常驻菜单 |
| :---: | :---: |
| ![Desktop MCP 设置页](./design/03-desktop-mcp-settings-light.jpeg) | ![macOS 系统托盘菜单](./design/09-desktop-system-tray-menu.jpeg) |

| 外观主题与简繁英三语即时切换 | 云端同步与本地 SQLite 备份导出 |
| :---: | :---: |
| ![Desktop 外观与多语设置](./design/10-desktop-settings-appearance-language.jpeg) | ![Desktop 云端同步与本地备份](./design/11-desktop-settings-sync-backup.jpeg) |

### Mobile 端（零 MCP 依赖）与视觉规范总览

| 今日焦点 & 任务详情 / 快速速记 | 侧边抽屉导航 & 单项目左滑手势 |
| :---: | :---: |
| ![Mobile 核心双屏](./design/05-mobile-dual-screens.jpeg) | ![Mobile 抽屉与项目视图](./design/13-mobile-drawer-project.jpeg) |

| 移动端 FTS5 全文检索 & 设置页 | DoStack Design System 视觉规范总览 |
| :---: | :---: |
| ![Mobile 检索与设置](./design/14-mobile-search-settings.jpeg) | ![视觉设计规范总览](./design/06-design-system-spec.jpeg) |

---

## 系统架构、部署、数据流与安全蓝图

| 功能与 Monorepo 架构图 | 部署与网络拓扑图 |
| :---: | :---: |
| ![功能架构图](./design/diagrams/01-functional-architecture.jpeg) | ![部署拓扑图](./design/diagrams/02-deployment-topology.jpeg) |

| 端到端数据流与同步链路图 | 数据安全与纵深防御架构图 |
| :---: | :---: |
| ![数据流与同步图](./design/diagrams/03-data-flow-sync.jpeg) | ![数据安全架构图](./design/diagrams/04-data-security.jpeg) |

采用 **Flutter / Dart Melos Monorepo**，通过依赖边界严格隔离 Desktop 与 Mobile，确保移动端零 MCP 服务端与桌面系统包依赖：

```text
dostack/
├── melos.yaml                          # Monorepo 统一脚本（build_runner、l10n、test、build）
├── packages/
│   ├── dostack_core/                   # [纯 Dart] Drift Schema (SQLite WAL + FTS5)、DAO、UUIDv7、同步引擎
│   ├── dostack_ui/                     # [Flutter 共享] 去 AI 味主题、简繁英三语 (l10n)、Riverpod 状态流
│   └── dostack_mcp_server/             # [纯 Dart] 内嵌 Streamable HTTP MCP Server（5 Resources + 15 Tools）
└── apps/
    ├── dostack_desktop/                # [Win / macOS / Ubuntu] 三栏布局、系统托盘常驻、内嵌 MCP
    └── dostack_mobile/                 # [iOS / Android] 单栏布局、快速速记 FAB、零 MCP 依赖
```

### 核心技术栈

- **UI 与状态流**：Flutter、Riverpod（`StreamProvider` 直接订阅 Drift `.watch()`）
- **本地存储**：Drift（SQLite `WAL` 模式、UUIDv7 主键、软删除 Tombstone、`FTS5` `trigram` 中英文全文检索）
- **内嵌 MCP**：Streamable HTTP，默认仅监听 `127.0.0.1:48321/mcp`（Loopback Only），支持在设置页按需开启局域网远程访问，配备私网/CIDR 白名单、恒定时间 Bearer Token 校验、防 DNS Rebinding Origin 校验与失败限流。
- **私有化云端同步（规划 v0.1.5）**：自托管 **MySQL 8（Binlog ROW + GTID）+ PowerSync Service Open Edition** + 轻量 `DoStack Sync API`，实现五端实时增量同步。

---

## 内嵌 MCP 安全模型、权限矩阵与客户端接入

### 网络模式与局域网安全防护

- **仅本机回环（默认）**：监听 `127.0.0.1:48321/mcp`，仅供本机 AI 客户端接入。
- **可选局域网访问（Opt-In）**：可在 Desktop 设置页显式开启，允许同一可信局域网内的其他设备通过 `http://<LAN_IP>:48321/mcp` 远程接入（开启后底部状态条明确切换显示 `● MCP LAN :48321 · RO`）。内置私网/CIDR 来源白名单（默认放行 `127.0.0.0/8`、`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、`100.64.0.0/10`）、32-byte 高熵 Bearer Token 恒定时间校验、防 DNS Rebinding 跨域拦截及鉴权失败限流；跨网段或不可信网络建议配合 Tailscale / WireGuard。

### 三级权限开关

| 权限级别 | 暴露工具数 | 项目级 Tools（5 支） | 任务级 Tools（10 支） |
| :--- | :---: | :--- | :--- |
| **Read-Only（默认）** | `4` | `list_projects`、`get_project` | `query_tasks`、`get_tasks_detail` |
| **Standard Write** | `11` | 上述 + `create_project`、`update_project` | 上述 + `create_task`、`update_task`、`manage_subtasks`、`manage_task_relations`、`batch_update_tasks` |
| **Full Access** | `15` | 上述 + `delete_project`、`restore_project` | 上述 + `delete_task`、`restore_task` |

### AI 客户端一键配置

Desktop 设置页内置三大 AI 客户端的一键复制配置（开启局域网模式后支持一键切换复制 `127.0.0.1` 或自动探测的局域网 IPv4 地址）：

- **Codex**（`~/.codex/config.toml`）：
  ```toml
  [mcp_servers.dostack]
  url = "http://127.0.0.1:48321/mcp"
  http_headers = { "Authorization" = "Bearer YOUR_LOCAL_TOKEN" }
  ```

- **Claude Code**：
  ```bash
  claude mcp add --transport http --scope user dostack http://127.0.0.1:48321/mcp \
    --header "Authorization: Bearer YOUR_LOCAL_TOKEN"
  ```

- **Antigravity**（`~/.gemini/config/mcp_config.json`）：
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

## 视觉色板 Token（`DoStackColors`）

| 语义 Token | 浅色模式（纸感白） | 深色模式（碳墨灰） | 使用位置 |
| :--- | :---: | :---: | :--- |
| `bgSidebar` | `#F5F5F4` | `#111113` | 左侧项目栏 |
| `bgCanvas` | `#FFFFFF` | `#161618` | 任务列表与右侧详情区 |
| `bgHover` | `#EFEFED` | `#202024` | 悬停与选中项微底色 |
| `borderHairline` | `#E5E5E3` | `#26262A` | 1px 栏间分隔线与边框 |
| `textPrimary` | `#18181B` | `#ECECEE` | 任务标题与 Markdown 正文 |
| `textSecondary` | `#71717A` | `#8E8E93` | 元信息、日期与等宽短代码 |
| `semanticBug` | `#C83232` | `#E56B6F` | 低饱和度 `[BUG]` 语义色 |
| `semanticPr` | `#0F766E` | `#2DD4BF` | 低饱和度 `[PR]` 语义色 |

---

## 迭代路线图

- **v0.1**：`dostack_desktop`（Win / macOS / Ubuntu）原生三栏体验 + 系统托盘常驻 + 内嵌 MCP（`Read-Only` 4 Tools + 5 Resources）+ 本地备份导出。
- **v0.1.5**：接通私有化云端增量同步（**MySQL 8 + PowerSync Service Open Edition**），交付 `dostack_mobile`（iOS / Android）。
- **v0.2**：开放内嵌 MCP 完整写入权限（`Standard Write` / `Full Access`，共 15 Tools）、回收站还原界面与可选云端 Remote MCP。

---

## 相关文档

- [完整产品与技术设计文档（`dostack.md`）](./dostack.md)
- [高保真设计稿索引与落地备注（`design/README.md`）](./design/README.md)
