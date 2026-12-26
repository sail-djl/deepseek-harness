# Agent 预设（检测计划生成）

> pqi-testplan 分支专属 Agent 预设（**唯一预设，不允许新增**）。登记处：`../pqi-testplan/agent预设/`。
> 实际配置文件在 `packages/bundle/web-app/presets/`，本文只登记结构，不复制明文账密。

## 位置与文件

目录：`packages/bundle/web-app/presets/`

| 文件 | 预设 id / 名称 | order | 说明 |
| :-- | :-- | :-: | :-- |
| `pqi-testplan.patch.yml` | `pqi-testplan` / **检测计划生成** | 0 | 基于 0.3.0 上游 standard 全量声明；persona=检测计划生成助手，工作流 skill 与知识库工具后续接入；**本产品线唯一预设** |

`pqi-testplan.patch.yml` 是 `@deepseek-ai/dsh-agent-preset` 插件的 `insert` 行内 patch（0.3.0 格式）。

## 检测计划生成模式的差异（相对 standard 预设）

- 唯一 delta：`persona.prefix` 换为检测计划生成助手身份（约束字段直落 / 出处必带口径写入 persona），其余组件与 standard 完全一致（含 `skill-filesystem.customSkillDirs`、`tool-cordis`、`plan-mode`、`compaction`、`tool-subagent*`、`tool-ask-user`、`tool-todo`、`tool-web`、`tool-document` 等）
- **后续接入位**：
  - 工作流提示词 + 工具白名单 → skill（`skill-filesystem.customSkillDirs` 已就位，skill 包落 skill 目录即被 `tool-skill` 发现）
  - 知识工具（norm_query / clause_detail / rag_search）+ 计划域写工具（norm_bind / check_run / plan_finalize…）→ MCP server（dsh-mcp-client 驱动，注册进 profile/MCP 清单）
- `packages/bundle/sdk-preset/presets/pqi-testplan.patch.yml` 由 `pnpm run gen-sdk-preset-patches` 从 web-app 副本生成，改完 web-app 预设需重跑生成器（`verify-sdk-preset-patches` 校验一致）

## 唯一预设与「不允许新增」机制（2026-12-22 定案）

1. **其余内置预设已移除**：`standard` / `chat` / `ptc` / `code` / `minimal` / `cordis` 6 个 patch 文件从 web-app 与 sdk-preset 双副本删除，两侧 `package.json`（files + dsh.bundle.patch）同步注销
2. **新建入口自然消失**：设置页「让 Agent 帮我创建预设模式」`+` 按钮与插件页「让 Agent 创建插件」菜单项均以 `cordis` 预设存在为条件渲染，cordis 移除后两处入口自动消失；预设选择器仅剩 1 项，无创造模式可切入
3. **运行时硬闸门（封死旁路）**：`agent-preset-registry` 新增 `allowAdditionalPresets` 配置（`packages/preset/agent-preset-registry/src/{preset,index}.ts`），置 `false` 时 `register()` 拒绝一切非 `default` 预设声明——无论经插件页装 bundle、手改 profile patch、还是 Agent 写文件新增预设，运行时直接拒绝并报错（`Additional agent presets are disabled: …`）
4. **配套调整**：web-app / sdk-preset 两处 `cordis.patch.yml` 的 `agent-preset-registry.config` 改为 `default: pqi-testplan` + `allowAdditionalPresets: false`；`creation-recommendations` / `client-ui-creation-recommendations` 两行禁用（其硬编码 `agentPreset: 'cordis'`）

> ⚠️ 上游同步提醒：第 3 项是框架代码改动（`agent-preset-registry`），合并上游 0.3.x 时该文件可能冲突；改动面仅 2 处（Config 字段 + register 入口守卫），冲突时按此重放即可。

## 注册方式（web-app / sdk-preset package.json）

- `files` 与 `dsh.bundle.patch` 仅含 `presets/pqi-testplan.patch.yml`（其余 6 个已移除）；两侧一致，由 `gen-sdk-preset-patches` 同步

## packages/ 白名单登记

本预设新增/修改/删除触及 `packages/`，登记 dsh_sec 白名单（2026-12-22）：

| 文件路径 | 修改理由 |
| :-- | :-- |
| `packages/bundle/web-app/presets/pqi-testplan.patch.yml` | 新增检测计划生成 agent 预设（0.3.0 standard 基线，唯一预设） |
| `packages/bundle/web-app/presets/{standard,chat,ptc,code,minimal,cordis}.patch.yml` | 移除其余 6 个内置预设（注销 + 删除） |
| `packages/bundle/web-app/package.json` | preset 注册收敛为仅 pqi-testplan（files + dsh.bundle.patch） |
| `packages/bundle/sdk-preset/presets/pqi-testplan.patch.yml` | sdk-preset 副本（gen-sdk-preset-patches 同步） |
| `packages/bundle/sdk-preset/package.json` | sdk-preset 注册（同步） |
| `packages/bundle/web-app/cordis.patch.yml` | registry default→pqi-testplan + allowAdditionalPresets: false；禁用 creation-recommendations 两行 |
| `packages/bundle/sdk-preset/cordis.patch.yml` | 同上 registry 配置 |
| `packages/preset/agent-preset-registry/src/index.ts` | register() 增加 allowAdditionalPresets 硬闸门 |
| `packages/preset/agent-preset-registry/src/preset.ts` | Config 增加 allowAdditionalPresets 字段 |
