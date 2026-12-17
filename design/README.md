# DoStack 高保真视觉设计稿与架构图（v1.0 全覆盖）

本目录包含基于 [dostack.md](../dostack.md)（`v1.0`）「去 AI 味／原生工业工具美學」规范，通过 Flow MCP（Nano Banana 3，2K 输出）生成的 **14 张高保真 UI 设计稿** 与 **4 张高保真系统架构图**（共 18 张 2K 视觉资产）。

## 一、品牌 Logo 与多端图标资产（`design/logo/` · Precision Check Stack）

| 文件 | 用途说明 |
| :--- | :--- |
| [brand-sheet.jpeg](./logo/brand-sheet.jpeg) | 方案 B（Precision Check Stack）2K 品牌展示板 |
| [dostack-icon-dark.svg](./logo/dostack-icon-dark.svg) / [1024.png](./logo/dostack-icon-dark-1024.png) | 主应用图标（碳墨深色 `#161618` 底 + `#0F766E` 松绿勾，适用于五端打包） |
| [dostack-icon-light.svg](./logo/dostack-icon-light.svg) / [1024.png](./logo/dostack-icon-light-1024.png) | 浅色纸白应用图标变体 |
| [dostack-mark.svg](./logo/dostack-mark.svg) | 透明底纯图形 Mark |
| [dostack-wordmark.svg](./logo/dostack-wordmark.svg) | 横排品牌字标组合（Mark + `DoStack`） |
| [dostack-tray-template.svg](./logo/dostack-tray-template.svg) / [@2x.png](./logo/dostack-tray-template@2x.png) | macOS 纯黑菜单栏系统托盘模板图标（`isTemplate: true`，36×36px） |

## 二、系统与安全架构图（4 张 · `design/diagrams/`）

| 编号 | 文件 | 图表说明 |
| :---: | :--- | :--- |
| A1 | [01-functional-architecture.jpeg](./diagrams/01-functional-architecture.jpeg) | 功能与 Melos Monorepo 架构图（四层解耦 + Mobile 零 MCP 隔离边界） |
| A2 | [02-deployment-topology.jpeg](./diagrams/02-deployment-topology.jpeg) | 部署与网络拓扑图（本机/LAN、Mobile、私有化 Docker + MySQL 8 + PowerSync） |
| A3 | [03-data-flow-sync.jpeg](./diagrams/03-data-flow-sync.jpeg) | 端到端数据流与同步链路图（Local-First 闭环、离线上传队列、Binlog 实时下推） |
| A4 | [04-data-security.jpeg](./diagrams/04-data-security.jpeg) | 数据安全与纵深防御架构图（本机/LAN 防护、MCP 治理、云端多租户与备份恢复） |

## 三、高保真 UI 设计稿（14 张）

| 编号 | 文件 | 视图说明 | 主题 | 对应模块 |
| :---: | :--- | :--- | :---: | :--- |
| 01 | [01-desktop-main-light.jpeg](./01-desktop-main-light.jpeg) | Desktop 主工作区 · 项目任务视图 | 纸感白（Light） | `apps/dostack_desktop` |
| 02 | [02-desktop-main-dark.jpeg](./02-desktop-main-dark.jpeg) | Desktop 主工作区 · 项目任务视图 | 碳墨灰（Dark） | `apps/dostack_desktop` |
| 03 | [03-desktop-mcp-settings-light.jpeg](./03-desktop-mcp-settings-light.jpeg) | Desktop 设置 · 内嵌 MCP（支持局域网访问） | 纸感白（Light） | `apps/dostack_desktop/lib/settings/mcp_page.dart` |
| 04 | [04-desktop-search-context-light.jpeg](./04-desktop-search-context-light.jpeg) | Desktop 全局检索浮层（`Cmd+K` FTS5）与项目脉络 | 纸感白（Light） | `apps/dostack_desktop/lib/shell/` |
| 05 | [05-mobile-dual-screens.jpeg](./05-mobile-dual-screens.jpeg) | Mobile 双屏：Today Focus 列表 + Task Detail / Quick Capture | Light + Dark | `apps/dostack_mobile` |
| 06 | [06-design-system-spec.jpeg](./06-design-system-spec.jpeg) | DoStack Design System 视觉规范总览（色板、排版、组件、行高） | Light + Dark | `packages/dostack_ui` |
| 07 | [07-desktop-today-focus-light.jpeg](./07-desktop-today-focus-light.jpeg) | Desktop 主工作区 · 今日焦点（逾期 / 今日 / P0-P1 跨项目分组） | 纸感白（Light） | `apps/dostack_desktop/lib/shell/` |
| 08 | [08-desktop-project-context-dialog.jpeg](./08-desktop-project-context-dialog.jpeg) | Desktop 项目脉络全视图（`context_md`）与编辑项目弹窗 | 纸感白（Light） | `apps/dostack_desktop` |
| 09 | [09-desktop-system-tray-menu.jpeg](./09-desktop-system-tray-menu.jpeg) | macOS 原生系统托盘常驻菜单（模板图标 + MCP 实时状态） | 原生浅色 | `apps/dostack_desktop/lib/tray/` |
| 10 | [10-desktop-settings-appearance-language.jpeg](./10-desktop-settings-appearance-language.jpeg) | Desktop 设置 · 外观主题、简繁英三语即时切换与桌面行为 | 纸感白（Light） | `apps/dostack_desktop/lib/settings/` |
| 11 | [11-desktop-settings-sync-backup.jpeg](./11-desktop-settings-sync-backup.jpeg) | Desktop 设置 · SQLite WAL 状态、云端同步与本地备份导出 | 纸感白（Light） | `apps/dostack_desktop/lib/settings/` |
| 12 | [12-desktop-trash-restore.jpeg](./12-desktop-trash-restore.jpeg) | Desktop 回收站与软删除无损还原视图（v0.2） | 纸感白（Light） | `apps/dostack_desktop` |
| 13 | [13-mobile-drawer-project.jpeg](./13-mobile-drawer-project.jpeg) | Mobile 双屏：侧边抽屉导航 + 单项目视图与左滑手势（零 MCP） | Light + Dark | `apps/dostack_mobile` |
| 14 | [14-mobile-search-settings.jpeg](./14-mobile-search-settings.jpeg) | Mobile 双屏：FTS5 全文检索 + 移动端设置页（零 MCP） | Light + Dark | `apps/dostack_mobile` |

## 研发落地校对备注
1. **颜色与排版基准**：所有 16 项 `DoStackColors` Hex Token 均以 [dostack.md](../dostack.md#L424-L437) 与 `06-design-system-spec.jpeg` 为准；等宽元数据需开启 `FontFeature.tabularFigures()`。
2. **细节纠偏**：
   - `12-desktop-trash-restore.jpeg` 右上角顶栏多渲染了一个极小机器人线框图标，编码落地时应移除以严格遵守「去 AI 味」视觉红线。
   - `13-mobile-drawer-project.jpeg` 右机任务行中渲染了色号文字标签（`#2DD4BF` / `#E56B6F`），编码落地时仅保留 `[PR]` / `[BUG]` 语义标签。
   - `11-desktop-settings-sync-backup.jpeg` 中云同步副标题为旧版选型（`PowerSync + Supabase`），`v1.0` 已定案为自托管 **MySQL 8 + PowerSync**，编码落地时同步更新文案。
   - 全套 18 张高保真 UI 图与架构蓝图均已去除画布内版本号，确保长期与文档解耦。
