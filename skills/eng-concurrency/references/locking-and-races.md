# 竞态与锁（eng-concurrency 参考）

> 细节下沉：竞态与锁序、TOCTOU、免锁快照 ｜ 语言与领域无关

## 1. 竞态与锁序

### 原则
- **锁序全局单向并文档化**：获取多把锁时规定顺序，禁止反向获取；状态快照在一次持锁内完成再释放。（通用实践）
- **长 IO 不在持共享锁时做**：网络/磁盘 IO 期间不持有共享锁；把 IO 移到锁外，或用副本/快照。（通用实践）
- **免锁快照**：读多写少用读写锁；统计读用"尝试读锁 + 原子计数快照回退"，避免被写锁/IO 阻塞。（通用实践）

### 锁序规则
- 所有锁按固定顺序获取（如按锁 ID 排序），写在文档里并禁止反向获取。
- 获取多把锁时，状态快照在一次持锁内完成再释放，避免"快照不一致"。
- 长耗时 IO 不要在持有共享锁时做：把 IO 移到锁外，或用副本/快照。

### 示例：锁序（Go）
```go
// 全局单向锁序：按锁 ID 排序获取
var locks = []*sync.Mutex{&lockA, &lockB, &lockC}

func snapshot() []State {
    for _, l := range locks { l.Lock() }
    defer func() { for i := len(locks) - 1; i >= 0; i-- { locks[i].Unlock() } }()
    return copyState() // 一次持锁内完成快照
}
```

### 示例：免锁快照（Rust）
```rust
use std::sync::atomic::{AtomicUsize, Ordering};

struct Stats {
    count: AtomicUsize,
}

impl Stats {
    fn count(&self) -> usize {
        self.count.load(Ordering::Relaxed) // 原子计数快照回退
    }
}
```

## 2. TOCTOU

### 原则
- **TOCTOU（Time-of-Check to Time-of-Use）**：检查与使用之间被并发插入是经典竞态；先原子占槽，再启动执行体。（通用实践）

### 典型场景
- 检查文件是否存在 → 再创建：并发下两个进程都通过检查，都创建，冲突。
- 检查配额 → 再分配：并发下都通过检查，都分配，超限。
- 检查状态 → 再执行：并发下状态已变，仍执行。

### 解决手段
- 先原子占槽（如 `INSERT ... ON CONFLICT DO NOTHING`、`CREATE ... IF NOT EXISTS`、原子占位符）。
- 占槽成功者启动执行体；占槽失败者直接返回或等待。
- 执行体结束后释放槽位（或标记完成）。

### 示例：原子占槽（SQL，按你的数据库替换）
```sql
INSERT INTO task_locks (task_id, owner) VALUES (?, ?)
ON CONFLICT (task_id) DO NOTHING;
-- 返回影响行数：1 = 占槽成功，0 = 已被占用
```

### 示例：原子占槽（Go）
```go
func acquireSlot(ctx context.Context, db *sql.DB, taskID string) (bool, error) {
    result, err := db.ExecContext(ctx,
        `INSERT INTO task_locks (task_id, owner) VALUES (?, ?) ON CONFLICT (task_id) DO NOTHING`,
        taskID, owner)
    if err != nil { return false, err }
    n, _ := result.RowsAffected()
    return n == 1, nil // 1 = 占槽成功
}
```

## 3. 单次有效凭据刷新（single-flight + 串行）

### 原则
- **一次性凭据只能被消费一次**：轮换型 refresh token 用完即废；并发刷新会让后到请求拿到硬拒绝，而硬拒绝常被上层误判为"凭据彻底失效"。
- **刷新按资源身份单飞**：同一 config/账号/实例共享一次刷新；不同资源各自独立。
- **锁内二次检查**：拿到刷新权后重读缓存，若凭据已被别人换新，直接返回成功让调用方用新值重试。
- **写回前复核会话**：网络往返期间用户可能登出/重新登录；旧响应不得把已失效会话写活。

### 参考结构（伪代码）
```text
refresh(failedCredential):
  lock(refreshMu)                     # 串行化刷新，不是全局状态锁
    current = cache.get(resource)
    if current != failedCredential:   # 别人已刷新
      return ALREADY_REFRESHED
    if current == empty:
      return NO_CREDENTIAL
    new = upstream.refresh(current)
    if new is transient_error:
      return TRANSIENT                # 交给宽限逻辑，不立即销毁
    if new is explicit_reject:
      return REJECTED                 # 只有这一类才允许清会话
    lock(stateMu)
      if session_generation != snapshot:
        return SUPERSEDED             # 登出/重登，丢弃结果
      cache.set(resource, new)        # 多字段在同一把锁内整体更新
    return OK
```

### 反例
- 两个请求在锁外读到同一个旧 refresh token，先后刷新：第二个 401 → 被当成凭据失效 → 清缓存/踢会话。（常见事故模式）
- 刷新网络请求持着全局状态锁：所有读请求被网络往返阻塞，吞吐崩塌。
- 写回前不校验会话代际：用户在刷新期间登出，迟到响应把会话重新写活。

## 检查清单
- [ ] 锁序全局单向并文档化，禁止反向获取
- [ ] 长 IO 不在持共享锁时做
- [ ] 统计读用尝试读锁 + 原子计数快照回退
- [ ] TOCTOU 场景先原子占槽再执行
- [ ] 状态快照在一次持锁内完成再释放
- [ ] 一次性凭据刷新有 single-flight + 锁内二次检查
- [ ] 刷新写回前校验会话代际，防止旧响应复活会话

## 语言适配
| 语言 | 锁 | 原子占槽 | 免锁快照 |
|---|---|---|---|
| Go | sync.Mutex/RWMutex | ON CONFLICT DO NOTHING | atomic |
| TS-JS | 按项目约定 | 按项目约定 | 按项目约定 |
| Python | threading.Lock | 按项目约定 | 按项目约定 |
| Java-Kotlin | synchronized/ReentrantLock | 按项目约定 | AtomicLong |
| Rust | std::sync::Mutex | 按项目约定 | atomic |
| 其它 | 按同构概念映射：锁序单向、原子占槽、免锁快照 | | |

## 陷阱速查
| 现象 | 根因 | 处置 |
|---|---|---|
| 死锁 | 锁序反转 | 全局单向锁序 + 文档化 |
| 数据损坏/竞态 | 检查与使用之间被并发插入（TOCTOU） | 先原子占槽再执行 |
| 统计读被阻塞 | 统计读持共享锁等写锁 | 尝试读锁 + 原子计数快照回退 |
| 快照不一致 | 多次持锁分别读 | 一次持锁内完成快照 |
