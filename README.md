<p align="left">
  <img src="./design/logo/dostack-icon-dark.svg" alt="DoStack Logo" width="64" height="64" />
</p>

# DoStack

**The Project-First, Agent-Ready Todo** — a cross-platform, local-first task hub organized by project context and built natively for AI coding agents via an embedded MCP server.

**English** | [简体中文](./README.zh-CN.md)

> **Status**: Design & Architecture Phase (`v1.0`). Full product and technical specification is available in [`dostack.md`](./dostack.md), and 2K high-fidelity UI mockups are archived in [`design/`](./design/README.md).

---

## Why DoStack?

Most todo apps bolt an AI chat sidebar onto a traditional checklist. **DoStack flips the model**: your structured task workspace becomes the **external brain (Context Source)** for AI agents such as Codex, Claude Code, and Antigravity.

Humans manage projects, tasks, bugs, and pull requests across five platforms (Windows, macOS, Ubuntu, iOS, Android); AI agents connect directly to the embedded local MCP server to read project context and maintain the workspace with zero setup.

### Core Design Principles

1. **Project-First**: Projects are first-class citizens with isolated context (`context_md` Markdown docs), human-readable key prefixes (e.g., `APP-12`), and lightweight issue/PR tracking.
2. **Local-First**: Local SQLite (WAL mode + FTS5 trigram full-text search) is the single source of truth — instant offline startup and complete data ownership.
3. **Zero-Setup Embedded MCP**: Desktop runs a Streamable HTTP MCP server (`http://127.0.0.1:48321/mcp`) in the same process as the Flutter UI, sharing one Drift database instance for zero-latency live UI updates.
4. **Agent-Ready & Token-Efficient**: Progressive disclosure via 5 Markdown-first MCP Resources and 15 cohesive Tools, with 3-tier permission controls (`Read-Only`, `Standard Write`, `Full Access`) and project whitelisting.
5. **Anti-AI-Slop Industrial Tool Aesthetic**: Inspired by Things 3, Linear, and Zed — paper-white and carbon-ink monochrome palettes, 1px solid hairlines, compact 4–6px radii, native typography with tabular monospace metadata, and a quiet 28px bottom MCP status strip.

---

## High-Fidelity Design Preview (14 Screens · Full Coverage)

### Desktop Core Workspaces

| Project Workspace (Light) | Project Workspace (Dark) |
| :---: | :---: |
| ![Desktop Main Light](./design/01-desktop-main-light.jpeg) | ![Desktop Main Dark](./design/02-desktop-main-dark.jpeg) |

| Today Focus (Cross-Project) | Project Context (`context_md`) & Edit Dialog |
| :---: | :---: |
| ![Desktop Today Focus](./design/07-desktop-today-focus-light.jpeg) | ![Desktop Project Context & Dialog](./design/08-desktop-project-context-dialog.jpeg) |

| Command Palette (`Cmd+K` FTS5) | Trash & Soft-Delete Restore (v0.2) |
| :---: | :---: |
| ![Desktop Search & Context](./design/04-desktop-search-context-light.jpeg) | ![Desktop Trash & Restore](./design/12-desktop-trash-restore.jpeg) |

### Desktop Settings & Native System Tray

| Embedded MCP Settings (LAN Access) | macOS System Tray Resident Menu |
| :---: | :---: |
| ![Desktop MCP Settings](./design/03-desktop-mcp-settings-light.jpeg) | ![Desktop System Tray](./design/09-desktop-system-tray-menu.jpeg) |

| Appearance & Trilingual Instant Switch | Cloud Sync & Local SQLite Backup |
| :---: | :---: |
| ![Desktop Appearance & Language](./design/10-desktop-settings-appearance-language.jpeg) | ![Desktop Sync & Backup](./design/11-desktop-settings-sync-backup.jpeg) |

### Mobile Client (Zero MCP Dependencies) & Design System

| Today Focus & Task Detail / Quick Capture | Navigation Drawer & Project Swipe Gestures |
| :---: | :---: |
| ![Mobile Dual Screens](./design/05-mobile-dual-screens.jpeg) | ![Mobile Drawer & Project](./design/13-mobile-drawer-project.jpeg) |

| Mobile FTS5 Search & Settings | DoStack Design System Spec |
| :---: | :---: |
| ![Mobile Search & Settings](./design/14-mobile-search-settings.jpeg) | ![Design System Spec](./design/06-design-system-spec.jpeg) |

---

## System Architecture & Security Diagrams

| Functional & Monorepo Architecture | Deployment & Network Topology |
| :---: | :---: |
| ![Functional Architecture](./design/diagrams/01-functional-architecture.jpeg) | ![Deployment Topology](./design/diagrams/02-deployment-topology.jpeg) |

| End-to-End Data Flow & Sync Pipeline | Data Security & Defense-in-Depth |
| :---: | :---: |
| ![Data Flow & Sync](./design/diagrams/03-data-flow-sync.jpeg) | ![Data Security](./design/diagrams/04-data-security.jpeg) |

DoStack uses a **Flutter / Dart Melos Monorepo** with strict dependency isolation between Desktop and Mobile so the mobile app never bundles MCP server or desktop system packages:

