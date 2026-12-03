# 特性开关详细规范

> 语言与领域无关 ｜ 配合 `eng-config/SKILL.md` 使用

## 核心规则

### 1. 开关生命周期
- 创建：有 owner、有默认值、有到期时间、有清理计划（通用实践）
- 使用：代码中读开关，不直接读配置值（通用实践）
- 测试：开关组合矩阵测试，避免组合爆炸（通用实践）
- 清理：到期后移除开关和分支代码（通用实践）

### 2. 开关 vs 配置
- 开关：控制行为分支，有生命周期，会到期移除（通用实践）
- 配置：控制参数值，长期存在，不会移除（通用实践）
- 判断标准：这个值将来会被移除吗？会 → 开关；不会 → 配置（通用实践）

### 3. 开关爆炸收敛
- 分支清单化：列出所有开关及其状态（通用实践）
- 组合矩阵测试：测试开关组合，避免组合爆炸（通用实践）
- 定期清理：到期开关及时移除（通用实践）
- 开关数量上限：超过阈值时强制清理（按你的项目约定）（通用实践）

### 4. 开关默认值
- 默认值要安全：默认关闭（off）比默认开启（on）安全（通用实践）
- 默认值要显式：不依赖隐式默认（通用实践）
- 默认值要文档化：写明默认值及其原因（通用实践）

### 5. 开关测试
- 每个开关至少测试：开、关两种状态（通用实践）
- 组合矩阵测试：多个开关组合测试（通用实践）
- 测试要覆盖：开关切换时的行为（通用实践）
- 测试要清理：测试后恢复开关状态（通用实践）

## 开关模板

```markdown
## 开关：<开关名>

- **owner**：<负责人>
- **默认值**：<on/off>
- **到期时间**：<日期>
- **清理计划**：<移除开关和分支代码>
- **影响范围**：<哪些功能/服务>
- **测试策略**：<如何测试>
- **回滚方案**：<如何回滚>
```

## 开关组合矩阵

### 为什么需要组合矩阵
- 开关数量多时，组合数指数增长（通用实践）
- 未测试的组合可能有意外行为（通用实践）
- 组合矩阵测试覆盖关键组合（通用实践）

### 组合矩阵示例
| 开关 A | 开关 B | 预期行为 | 测试结果 |
|---|---|---|---|
| on | on | 行为 1 | ✅ |
| on | off | 行为 2 | ✅ |
| off | on | 行为 3 | ✅ |
| off | off | 行为 4 | ✅ |

（通用实践）

### 组合矩阵策略
- 全组合测试：开关数量 ≤ 3 时全组合测试（通用实践）
-  pairwise 测试：开关数量 > 3 时用 pairwise 测试（通用实践）
- 关键组合测试：识别关键组合，重点测试（通用实践）

## 开关清理流程

### 1. 识别到期开关
- 列出所有到期开关（通用实践）
- 确认开关已全量生效（on 或 off）（通用实践）

### 2. 移除分支代码
- 移除开关判断分支（通用实践）
- 保留最终行为（on 或 off 对应的行为）（通用实践）

### 3. 移除开关定义
- 从配置中移除开关（通用实践）
- 从文档中移除开关（通用实践）

### 4. 验证
- 验证移除后行为正确（通用实践）
- 验证无残留引用（通用实践）

## 示例

### Go（开关读取）
```go
if featureFlags.IsEnabled("new_checkout_flow") {
    return newCheckoutFlow()
}
return oldCheckoutFlow()
```

### TypeScript-JS（开关读取）
```typescript
if (featureFlags.isEnabled('new_checkout_flow')) {
    return newCheckoutFlow()
}
return oldCheckoutFlow()
```

### Python（开关读取）
```python
if feature_flags.is_enabled("new_checkout_flow"):
    return new_checkout_flow()
return old_checkout_flow()
```

### Java-Kotlin（开关读取）
```kotlin
if (featureFlags.isEnabled("new_checkout_flow")) {
    return newCheckoutFlow()
}
return oldCheckoutFlow()
```

### Rust（开关读取）
```rust
if feature_flags.is_enabled("new_checkout_flow") {
    return new_checkout_flow();
}
old_checkout_flow()
```

## 检查清单
- [ ] 每个开关有 owner
- [ ] 每个开关有默认值
- [ ] 每个开关有到期时间
- [ ] 每个开关有清理计划
- [ ] 开关组合矩阵测试
- [ ] 到期开关及时移除
- [ ] 开关数量未超上限
- [ ] 开关默认值安全（默认 off）

## 语言适配
| 语言 | 开关库 | 特点 |
|---|---|---|
| Go | `unleash`/`flagr` 客户端 | 支持规则引擎 |
| TS-JS | `unleash-client-node` | 支持规则引擎 |
| Python | `UnleashClient` | 支持规则引擎 |
| Java-Kotlin | `unleash-client-java` | 支持规则引擎 |
| Rust | `unleash-client-rust` | 支持规则引擎 |
| 其它 | 按同构概念映射：开关服务 + 本地缓存 |
