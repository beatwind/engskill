# 指标与追踪详细规范

> 语言与领域无关 ｜ 配合 `eng-observability/SKILL.md` 使用

## 指标规范

### 必备五类指标
| 类别 | 指标示例 | 用途 |
|---|---|---|
| 命中/未命中 | `cache_hit_total`、`cache_miss_total` | 缓存是否生效 |
| 队列深度 | `queue_depth` | 是否积压 |
| 活跃数 | `active_workers`、`active_connections` | 资源是否耗尽 |
| 延迟分位 | `request_duration_p99` | 哪个环节慢 |
| 错误率 | `error_rate` | 哪个环节错 |

（通用实践）

### 指标命名
- 格式：`域_对象_动作`，如 `cache_hit_total`、`queue_depth`（按你的项目约定）（通用实践）
- 计数器用 `_total` 后缀， gauge 不用（通用实践）

### 标签（label）控制基数
- 禁止把用户 ID、请求 ID 等高基数字段做标签（通用实践）
- 标签只放低基数维度：服务名、实例名、状态码、操作类型（通用实践）
- 高基数指标用日志或追踪，不用指标（通用实践）

### 延迟用分位
- 不用平均值，用 p50/p95/p99（通用实践）
- 平均值掩盖毛刺，分位反映真实体验（通用实践）

### 指标必须可查询
- 只写日志不导出指标等于没有指标（通用实践）
- 指标要能被查询系统（Prometheus/CloudWatch/等）检索（通用实践）

## 追踪规范

### 追踪标识贯穿调用链
- 入口生成/接收追踪标识（通用实践）
- 跨进程边界在请求头/消息属性中传递标识（通用实践）
- 标识格式：W3C Trace Context 或等价标准（按你的项目约定）（通用实践）

### Span 记录内容
- 操作名（operation name）（通用实践）
- 开始时间、耗时（通用实践）
- 状态（成功/失败）（通用实践）
- 关联标识（trace_id、span_id）（通用实践）
- 标签（低基数维度）（通用实践）

### 采样策略
- 高流量系统用头部采样（head-based sampling）（通用实践）
- 错误请求全采，保证排障时有证据（通用实践）
- 采样率可配置，排障时可调高（按你的项目约定）（通用实践）

## 示例

### Go（Prometheus + OpenTelemetry）
```go
cacheHitCounter := promauto.NewCounter(prometheus.CounterOpts{
    Name: "cache_hit_total",
    Help: "Total cache hits",
})
cacheHitCounter.Inc()

ctx, span := tracer.Start(ctx, "cache_lookup")
defer span.End()
```

### TypeScript-JS（prom-client + OpenTelemetry）
```typescript
const cacheHitCounter = new promClient.Counter({
    name: 'cache_hit_total',
    help: 'Total cache hits',
})
cacheHitCounter.inc()

const span = tracer.startSpan('cache_lookup')
span.end()
```

### Python（prometheus_client + OpenTelemetry）
```python
CACHE_HIT = prometheus_client.Counter('cache_hit_total', 'Total cache hits')
CACHE_HIT.inc()

with tracer.start_as_current_span("cache_lookup"):
    pass
```

### Java-Kotlin（Micrometer + OpenTelemetry）
```kotlin
MeterRegistry.counter("cache.hit.total").increment()
GlobalOpenTelemetry.get().getTracer("service")
    .spanBuilder("cache_lookup").startSpan().use { }
```

### Rust（metrics + OpenTelemetry）
```rust
metrics::counter!("cache_hit_total").increment(1);
let span = tracing::info_span!("cache_lookup");
let _guard = span.enter();
```

## 分阶段计时与空结果指标

### 分阶段计时
- 管线按阶段记录耗时：入口/解析、预处理、核心计算、后处理、持久化、导出。
- 每个阶段同时记录输入规模（条数/单元数/字节数），否则不同批次不可比。
- 汇总事件给出总耗时与各段占比；延迟用中位数 + p95/p99，不用平均值。
- 看板按阶段拆分，排障时先定位占比最大的段，再进代码。
- 昂贵初始化（模型加载、索引构建）单独成段，避免被算进核心计算。

### "成功但为空"指标
- 以下都应是可查询指标：`query_rows`、`match_count`、`field_count`、`export_rows`、`baseline_items`。
- 合法输入下为 0 触发 WARN/复核，不要只记 INFO "done"。
- 区分"确实无数据"与"配置/规则/映射缺失"：记录候选数、规则数、映射命中数。
- 评测/基线为 0 时设置 `baseline_invalid=true`，阻止输出准确率/召回率。
- 日志不记录字段值/PII，只记条数、长度、哈希或存在性。

## 检查清单
- [ ] 必备五类指标齐全（命中/未命中、队列深度、活跃数、延迟分位、错误率）
- [ ] 指标命名规范，计数器用 `_total` 后缀
- [ ] 标签控制基数，无高基数字段
- [ ] 延迟用分位（p50/p95/p99），不用平均值
- [ ] 指标可查询，不只写日志
- [ ] 追踪标识贯穿调用链
- [ ] Span 记录操作名/耗时/状态/关联标识
- [ ] 采样策略合理，错误请求全采

## 语言适配
| 语言 | 指标库 | 追踪库 |
|---|---|---|
| Go | Prometheus 客户端 | OpenTelemetry |
| TS-JS | `prom-client` | OpenTelemetry JS |
| Python | `prometheus_client` | OpenTelemetry Python |
| Java-Kotlin | Micrometer | OpenTelemetry Java |
| Rust | `metrics` crate | OpenTelemetry Rust |
| 其它 | 按同构概念映射：指标导出 + 上下文传播 |
