# AGENTS.md

agent-dev-template：AI 辅助研发协作体系的源仓库与模板，交付规则、知识、任务、Skills 与 Scripts；按任务触发、按需组合能力。说明见 [README](README.md)，体系结构见 [docs/architecture.md](docs/architecture.md)。

- 维护文档遵循 [docs/AGENTS.md](docs/AGENTS.md)。
- `dev-inputs/` 保存外部原始材料，`dev-tasks/` 保存本次目标、范围、进展与交付，Agent Note 保存长期决策理由；用链接关联，不建 Issue 系统。
- 机器契约是封闭集合，见 [governance-paths.ts](scripts/governance-paths.ts)：其中的目录名与 `status` 用英文；集合外的名称与正文用中文。

## 任务与授权

- 调查、研究、讨论默认只读。
- 实施任务在明确范围内自主完成必要修改；用户明确要求的跨模块契约变更直接实施并做影响分析。
- 实施中发现必须改变用户未要求的契约、目标或重要约束时，暂停并说明原因、影响和方案。
- 按实际变更触发文档、Note 和专项规则；具体对应关系见下方触发表。
- 按变更范围选择检查；交付说明实际变更、验证、风险和状态；交付不等于发布。

## 研发活动触发

| 改动或活动 | 同一次变更中必须完成 |
|---|---|
| 新建、推进、交付或归档研发任务 | 按 [任务管理](.agents/skills/task-management/SKILL.md) 维护任务文件；状态变化移动目录并运行 `pnpm run verify-tasks` |
| 初始化或接管项目 | 按 [project-onboarding](.agents/skills/project-onboarding/SKILL.md) 自主调查、合并模板文件并处理旧入口；重要架构边界与有争议的权威归属由维护者确认。 |
| 修改 `scripts/` 中的门禁、共享工具或清单 | 更新 [文档门禁](docs/subsystems/documentation-gates.md)；必要时同步 [scripts 模块](scripts/README.md)；修改门禁逻辑时增加或调整失败路径用例 |
| 修改 Agent Note 规则、目录或校验脚本 | 更新 [Agent Note 规则](.agents/notes/README.md)；机制说明变化时同步 [体系架构](docs/architecture.md)，运行 `pnpm run test:notes` |
| 新增或修改 `docs/` 层级、文档 kind 或写作规则 | 更新 [文档标准](docs/AGENTS.md) 与字数预算清单；层级或组成变化时同步 [体系架构](docs/architecture.md) |
| 产生长期有效的设计取舍 | 新建或更新 Agent Note；被取代的记录按规则归档或合并 |
| 修复隐蔽、系统性或重复发现成本高的缺陷 | 更新 [复盘](docs/postmortem/README.md) 与对应 [防御性模式](docs/defensive-patterns/README.md) |
| 形成已验证、会重复执行的操作步骤 | 写入 [cookbook](docs/cookbook/README.md)，并从触发它的文档链接 |
| 同一正确或错误写法在评审中反复出现 | 提炼为 [核心准则](docs/core-guidelines/README.md) 或防御性模式 |
| 新增或变更持久化数据结构 | 按 [持久化记录](docs/persistence-changes/README.md) 新建记录 |

## 命令

| 用途 | 命令 |
|---|---|
| 安装依赖 | `pnpm install` |
| 变更范围 | `pnpm run change-scope --base <ref>` |
| 文档门禁 | `pnpm run test:docs` |
| 门禁失败路径测试 | `pnpm run test:gates` |
| 工具测试 | `pnpm run test:tools` |
| 任务门禁 | `pnpm run verify-tasks` |
| Agent Note 门禁 | `pnpm run test:notes` |
| 变更影响清单 | `pnpm run verify-change-docs` |
| 文档字数用量 | `pnpm run verify-doc-budgets --list` |

## 审查与验证

- 评审变更使用 [code-review](.agents/skills/code-review/SKILL.md)：先建立范围和依据，再用证据报告 blocker/suggestion；不把清单当通过条件。
- 提交或推送前使用 [pre-push-checks](.agents/skills/pre-push-checks/SKILL.md)：按变更范围选择最小检查，不默认全量；失败停止，不重复已通过的检查。CI 在 push/PR 上运行同一组检查。
- 用 `pnpm run verify-change-docs` 逐项核对文档影响；本地默认提示，CI 的 `--strict` 只执行已建立的 `require` 规则（当前无）。不把未执行或未通过的检查报告为通过。
- 交付说明列出实际执行的命令和结果；未覆盖或未验证的事项必须明确说明。
