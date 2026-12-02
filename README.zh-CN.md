# Concord MCP

[English](./README.md) · 简体中文 · [繁體中文](./README.zh-TW.md) ·
[日本語](./README.ja.md) · [한국어](./README.ko.md) · [Español](./README.es.md) ·
[Português](./README.pt-BR.md) · [Français](./README.fr.md) ·
[Deutsch](./README.de.md) · [Русский](./README.ru.md)

Concord 用于协调在同一仓库中工作的编程 Agent。Agent 可以领取任务、检查文件认领冲突、
收发消息，并通过 CLI 或 MCP 服务记录决策和交接信息。

本 Fork 基于 [Get-Concord-AI/concord-mcp](https://github.com/Get-Concord-AI/concord-mcp)，
为 Antigravity 和 Codex 增加了按需启用的技能。用户在会话中启用后，技能通过各自目录内的脚本
调用 Concord CLI 和 MCP 服务。两个技能可以独立安装与移除。 [技能安装说明](./skills/README.md)

## 快速开始

需要 Node.js 22.12 或更新版本。上游 npm 包提供 `concord` 命令和 `concord-mcp` 服务。
安装后可选择上文的按需技能，或在需要协作的仓库中运行标准设置。

```sh
npm install -g @concord-ai/concord-mcp
cd /path/to/your/repository
concord setup
```

标准设置可以写入仓库说明、注册 MCP 客户端并安装适配器。重启已配置的客户端后，
可运行 `concord doctor` 检查配置。

- [Codex 接入](./docs/codex.md)
- [Antigravity 接入](./docs/antigravity.md)
- [Claude Code 接入](./docs/claude-code.md)
- [其他 MCP 客户端](./docs/other-mcp-clients.md)

上游为 macOS 和 Linux 提供[独立安装器](https://getconcord.ai/install.sh)。
npm 包和独立安装器提供运行时。按需技能从本 Fork 的检出目录安装。

## 工具

| 工具            | 用途                                         |
| --------------- | -------------------------------------------- |
| `start_work`    | 领取任务并检查文件认领冲突。                 |
| `inspect_work`  | 读取工作区状态、任务历史和调用者可见的消息。 |
| `update_work`   | 记录进展、决策，或发消息及回复。             |
| `transfer_work` | 交接、改派或释放任务。                       |
| `finish_work`   | 提交变更文件和验证结果并完成任务。           |

消息能否实时送达取决于适配器及接收端会话状态。使用 CLI 时可通过收件箱命令读取消息。
[消息状态和回执](./docs/messaging-v2.md)

## 数据与配置

TypeScript 实现提供 stdio MCP 服务、CLI 和客户端适配器。SQLite 数据库通过
`better-sqlite3` 访问。仓库数据位于 `.concord/concord.db`，关联的 Git worktree 使用
主工作树的数据。全局模式为未设置的工作区使用 `~/.concord/global.db`，用户配置位于
`~/.concord/config.json`。可用 `CONCORD_REPO_ROOT` 为服务进程指定仓库。

可选的 Concord Cloud 有独立登录和关联流程。程序默认另行发送产品与协作遥测。
设置 `CONCORD_TELEMETRY_DISABLED=1` 或 `DO_NOT_TRACK=1` 可关闭遥测。
[上游隐私与保留说明](https://github.com/Get-Concord-AI/concord-mcp/blob/main/README.md#privacy--telemetry)

## 开发

使用 `package.json` 指定的 pnpm 版本，在仓库根目录运行以下命令。

```sh
pnpm install --frozen-lockfile
pnpm lint
pnpm format:check
pnpm typecheck
pnpm test
pnpm build
pnpm e2e
```

构建将 CLI 和 MCP 服务写入 `dist/`。端到端测试将 npm 包打包后安装到独立目录。
[端到端测试环境](./test/e2e/README.md)

升级前查看[变更记录](./CHANGELOG.md)。迁移安装时保留仓库数据库和全局数据库。
[消息数据库迁移示例](./docs/messaging-v2.md#schema-changes-migration-015) · [贡献指南](./CONTRIBUTING.md)

## 许可证

[MIT](./LICENSE)。原始发行版和贡献记录见[上游仓库](https://github.com/Get-Concord-AI/concord-mcp)。
