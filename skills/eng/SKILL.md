---
name: eng
description: 通用工程学科技能入口（自动路由）。当你关心"如何把某件事做对"——工程原则、架构与模块化、接口契约、数据与状态、并发与性能、可靠性容错、可观测性、配置与开关、重构、依赖管理、测试验证、安全、交付发布——先调用本技能，AI 会判断学科并加载对应 eng-* 子技能。触发词：工程原则、架构、模块化、接口/契约、数据/状态、并发/性能、凭据轮换、缓存校验、断点续传、可靠性/重试/幂等、可观测/日志/指标、配置/开关、三态更新、重构、依赖/版本、测试/验证、测试替身、共享向量、安全、撤销/CSP、交付/发布、部署就绪、覆盖率幻觉、黄金集为空、批处理续跑、随包配置、产物与源不一致、UI 线程亲和、表格公式注入。
---

# eng：通用工程学科技能入口（路由器）

> 只需记住 `eng`。它按**工程学科**判断该用哪套方法论，加载对应 `eng-*` 子技能后再动手。
> 与 `dev` 的区别：`dev` 按"任务"分派（写代码/加接口/排查 bug/发版），`eng` 按"学科/原则"分派（如何把这件事做对）。两者可互相引用。

## 何时使用

- 你要的是**方法论/纪律/原则**，而不是"某类任务怎么走流程"。
- 任务跨多个学科（如"提升下载可靠性并加监控"）。
- 不确定某个工程问题该从哪个角度下手。
- 不适用：纯任务编排（用 `dev`）、纯资料检索、与工程无关的问答。

## 使用方法（AI 必读）

1. 读问题 → 用下方路由表判定 **学科**（1–3 个）。
2. 用 `skill` 工具加载选中的 `eng-*`，**加载后再动手**；禁止不加载就凭记忆执行。
3. 无法判断 → 先加载 `eng-principles`（总纲）。
4. 一次不超过 3 个；先主后辅。
5. 需要"某类任务怎么做"时，转 `dev`（如 `dev-bugfix`/`dev-acceptance`）。

## 学科路由表

| 工程问题信号 | 学科 | 常配 |
|---|---|---|
| 定原则 / 不知道从哪下手 / 怎么权衡 | `eng-principles` | 按问题补 |
| 分层 / 模块边界 / 依赖方向 / 循环依赖 / 扩展点 / ADR / 派生状态对账 / 跨实现漂移 | `eng-architecture` | `eng-design` |
| 接口 / 函数 / 模块 / 协议 / RPC / 事件 / CLI / 库 API / 错误模型 / 兼容 / 契约 / 流式 / 长耗时动作 | `eng-design` | `eng-data` |
| 数据模型 / schema / 迁移 / 状态机 / 一致性 / 缓存校验值 / 断点续传 / 范围读 / 序列化 | `eng-data` | `eng-design` |
| 并发 / 锁 / 竞态 / 死锁 / 一次性凭据刷新 / 资源 / 内存预算 / 背压 / 性能 / 自适应并发 | `eng-concurrency` | `eng-observability` |
| 超时 / 重试 / 退避 / 幂等 / 凭据失效分类 / 降级 / 熔断 / 容错 / 恢复 / 看门狗 | `eng-reliability` | `eng-concurrency` |
| 日志 / 指标 / 追踪 / 健康检查 / 告警 / 排障入口 / 脱敏 | `eng-observability` | `eng-reliability` |
| 配置 / 默认值 / 环境差异 / 密钥 / 三态更新 / 特性开关 / 开关爆炸 | `eng-config` | `eng-observability` |
| 重构 / 遗留代码 / 抽象 / 大函数拆分 / 闭包抽取 / 渐进迁移 | `eng-refactor` | `eng-architecture`/`eng-testing` |
| 依赖选型 / 锁定 / 升级 / 弃用 / 供应链安全 / 资源上限 / 版本号 | `eng-deps` | `eng-security` |
| 测试 / 单测 / 变异验证 / 测试替身 / 共享向量 / 契约/集成/端到端 / CI 门禁 / 验证可信吗 | `eng-testing` | `eng-design` |
| 安全 / 威胁建模 / 注入 / 越权 / IDOR / 撤销 / 代理头 / CSP / 凭据 / 审计 / 事件响应 | `eng-security` | `eng-design`/`eng-data` |
| 构建 / 产物 / 版本 / 发布 / 灰度 / 回滚 / 部署就绪 / 升级钩子 / 变更记录 | `eng-delivery` | `eng-testing` |
| 覆盖率很高但现场仍错 / 黄金集为空 / 回归是否真守住 | `eng-testing` | `eng-principles` |
| 批处理 / 批量导入 / 断点续跑 / partial / interrupted / 批次卡住 | `eng-reliability` | `eng-data` |
| 桌面/单机 / 打包后配置或模型不对 / 产物与源不一致 | `eng-delivery` | `eng-config` |
| 多继承 / 门面拆分 / 公开导入路径 / MRO / 兼容导出 | `eng-architecture` | `eng-refactor` |
| 导出 CSV/Excel / 公式注入 / 不可信文件解析 | `eng-security` | `eng-data` |
| 管线每段耗时 / 成功但结果为空 / 基线无效 | `eng-observability` | `eng-concurrency` |

