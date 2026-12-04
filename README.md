# engskill

Language/domain-agnostic engineering skills for AI agents.

`engskill` packages 14 composable skills (51 files): a router (`eng`) plus 13 disciplines covering principles, architecture, contracts, data, concurrency, reliability, observability, config, refactoring, dependencies, testing, security, and delivery.

## Install

```bash
npx skills@latest add beatwind/engskill
```

Or clone this repository and copy `skills/eng*` into your agent's skills directory.

## Usage

- Load `eng` first; it routes to the right discipline based on the problem.
- Load at most 3 sub-skills at a time: one primary, plus adjacent disciplines when needed.
- Each skill has a `SKILL.md` (principles, workflow, checklist, traps) and optional `references/` for deeper detail.

Example prompts:

- "Use eng-concurrency to review this refresh-token implementation."
- "Use eng-testing to check whether these tests actually constrain the fix."
- "Use eng-delivery to plan a safe upgrade with rollback."

## Skills

| Skill | Focus |
|---|---|
| [`eng`](./skills/eng/SKILL.md) | 通用工程学科技能入口（自动路由） |
| [`eng-architecture`](./skills/eng-architecture/SKILL.md) | 架构与模块化：分层与依赖方向单向、模块边界、抽象判据、循环依赖发现与拆解、扩展点设计、装饰器/包装链能力转发、跨实现不变量、门面/多继承拆分兼容、单体/模块/服务取舍、架构决策记录（ADR） |
| [`eng-concurrency`](./skills/eng-concurrency/SKILL.md) | 并发、资源与性能：竞态与锁序、TOCTOU、资源预算/背压、异步/任务取消、自适应并发、UI 线程亲和、进程池故障隔离、分阶段计时、性能方法论 |
| [`eng-config`](./skills/eng-config/SKILL.md) | 管理任意项目的配置与特性开关：配置单一权威来源、默认值、环境差异、语义校验、生效配置、随包副本、密钥、开关生命周期 |
| [`eng-data`](./skills/eng-data/SKILL.md) | 数据与状态工程：模型/schema 设计、序列化兼容、迁移完成度、约束生命周期、编号与单元身份、状态机、一致性、缓存、数据安全 |
| [`eng-delivery`](./skills/eng-delivery/SKILL.md) | 交付与发布学科：可复现构建、产物-源一致性、产物清单、冒烟后复原、灰度回滚、变更记录 |
| [`eng-deps`](./skills/eng-deps/SKILL.md) | 管理任意项目的依赖与版本/供应链：选型、锁定、升级、互斥变体、可选 extras、内部包、供应链安全、弃用 |
| [`eng-design`](./skills/eng-design/SKILL.md) | 接口与契约设计（不限 HTTP）：函数/模块/协议/RPC/事件/CLI/库 的接口设计通则——命名与意图、最小接口、幂等、错误模型、作业状态契约、返回/信封约定、版本与兼容、契约文档、多消费者不变量、代理/网关状态码映射、CLI 与库 API 稳定性 |
| [`eng-observability`](./skills/eng-observability/SKILL.md) | 为任意项目建立可观测性：结构化日志、指标、追踪、健康检查、分阶段计时、空结果告警、排障入口 |
| [`eng-principles`](./skills/eng-principles/SKILL.md) | 跨学科工程原则总纲：单一权威来源、派生同步、验证可信、完成状态分档、空集不回退、显式优于隐式、失败要响亮、资源配对、边界单向、最小改动、先量后改、瞬时故障宽限、可逆优先、命名一致、决策留痕、删除测试、负结果回退 |
| [`eng-refactor`](./skills/eng-refactor/SKILL.md) | 安全重构与遗留代码迁移：测试护栏、最小 diff、等价验证、模块拆分兼容、抽象判据、绞杀者模式 |
| [`eng-reliability`](./skills/eng-reliability/SKILL.md) | 可靠性与容错：超时/取消、重试（指数退避+抖动）、幂等键/去重表、作业级续跑、worker 故障隔离、降级/熔断、瞬时故障宽限、看门狗、备份恢复演练 |
| [`eng-security`](./skills/eng-security/SKILL.md) | 安全工程学科：威胁建模、安全编码、表格公式注入防护、安全测试、事件响应 |
| [`eng-testing`](./skills/eng-testing/SKILL.md) | 测试与验证学科：设计有约束力的测试、做可信的验证、回归红绿证据、覆盖率幻觉、基线有效性、测试隔离 |

## Layout

```text
skills/
  eng/SKILL.md
  eng-architecture/
    SKILL.md
    references/*.md
  eng-concurrency/
    ...
```

## Privacy

The published content is intentionally generic: it contains no project names, local paths, credentials, hostnames, endpoints, or version-specific identifiers. Examples use neutral placeholders and domain-agnostic mechanisms.

## License

MIT. See [LICENSE](./LICENSE).
