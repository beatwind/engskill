# schema 与迁移（eng-data 参考）

> 细节下沉：模型/schema 设计、序列化契约与多形态兼容、扩展-收缩迁移 ｜ 语言与领域无关

## 1. 模型与 schema 设计

### 原则
- **显式 schema 优于直接序列化内部结构**：存储/传输的结构要有独立定义的 schema（tag/类型/schema 文件），不把内存结构体直接落盘。（通用实践）
- **可空与缺失区分**：`null` 与字段不存在语义不同。schema 必须能表达"未配置"与"已清空"的区别。（通用实践）
- **时间统一时区与精度**：建议 UTC + 毫秒/微秒（按项目约定）；**金额用整数最小单位**；**枚举用字符串常量**而非裸数字。（通用实践）

### 设计检查清单
- [ ] 每个存储结构标注：owner、版本号、兼容策略（向前/向后兼容的明确声明）
- [ ] 新字段是否必填？→ 必填则给默认值或走迁移；可空则读取端必须处理缺失
- [ ] 时间字段统一时区与精度
- [ ] 金额用整数最小单位
- [ ] 枚举用字符串常量

### 示例：schema 定义（Go）
```go
type Order struct {
    ID         string    `json:"id" schema:"required"`
    Status     string    `json:"status" schema:"enum:pending,paid,shipped,done"`
    AmountCent int64     `json:"amountCent" schema:"required"` // 金额用整数最小单位
    Note       *string   `json:"note,omitempty"`               // 可空：null 与缺失区分
    UpdatedAt  time.Time `json:"updatedAt" schema:"utc,millis"`
}
```

### 示例：schema 定义（TypeScript）
```typescript
const OrderSchema = z.object({
  id: z.string(),
  status: z.enum(["pending", "paid", "shipped", "done"]),
  amountCent: z.number().int(),   // 金额用整数最小单位
  note: z.string().nullable(),         // 可空：null 与缺失区分
  updatedAt: z.string().datetime(),     // 时间统一格式
});
```

## 2. 序列化契约与多形态兼容

### 原则
- **读取端容忍多形态，写入端统一规范形态**：历史系统多形态并存（驼峰/下划线/全小写、显式 schema 与直接序列化结构体并存）是常态。（通用实践）
- **新增结构显式声明 schema**：从源头消除"直接序列化内部结构体"产生的形态漂移。（通用实践）
- **字段重命名/删除走兼容期**：双写 → 双读 → 清理，版本化并可观测。（通用实践）

### 多形态读取策略
- 逐个判断、按优先级：如 tag 优先于字段名推断。
- 读取端不做"只认一种形态"的假设；写入端收敛到一个序列化函数。

### 兼容期三阶段
1. **双写**：写入时同时写新旧两种形态。
2. **双读**：读取时先读新形态，回退旧形态；校验一致性。
3. **清理**：确认无回退后删旧形态；删除前再跑一次幂等检查。

### 示例：多形态读取（Python）
```python
def parse_order(raw: dict) -> Order:
    order_id = raw.get("id") or raw.get("orderId") or raw.get("order_id")
    status = raw.get("status") or raw.get("state")
    amount = raw.get("amountCent") or raw.get("amount_cent") or raw.get("amount")
    return Order(id=order_id, status=status, amount_cent=to_cent(amount))
```

## 3. 迁移 SOP（扩展-收缩三阶段）

### 三阶段
1. **扩展**：加新列/新表/新结构，旧代码不受影响；脚本幂等（已存在则跳过）。
2. **双写双读**：写入同时写新旧两处；读取先读新、回退旧；校验一致性。
3. **收缩**：确认无回退后删旧结构；删除前再跑一次幂等检查。

### 幂等可重入
- 每个脚本可重入：重复执行不产生重复数据、不报错。
- 手段：存在性检查（`IF NOT EXISTS`）、幂等键、`UPSERT` 语义。
- 迁移期间应用兼容新旧两版 schema（扩展期向后兼容，收缩期向前兼容）。

### 影子验证
- 在副本/预发环境跑全量迁移，对比迁移前后数据校验和。
- 未演练恢复的备份等于没有——迁移前备份，迁移后验证可恢复。

### 示例：幂等迁移（SQL，按你的数据库替换）
```sql
ALTER TABLE orders ADD COLUMN IF NOT EXISTS status VARCHAR(32) NOT NULL DEFAULT 'pending';
-- 收缩阶段：ALTER TABLE orders DROP COLUMN IF EXISTS old_status;
```

### 示例：迁移脚本骨架（Go）
```go
func MigrateAddStatus(ctx context.Context, db *sql.DB) error {
    _, err := db.ExecContext(ctx,
        `ALTER TABLE orders ADD COLUMN IF NOT EXISTS status VARCHAR(32) NOT NULL DEFAULT 'pending'`)
    if err != nil {
        return fmt.Errorf("migrate add status: %w", err)
    }
    return nil
}
```

## 检查清单
- [ ] 新存储结构有显式 schema、owner、版本号、兼容策略
- [ ] 可空与缺失在 schema 中可区分
- [ ] 字段重命名/删除走了双写→双读→清理兼容期
- [ ] 迁移脚本幂等可重入，已在副本环境验证
- [ ] 迁移前备份，迁移后验证可恢复

## 语言适配
| 语言 | schema 定义 | 迁移工具 | 序列化 |
|---|---|---|---|
| Go | struct tag / 独立 schema 文件 | 按项目约定（golang-migrate 等） | encoding/json 等 |
| TS-JS | zod / JSON Schema / TypeScript 类型 | 按项目约定（Prisma 等） | JSON / 按项目约定 |
| Python | pydantic / dataclass / 独立 schema | 按项目约定（Alembic 等） | json / pickle 慎用 |
| Java-Kotlin | 注解 / 独立 schema 文件 | 按项目约定（Flyway 等） | Jackson 等 |
| Rust | serde derive / 独立 schema | 按项目约定（sqlx 等） | serde_json 等 |
| 其它 | 按同构概念映射：schema 独立于结构体、迁移幂等、序列化显式化 | | |

## 陷阱速查
| 现象 | 根因 | 处置 |
|---|---|---|
| 读取端解析失败/字段丢失 | 直接序列化内部结构体，形态随代码漂移 | 显式 schema + 读取端容忍多形态 |
| 迁移后数据不一致 | 脚本非幂等，重跑产生重复 | 扩展-收缩三阶段 + 幂等检查 |
| 迁移中断后无法继续 | 脚本不可重入 | 幂等设计 + 断点续跑 |
| 双写期间数据漂移 | 只写了一处 | 双写双读 + 一致性校验 |
