# Plugin Manifest Schema Notes (CodeBuddy)

This document captures CodeBuddy-specific constraints and behavior of the plugin manifest (`plugin.json`).

## Differences from Claude Code

CodeBuddy's plugin manifest is **more permissive** than Claude Code's. Fields that caused validation errors in Claude Code are valid here.

## Field Rules (CodeBuddy)

### `name` (MANDATORY)
The only required field. Must be kebab-case. Example: `"name": "codebuddy-investigation"`

### `version` (RECOMMENDED)
Semantic version string. Used by CodeBuddy to determine if a plugin needs updating. Example: `"version": "1.0.0"`

### `agents` (SUPPORTED — unlike Claude Code)
CodeBuddy explicitly supports the `agents` field. Agents under `agents/` are also discovered by convention, but the field can be used to specify custom paths.
```json
"agents": ["./agents/"]
```

### `hooks` (SUPPORTED — unlike Claude Code)
CodeBuddy explicitly supports the `hooks` field pointing to a hooks.json file.
```json
"hooks": "./hooks/hooks.json"
```
Note: `hooks/hooks.json` is also auto-loaded by convention if the field is omitted.

### `skills`
Must be an array, not a string.
```json
"skills": ["./skills/"]
```

### `commands`
Must be an array, not a string.
```json
"commands": ["./commands/"]
```

### `mcpServers`
Keep as empty object `{}` to prevent auto-loading root MCP definitions unless you intentionally bundle MCP servers.

## Environment Variables

| Variable | Description |
|----------|-------------|
| `${CODEBUDDY_PLUGIN_ROOT}` | Absolute path to plugin installation directory |
| `${CODEBUDDY_PLUGIN_DATA}` | Persistent data directory (survives plugin updates) |
| `${CLAUDE_PLUGIN_ROOT}` | Supported as alias for `${CODEBUDDY_PLUGIN_ROOT}` |
| `${CLAUDE_PLUGIN_DATA}` | Supported as alias for `${CODEBUDDY_PLUGIN_DATA}` |

## Manifest Directory

CodeBuddy uses `.codebuddy-plugin/` as the primary manifest directory.
`.claude-plugin/` and `.workbuddy-plugin/` are also supported for compatibility.
**Do not have both `.codebuddy-plugin/` and `.claude-plugin/` present** — this causes a "conflicting manifests" error.
