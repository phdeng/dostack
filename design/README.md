# DoStack 高保真视觉设计稿（v2.3）

本目录包含基于 [dostack.md](../dostack.md) 第 8 节「去 AI 味／原生工业工具美學」规范，通过 Flow MCP（Nano Banana 3，2K 输出）生成的 6 张高保真界面设计稿。

## 文件清单

| 文件 | 视图说明 | 主题 | 对应模块 |
| :--- | :--- | :---: | :--- |
| [01-desktop-main-light.jpeg](./01-desktop-main-light.jpeg) | Desktop 主工作区（三栏布局 + 静音 MCP 状态条） | 纸感白（Light） | `apps/dostack_desktop` |
| [02-desktop-main-dark.jpeg](./02-desktop-main-dark.jpeg) | Desktop 主工作区（三栏布局 + 静音 MCP 状态条） | 碳墨灰（Dark） | `apps/dostack_desktop` |
| [03-desktop-mcp-settings-light.jpeg](./03-desktop-mcp-settings-light.jpeg) | Desktop 内嵌 MCP 设置页（端点、Token、三级权限、白名单、客户端配置） | 纸感白（Light） | `apps/dostack_desktop/lib/settings/mcp_page.dart` |
| [04-desktop-search-context-light.jpeg](./04-desktop-search-context-light.jpeg) | Desktop 全局检索浮层（`Cmd+K` FTS5）与项目脉络（`context_md`） | 纸感白（Light） | `apps/dostack_desktop/lib/shell/` |
| [05-mobile-dual-screens.jpeg](./05-mobile-dual-screens.jpeg) | Mobile 核心双屏（Today Focus 列表 + Task Detail / Quick Capture，零 MCP 元素） | Light + Dark | `apps/dostack_mobile` |
| [06-design-system-spec.jpeg](./06-design-system-spec.jpeg) | DoStack Design System v2.3 视觉规范总览（色板、排版、组件、行高） | Light + Dark | `packages/dostack_ui` |

## 研发落地校对备注
1. **颜色与排版基准**：所有 16 项 `DoStackColors` Hex Token 均以 [dostack.md](../dostack.md#L424-L437) 与 `06-design-system-spec.jpeg` 为准；等宽元数据需开启 `FontFeature.tabularFigures()`。
2. **设置页副文案校对**：`03-desktop-mcp-settings-light.jpeg` 中 `Full Access · 15 Tools` 卡片的副文案在实际编码时应替换为 `dostack.md` 第 6.1 节定义（包含项目与任务的软删除及恢复：`delete_project` / `restore_project` / `delete_task` / `restore_task`），不涉及终端/Shell 执行。
3. **规范表拼写备注**：`06-design-system-spec.jpeg` 右下两处标签有细微图像渲染拼写误差（`Darckboxes` 应为 `Dark Checkboxes`，`MCP status status bar` 应为 `MCP status bar`），组件尺寸与 Token 数值均准确无误。