```text
dostack/
├── melos.yaml                          # Monorepo scripts (build_runner, l10n, test, build)
├── packages/
│   ├── dostack_core/                   # [Pure Dart] Drift Schema (SQLite WAL + FTS5), DAOs, UUIDv7, Sync
│   ├── dostack_ui/                     # [Flutter Shared] Anti-AI-Slop Theme, en/zh-Hans/zh-Hant l10n, Riverpod
│   └── dostack_mcp_server/             # [Pure Dart] Embedded Streamable HTTP MCP (5 Resources + 15 Tools)
└── apps/
    ├── dostack_desktop/                # [Windows / macOS / Ubuntu] 3-column shell, system tray, embedded MCP
    └── dostack_mobile/                 # [iOS / Android] Single-column shell, quick capture FAB, zero MCP deps
```

### Core Tech Stack

- **UI & State**: Flutter, Riverpod (`StreamProvider` directly observing Drift `.watch()`)
- **Local Storage**: Drift (SQLite `WAL` mode, UUIDv7 primary keys, soft-delete tombstones, `FTS5` with `trigram` tokenizer)
- **Embedded MCP**: Streamable HTTP defaulting to `127.0.0.1:48321/mcp` (Loopback Only), with optional opt-in LAN access (`0.0.0.0:48321` / interface binding) protected by private-network CIDR allowlist, constant-time Bearer Token auth, DNS Rebinding Origin checks, and rate limiting.
- **Private Cloud Sync (Planned v0.1.5)**: Self-hosted **MySQL 8 (Binlog ROW + GTID) + PowerSync Service Open Edition** + lightweight `DoStack Sync API` for real-time incremental cross-device sync.

---

## Embedded MCP Server

### Network Modes & Security

- **Loopback Only (Default)**: Listens on `127.0.0.1:48321/mcp` for local agents only.
- **Opt-In LAN Access**: Can be enabled in Desktop Settings to let other machines on your trusted local network connect via `http://<LAN_IP>:48321/mcp` (the bottom status strip clearly changes to `● MCP LAN :48321 · RO`). Protected by private-subnet/CIDR IP allowlisting (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `100.64.0.0/10`), mandatory 32-byte Bearer Token with constant-time comparison, anti-DNS-Rebinding `Origin` checks, and `401` failure rate limiting. For cross-network or untrusted Wi-Fi access, use Tailscale / WireGuard.

### 3-Tier Permission Matrix

| Permission Tier | Exposed Tools | Project Tools (5) | Task Tools (10) |
| :--- | :---: | :--- | :--- |
| **Read-Only** *(Default)* | `4` | `list_projects`, `get_project` | `query_tasks`, `get_tasks_detail` |
| **Standard Write** | `11` | Above + `create_project`, `update_project` | Above + `create_task`, `update_task`, `manage_subtasks`, `manage_task_relations`, `batch_update_tasks` |
| **Full Access** | `15` | Above + `delete_project`, `restore_project` | Above + `delete_task`, `restore_task` |

### Client Quick Setup

The Desktop MCP settings page generates one-click configs for major AI coding agents (toggleable between `127.0.0.1` and the detected LAN IPv4 address when LAN access is enabled):

- **Codex** (`~/.codex/config.toml`):
  ```toml
  [mcp_servers.dostack]
  url = "http://127.0.0.1:48321/mcp"
  http_headers = { "Authorization" = "Bearer YOUR_LOCAL_TOKEN" }
  ```

- **Claude Code**:
  ```bash
  claude mcp add --transport http --scope user dostack http://127.0.0.1:48321/mcp \
    --header "Authorization: Bearer YOUR_LOCAL_TOKEN"
  ```

- **Antigravity** (`~/.gemini/config/mcp_config.json`):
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

## Visual Design Tokens (`DoStackColors`)

| Semantic Token | Light Mode (Paper White) | Dark Mode (Carbon Ink) | Usage |
| :--- | :---: | :---: | :--- |
| `bgSidebar` | `#F5F5F4` | `#111113` | Left project sidebar |
| `bgCanvas` | `#FFFFFF` | `#161618` | Task list & detail editor |
| `bgHover` | `#EFEFED` | `#202024` | Hover & active row surface |
| `borderHairline` | `#E5E5E3` | `#26262A` | 1px pane dividers & borders |
| `textPrimary` | `#18181B` | `#ECECEE` | Task titles & Markdown body |
| `textSecondary` | `#71717A` | `#8E8E93` | Metadata, dates & monospace keys |
| `semanticBug` | `#C83232` | `#E56B6F` | Desaturated red for `[BUG]` |
| `semanticPr` | `#0F766E` | `#2DD4BF` | Desaturated teal for `[PR]` |

---

## Roadmap

- **v0.1**: `dostack_desktop` (Windows / macOS / Ubuntu) native shell + system tray + Embedded MCP (`Read-Only` 4 Tools + 5 Resources) + local backup export.
- **v0.1.5**: Self-hosted cloud sync (**MySQL 8 + PowerSync Service Open Edition**) + `dostack_mobile` (iOS / Android) release.
- **v0.2**: Full Embedded MCP write suite (`Standard Write` / `Full Access`, 15 Tools total) + Trash restore UI + optional Remote MCP.

---

## Documentation

- [Product & Technical Design Document (`dostack.md`)](./dostack.md)
- [High-Fidelity Design Assets (`design/README.md`)](./design/README.md)