## 常见工程情境配方

| 情境 | 加载顺序 |
|---|---|
| 设计一个新模块/子系统 | `eng-principles` → `eng-architecture` → `eng-design` →（`eng-data` 按需）→ `eng-testing` |
| 提升可靠性/容错 | `eng-reliability` → `eng-concurrency` → `eng-observability` |
| 排查性能问题 | `eng-concurrency`（性能章）→ `eng-observability` →（`eng-data` 缓存） |
| 引入/升级第三方依赖 | `eng-deps` → `eng-security` → `eng-delivery` |
| 重构遗留代码 | `eng-refactor` → `eng-architecture` → `eng-testing` |
| 加配置/特性开关 | `eng-config` → `eng-observability` |
| 建立可观测性 | `eng-observability` → `eng-reliability` |
| 安全加固/审查 | `eng-security` → `eng-design`/`eng-data` → `eng-testing` |
| 交付与发布 | `eng-delivery` → `eng-testing` → `eng-observability` |
| 定接口/数据契约 | `eng-design` → `eng-data` →（`eng-testing` 契约测试） |
| 凭据/会话生命周期 | `eng-concurrency` → `eng-reliability` → `eng-security` |
| 断点续传/范围读 | `eng-data` → `eng-reliability` → `eng-testing` |
| 发布/升级验证 | `eng-delivery` → `eng-security` → `eng-testing` |
| 收紧 CSP/内联脚本 | `eng-security` → `eng-delivery` → `eng-testing` |
| 批量导入/批处理/续跑 | `eng-data` → `eng-reliability` → `eng-concurrency` → `eng-observability` |
| 桌面/单机整包交付 | `eng-delivery` → `eng-config` → `eng-deps` → `eng-testing` |
| 覆盖率高但交付前集中出缺陷 | `eng-testing` → `eng-principles` → `eng-observability` |
| 拆分大文件/门面/多继承 | `eng-refactor` → `eng-architecture` → `eng-testing` |
| 迁移只建表未接线 | `eng-data` → `eng-reliability` → `eng-testing` |
| 导出报表/公式注入 | `eng-security` → `eng-data` → `eng-testing` |

## 三类"假完成"（先分诊再看细节）

| 用户看到的现象 | 最可能的假完成 | 先加载 |
|---|---|---|
| 文档/进度写"已落地"，实际功能不对 | 把"仅文档/仅建表/未接线"当成"已验证" | `eng-principles` → `eng-delivery` |
| 测试全绿、覆盖率很高，现场仍出错 | 测试只执行不断言，或基线为空/常红用例被忽略 | `eng-testing` → `eng-observability` |
| 配置改了/包重建了，行为仍是旧的 | 读的是产物旧副本，或产物与源不一致 | `eng-config` → `eng-delivery` |

分诊后再进对应学科；三类都指向同一条底线：**证据要来自运行时事实，不是阶段产物。**

## 与 `dev` 的关系

- `dev`：任务视角（写代码、加接口、排查 bug、写测试、发版、规划）。用户说"做某件事"时先用它。
- `eng`：学科视角（原则、架构、契约、并发、可靠性、可观测、安全…）。用户问"怎么把某件事做对"时用。
- 二者可组合：`dev` 的任务 playbook 里会引用 `eng-*` 的底层纪律；`eng-*` 的前置会引用 `dev-*` 的流程。
- 优先级：项目自带规范 > 学科 skill > 任务 skill > 本路由。

## 检查清单

- [ ] 已判定工程学科并选定 1–3 个
- [ ] 若是"文档说已做/测试全绿/配置改了没生效"，已先按三类假完成分诊
- [ ] 已用 `skill` 工具**实际加载**了选中学科
- [ ] 没有一次性加载全部
- [ ] 学科边界不清时先 `eng-principles`
- [ ] 若其实是"某类任务"，已转 `dev`

## 参考

- 学科本体：`eng-principles`、`eng-architecture`、`eng-design`、`eng-data`、`eng-concurrency`、`eng-reliability`、`eng-observability`、`eng-config`、`eng-refactor`、`eng-deps`、`eng-testing`、`eng-security`、`eng-delivery`
- 任务入口：`dev`（写代码/接口/数据/UI/流程/测试/验收/排障/安全/规划）
