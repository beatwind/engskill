# 结构化日志详细规范

> 语言与领域无关 ｜ 配合 `eng-observability/SKILL.md` 使用

## 核心规则

### 1. 键值对，禁止裸拼接
- 错误：`log("user " + name + " login failed from " + ip)`（通用实践）
- 正确：`log("user_login_failed", user_id=mask(id), ip=mask(ip))`（通用实践）
- 字段名全小写+下划线，语义发布后不改（通用实践）

### 2. 敏感信息只记长度/存在性
- 凭据类字段记 `has_token=true`、`token_len=32`，绝不记内容（通用实践）
- 密码、密钥、会话标识、个人身份信息一律脱敏（通用实践）
- 脱敏哨兵值回传语义：回传脱敏值一律视为"本次未提供"（通用实践）

### 3. 级别使用克制
| 级别 | 含义 | 示例 |
|---|---|---|
| ERROR | 需要人介入 | 数据库连接失败、关键依赖不可用 |
| WARN | 需要注意 | 重试成功、降级触发、配置缺失用默认值 |
| INFO | 关键路径节点 | 请求开始/结束、任务启动/完成 |
| DEBUG | 排障细节 | 中间计算值、缓存查找过程 |

- 滥用 ERROR 会淹没真问题（通用实践）
- 生产环境默认 INFO，排障时按需开 DEBUG（按你的项目约定）（通用实践）

### 4. 日志变量不被遮蔽
- 诊断日志忘记移除、变量被遮蔽导致日志本身失效是常见事故（常见事故模式）
- 规则：诊断日志加 `// TODO: remove after <date>` 注释（通用实践）

## 日志字段规范

### 通用字段（每条日志都带）
- `timestamp`：ISO 8601 格式，统一时区（通用实践）
- `level`：日志级别（通用实践）
- `service`：服务名（通用实践）
- `trace_id`：追踪标识（通用实践）
- `span_id`：当前 span 标识（通用实践）

### 业务字段（按场景）
- `user_id`：脱敏后的用户标识（通用实践）
- `request_id`：请求标识（通用实践）
- `duration_ms`：耗时毫秒（通用实践）
- `error_type`：错误类型（通用实践）
- `error_message`：错误消息（脱敏后）（通用实践）

## 示例

### Go（slog）
```go
slog.Info("user_login",
    "user_id", mask(userID),
    "ip", mask(ip),
    "duration_ms", duration.Milliseconds(),
)
```

### TypeScript-JS（pino）
```typescript
logger.info({ userId: mask(user.id), ip: mask(ip), durationMs }, 'user_login')
```

### Python（structlog）
```python
log.info("user_login", user_id=mask(user_id), ip=mask(ip), duration_ms=duration_ms)
```

### Java-Kotlin（logback）
```kotlin
MDC.put("userId", mask(userId))
logger.info("user_login")
MDC.clear()
```

### Rust（tracing）
```rust
tracing::info!(user_id = %mask(user_id), ip = %mask(ip), "user_login");
```

## 检查清单
- [ ] 所有日志为键值对结构
- [ ] 敏感字段只记长度/存在性
- [ ] 字段名稳定，语义发布后不改
- [ ] 级别使用克制，ERROR 不被滥用
- [ ] 诊断日志有移除计划
- [ ] 通用字段（timestamp/level/service/trace_id/span_id）齐全

## 语言适配
| 语言 | 结构化日志库 | 特点 |
|---|---|---|
| Go | `log/slog` | 标准库，键值对原生支持 |
| TS-JS | `pino`/`winston` | JSON 输出，高性能 |
| Python | `structlog` | 结构化日志标准方案 |
| Java-Kotlin | `logback` + JSON 编码器 | MDC 支持上下文 |
| Rust | `tracing` | 声明式 span，编译期检查 |
| 其它 | 按同构概念映射：选支持结构化输出的库 |
