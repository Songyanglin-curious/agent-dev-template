# AGENTS.md

agent-dev-template 提供研发协作体系及模板，按需选用。见 [README](README.md) 和[架构](docs/architecture.md)。

- 维护文档遵循 [docs/AGENTS.md](docs/AGENTS.md)。
- `dev-inputs/` 存外部原文，`dev-tasks/` 记目标、范围、进展与交付，Agent Note 记长期理由。用链接关联，不建 Issue 系统。
- 辅助研发协作体系应该约束 Agent 如何开展研发工作，同时尊重被开发项目自身的工程规范。
- 技术栈、源码目录或文档归属变化时，Agent 按需调整并验证扫描范围与文档提醒。
- 协作资料的主题目录、描述性文件名及正文默认中文。[机器契约](scripts/governance-paths.ts)内的目录名与 `status` 用英文。
- 工程目录、源码文件、标识符和配置项命名依次遵循项目规范、技术栈惯例，默认英文。

## 任务与授权

- 调查、研究、讨论默认只读。
- 授权内自主实施。按要求跨模块改契约并分析影响。
- 超出授权改变目标、契约或重要约束，说明原因、影响与方案，暂停确认。
- 按需选规则。交付不等于发布。

## 研发活动触发

| 改动或活动 | 同一次变更中必须完成 |
|---|---|
| 新能力、跨模块变更或体验反馈 | 先用[设计评审](.agents/skills/design-review/SKILL.md)核对专业要求与反例。 |
| 维护研发任务 | 按 [任务管理](.agents/skills/task-management/SKILL.md) 维护原件，变更状态时移动并运行 `pnpm run verify-tasks` |
| 初始化、接管或接入模板 | 按 [project-onboarding](.agents/skills/project-onboarding/SKILL.md) 调查、合并模板、处理旧入口。重要架构边界与有争议的权威归属由维护者确认。 |
| 改门禁、共享工具或清单 | 同步[文档门禁](docs/subsystems/documentation-gates.md)与受影响的[工具说明](scripts/README.md)，逻辑变更补失败用例 |
| 修改 Agent Note 规则、目录或校验脚本 | 更新 [Agent Note 规则](.agents/notes/README.md)；机制说明变化时同步 [体系架构](docs/architecture.md)，运行 `pnpm run test:notes` |
| 新增或修改 `docs/` 层级、文档 kind 或写作规则 | 更新 [文档标准](docs/AGENTS.md) 与字数预算清单；层级或组成变化时同步 [体系架构](docs/architecture.md) |
| 产生长期有效的设计取舍 | 新建或更新 Agent Note；被取代的记录按规则归档或合并 |
| 隐蔽、系统性或重查成本高的缺陷 | 修复时更新[复盘](docs/postmortem/README.md)及[防御性模式](docs/defensive-patterns/README.md) |
| 形成已验证、会重复执行的操作步骤 | 写入 [cookbook](docs/cookbook/README.md)，并从触发它的文档链接 |
| 评审反复发现同类写法 | 提炼为[核心准则](docs/core-guidelines/README.md)或防御性模式 |
| 新增或变更持久化数据结构 | 按 [持久化记录](docs/persistence-changes/README.md) 新建记录 |

## 命令

| 用途 | 命令 |
|---|---|
| 安装依赖 | `pnpm install` |
| 变更范围、专业核对 | `pnpm run change-scope --base <ref>`、`pnpm run quality-scope --base <ref>` |
| 文档门禁 | `pnpm run test:docs` |
| 门禁失败路径测试 | `pnpm run test:gates` |
| 工具测试 | `pnpm run test:tools` |
| 任务门禁 | `pnpm run verify-tasks` |
| Agent Note 门禁 | `pnpm run test:notes` |
| 变更影响清单 | `pnpm run verify-change-docs` |
| 文档字数用量 | `pnpm run verify-doc-budgets --list` |

## 审查与验证

- 评审用 [code-review](.agents/skills/code-review/SKILL.md)，按范围和证据报告 blocker/suggestion，清单不代表通过。
- 提交或推送前用 [pre-push-checks](.agents/skills/pre-push-checks/SKILL.md) 按变更选最小检查，失败即停，已通过的不重跑。CI 在 push/PR 上运行同组检查。
- `pnpm run verify-change-docs` 核对影响，CI 的 `--strict` 只执行 `require` 规则（当前无）。
- 交代变更、命令、风险及验证结果，区分通过、失败与未运行。
