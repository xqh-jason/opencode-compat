# opencode-compat

Compatibility layers that replay Claude Code plugin semantics on OpenCode's native event model.

Unofficial. Not affiliated with Anthropic or the OpenCode team.

## Layers

| Layer | Package | Status |
|---|---|---|
| Ralph loop | [`opencode-compat-ralph`](https://github.com/xqh-jason/opencode-compat-ralph) | Available |
| Hooks bridge | `opencode-compat-hooks` | Planned |
| Skills | `opencode-compat-skills` | Planned |
| Commands | `opencode-compat-commands` | Planned |
| Agents | `opencode-compat-agents` | Planned |
| MCP config | `opencode-compat-mcp` | Planned |

## What this is not

- Not a plugin bridge for OpenCode forks.
- Not a format converter. Use `acplugin` or `oh-my-opencode` for format migration.
- Not another Ralph script. Every layer here ships a documented, tested mapping of Claude hook semantics onto OpenCode events, including the host differences found by running against a real OpenCode release.

## Naming

`opencode-compat-<target>`, where `<target>` is the original name of the thing being adapted.

## Status

`opencode-compat-ralph` is available from source: clone <https://github.com/xqh-jason/opencode-compat-ralph>,
copy `src/plugin.ts` into `.opencode/plugins/ralph.ts`, and copy `src/lib/` beside it as `lib/`
(the loader reads top-level files only). No npm package is published yet.
See its README for the measured host contract and install limits. The remaining layers are planned.
