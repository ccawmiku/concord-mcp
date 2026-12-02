# Concord MCP

English · [简体中文](./README.zh-CN.md) · [繁體中文](./README.zh-TW.md) ·
[日本語](./README.ja.md) · [한국어](./README.ko.md) · [Español](./README.es.md) ·
[Português](./README.pt-BR.md) · [Français](./README.fr.md) ·
[Deutsch](./README.de.md) · [Русский](./README.ru.md)

Concord coordinates coding agents working in the same repository. Agents can claim tasks,
check for overlapping edits, exchange messages, and record decisions and handoffs through
the CLI and MCP server.

This fork of [Get-Concord-AI/concord-mcp](https://github.com/Get-Concord-AI/concord-mcp)
adds opt-in skills for Antigravity and Codex. Each skill can call the Concord CLI and
MCP server when the user enables it in a conversation, using the scripts in its own
directory. Install or remove the two skills independently. [Skill setup](./skills/README.md)

## Quick start

Use Node.js 22.12 or later. The upstream npm package supplies the `concord` CLI and
`concord-mcp` MCP server. Install it, then choose the fork's on-demand skills above
or run the standard setup in the repository you want to coordinate.

```sh
npm install -g @concord-ai/concord-mcp
cd /path/to/your/repository
concord setup
```

Standard setup can write repository instructions, register MCP clients, and install adapters.
Restart the clients you configured and use `concord doctor` to inspect the setup.

- [Codex integration](./docs/codex.md)
- [Antigravity integration](./docs/antigravity.md)
- [Claude Code integration](./docs/claude-code.md)
- [Other MCP clients](./docs/other-mcp-clients.md)

Upstream also publishes a [standalone installer](https://getconcord.ai/install.sh)
for macOS and Linux. An upstream npm or standalone release supplies the runtime.
Install the opt-in skills from this fork's checkout.

## The tools

| Tool            | Use                                                            |
| --------------- | -------------------------------------------------------------- |
| `start_work`    | Claim a task and check overlap against file claims.            |
| `inspect_work`  | Read workspace state, task history, and the caller's messages. |
| `update_work`   | Record progress and decisions or send a prompt or reply.       |
| `transfer_work` | Handoff, reassign, or release a task.                          |
| `finish_work`   | Close a task with changed files and verification evidence.     |

Live delivery depends on the configured adapter and the receiving session's state.
Use inbox commands when working through the CLI. [Message states and receipts](./docs/messaging-v2.md)

## Storage and configuration

The TypeScript application exposes an MCP server over stdio, a CLI, and adapters
for agent hosts. It uses SQLite through `better-sqlite3`. A repository store lives in
`.concord/concord.db`. Linked Git worktrees resolve to the primary checkout's store.
Global mode uses `~/.concord/global.db` for workspaces without repository setup.
User settings live in `~/.concord/config.json`. `CONCORD_REPO_ROOT` can explicitly select
the repository for a server process.

Optional Concord Cloud uses a separate sign-in and link. The program also sends
product and coordination telemetry by default. Set `CONCORD_TELEMETRY_DISABLED=1`
or `DO_NOT_TRACK=1` to disable telemetry. The upstream privacy description lists the
collected metadata and retention behavior. [Upstream privacy details](https://github.com/Get-Concord-AI/concord-mcp/blob/main/README.md#privacy--telemetry)

## Development

Use the pnpm version pinned in `package.json`. From the checkout:

```sh
pnpm install --frozen-lockfile
pnpm lint
pnpm format:check
pnpm typecheck
pnpm test
pnpm build
pnpm e2e
```

The build writes the CLI and server to `dist/`. The end-to-end suite packs the npm
package and installs it in an isolated prefix. [End-to-end harnesses](./test/e2e/README.md)

Check the [changelog](./CHANGELOG.md) before upgrading. Preserve the repository
and global databases when moving installations. See the
[messaging migration notes](./docs/messaging-v2.md#schema-changes-migration-015)
for a schema change example. [Contributing](./CONTRIBUTING.md)

## License

[MIT](./LICENSE). See the [upstream repository](https://github.com/Get-Concord-AI/concord-mcp)
for original releases and contribution history.
