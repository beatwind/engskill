# 选型与锁定详细规范

> 语言与领域无关 ｜ 配合 `eng-deps/SKILL.md` 使用

## 选型评估

### 评估维度
| 维度 | 检查项 | 权重 |
|---|---|---|
| 维护度 | 最近提交时间、issue 响应速度、维护者数量 | 高 |
| 生态 | 周边工具、文档质量、社区活跃度 | 高 |
| 许可 | 与项目许可兼容 | 高 |
| 体积 | 包大小、依赖树大小 | 中 |
| 安全 | 已知漏洞、安全审计历史 | 高 |

（通用实践）

### 评估流程
- 步骤 1：列出候选依赖（通用实践）
- 步骤 2：按评估维度打分（通用实践）
- 步骤 3：选择得分最高的（通用实践）
- 步骤 4：评估不通过：不引入，或引入隔离层（通用实践）

### 选型反模式
- 选无人维护的依赖（通用实践）
- 选许可不兼容的依赖（通用实践）
- 选体积过大的依赖（通用实践）
- 选有已知漏洞的依赖（通用实践）
- 重复造轮子：标准库自带的功能优先用标准库（通用实践）

## 锁定与可复现构建

### 锁文件
- 锁文件记录依赖的精确版本和摘要（通用实践）
- 锁文件必须进版本库（通用实践）
- 锁文件定期更新：跟随依赖升级更新（通用实践）

### 固定摘要
- 镜像固定摘要：不用 `latest`，用具体摘要（通用实践）
- 包固定摘要：包管理器固定摘要（通用实践）
- 固定摘要保证：相同输入产生相同输出（通用实践）

### 可复现构建
- 相同输入产生相同输出（通用实践）
- 构建环境一致：依赖版本、工具版本一致（通用实践）
- 构建产物可验证：构建产物包含版本信息（通用实践）

## 示例

### Go（go.mod + go.sum）
```
// go.mod
require github.com/example/lib v1.2.3

// go.sum
github.com/example/lib v1.2.3 h1:abc123...
github.com/example/lib v1.2.3/go.mod h1:def456...
```

### TypeScript-JS（package-lock.json）
```json
{
  "dependencies": {
    "example-lib": {
      "version": "1.2.3",
      "resolved": "https://registry.npmjs.org/example-lib/-/example-lib-1.2.3.tgz",
      "integrity": "sha512-abc123..."
    }
  }
}
```

### Python（poetry.lock）
```toml
[[package]]
name = "example-lib"
version = "1.2.3"
description = "Example library"
category = "main"
optional = false
python-versions = ">=3.8"
```

### Java-Kotlin（gradle.lockfile）
```
# This is a Gradle generated file for dependency locking.
example-lib:example-lib:1.2.3
```

### Rust（Cargo.lock）
```toml
[[package]]
name = "example-lib"
version = "1.2.3"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "abc123..."
```

## 检查清单
- [ ] 选型评估通过（维护度/生态/许可/体积/安全）
- [ ] 锁文件记录精确版本和摘要
- [ ] 固定摘要，不用 `latest`
- [ ] 锁文件进版本库
- [ ] 可复现构建验证通过

## 语言适配
| 语言 | 包管理 | 锁文件 |
|---|---|---|
| Go | `go mod` | `go.sum` |
| TS-JS | `npm`/`pnpm`/`yarn` | `package-lock.json`/`pnpm-lock.yaml`/`yarn.lock` |
| Python | `pip`/`poetry` | `poetry.lock`/`requirements.txt` |
| Java-Kotlin | `maven`/`gradle` | `pom.xml`/`gradle.lockfile` |
| Rust | `cargo` | `Cargo.lock` |
| 其它 | 按同构概念映射：包管理器 + 锁文件 |
