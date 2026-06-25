# CodeBuddy Migration Notes

本文档说明 `codebuddy-investigation` 插件相对于原版 `cc-investigation`（Claude Code）的适配变更。

## 兼容性分析

CodeBuddy 与 Claude Code 插件系统高度兼容（参见官方文档 IX. Compatibility with Claude Code）。大多数组件无需改动即可迁移。

## 变更清单

### 1. 元数据目录（必改）

| 原版 | 新版 | 说明 |
|------|------|------|
| `.claude-plugin/plugin.json` | `.codebuddy-plugin/plugin.json` | CodeBuddy 优先识别 `.codebuddy-plugin/`；`.claude-plugin/` 也支持但两者不能共存 |

### 2. 插件清单字段扩展

CodeBuddy `plugin.json` 新增了 Claude Code 不支持的字段：

```json
{
  "agents": ["./agents/"],      // Claude Code 中不支持（会报错）；CodeBuddy 正式支持
  "hooks": "./hooks/hooks.json" // Claude Code 中不支持；CodeBuddy 正式支持
}
```

### 3. 环境变量（向下兼容）

| 原版 | 新版 | 说明 |
|------|------|------|
| `${CLAUDE_PLUGIN_ROOT}` | `${CODEBUDDY_PLUGIN_ROOT}` | CodeBuddy 同时支持两个变量名 |
| `${CLAUDE_PLUGIN_DATA}` | `${CODEBUDDY_PLUGIN_DATA}` | CodeBuddy 同时支持两个变量名 |

`scripts/run-hook.mjs` 已更新为优先使用 `CODEBUDDY_PLUGIN_ROOT`，并保留 `CLAUDE_PLUGIN_ROOT` 作为回退：
```js
const pluginRoot = process.env.CODEBUDDY_PLUGIN_ROOT || process.env.CLAUDE_PLUGIN_ROOT || process.cwd();
```

### 4. 用户配置路径

| 原版 | 新版 |
|------|------|
| `~/.claude/plugins/config/cc-investigation/` | `~/.codebuddy/plugins/config/codebuddy-investigation/` |

**影响文件**：
- `config-templates/config-loader.md`
- `config-templates/team-profile.md`
- `config-templates/evidence-policy.md`
- `commands/cold-start-interview.md`
- `skills/cold-start-interview/SKILL.md`
- `skills/case-management/SKILL.md`（及其他所有包含配置前置检查的 skill）

### 5. 项目级指导文件名

| 原版 | 新版 | 说明 |
|------|------|------|
| `CLAUDE.md`（项目根目录） | `CODEBUDDY.md` | CodeBuddy 读取 `CODEBUDDY.md` 作为项目级 AI 指导 |
| `project-templates/default/CLAUDE.md` | `project-templates/default/CODEBUDDY.md` | 分发到调查员项目的用户指南模板 |

`commands/investigate.md` 中的冷启动逻辑已更新：
- 检查项目根目录是否存在 `CODEBUDDY.md`
- 若不存在，从 `project-templates/default/CODEBUDDY.md` 复制

### 6. 插件名称

| 原版 | 新版 |
|------|------|
| `cc-investigation` | `codebuddy-investigation` |

**影响范围**：
- `plugin.json` 的 `name` 字段
- 命令前缀：`/cc-investigation:cold-start-interview` → `/codebuddy-investigation:cold-start-interview`
- Skill 内的命令引用
- config 路径中的目录名

### 7. 目标平台标识

| 原版 | 新版 |
|------|------|
| `"targets": ["claude", "claude-project", "cursor"]` | `"targets": ["codebuddy", "codebuddy-project", "cursor"]` |

### 8. 无需改动的部分

以下组件结构与 Claude Code 完全兼容，**无需任何改动**：

- `commands/*.md` — 命令文件格式相同
- `agents/*.md` — 代理 frontmatter（`name`、`tools`、`description`）格式相同
- `skills/*/SKILL.md` — 技能文件格式相同
- `hooks/hooks.json` — Hook 事件名和格式相同（仅路径变量名不同）
- `rules/*.md` — 规则文件格式相同
- `schemas/*.json` — Schema 定义不变
- `project-templates/default/.mcp.json` — MCP 配置格式相同
- `scripts/` — 脚本逻辑不变，仅环境变量优先级调整

## 安装方式

```bash
# 添加市场源
codebuddy plugin marketplace add https://github.com/sxd007/cc-investigation

# 安装插件
codebuddy plugin install codebuddy-investigation

# 或通过目录直接使用（开发测试）
codebuddy --plugin-dir /path/to/codebuddy-investigation
```

## 初次使用

```bash
# 运行冷启动配置向导
/codebuddy-investigation:cold-start-interview

# 创建第一个案件
/investigate new
```
