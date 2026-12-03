# 安全编码规则参考

> 去掉 Web 绑定，语言与领域无关 ｜ 配合 `eng-security/SKILL.md` 使用

## 1. 路径输入四重校验
1. **规范化**：清理 `..`、`.`、重复分隔符。
2. **相对关系校验**：确认仍在允许根目录内。
3. **符号链接/真实路径校验**：解析符号链接，确认真实路径未逃逸。
4. **显式拒绝危险根目录**：尤其根目录 `/` 的特例（规范化+相对校验会失效）。
- 附带：多份黑名单/允许列表在不同层故意不同，必须逐处登记，不要"统一"成一份。
- 示例（Go，≤12 行）：
```go
func safeJoin(root, rel string) (string, error) {
    clean := filepath.Clean(filepath.Join(root, rel))
    if !strings.HasPrefix(clean, filepath.Clean(root)+string(os.PathSeparator)) {
        return "", errors.New("path escapes root")
    }
    real, err := filepath.EvalSymlinks(clean)
    if err != nil || !strings.HasPrefix(real, filepath.Clean(root)) {
        return "", errors.New("symlink escapes root")
    }
    return real, nil
}
```

## 2. 输出按上下文转义
- 所有插值按上下文转义：文本 vs 属性 vs URL vs JS 字符串。
- 不要用字符串拼接生成可执行代码。
- 反例：把用户输入直接拼进 HTML/JS/SQL → 注入。

## 3. 参数化查询
- 所有数据库查询用参数化（PreparedStatement/等效机制）。
- 反例：`"SELECT * FROM t WHERE id = " + userInput` → SQL 注入。

## 4. SSRF 防护（服务端代请求）
- **写时校验**：请求发起前校验目标地址。
- **拨号时对已解析地址复检**：防 DNS 重绑定（域名解析到内网 IP）。
- **重定向逐跳校验**：每跳都重新校验目标。
- **跳数上限显式声明**：如最多 5 跳，超过即拒绝。
- 反例：只校验域名 → DNS 重绑定到内网 → SSRF。

## 5. 认证与会话
- **HttpOnly/SameSite Cookie**（若含 Web 前端）。
- **设备/会话绑定**：敏感操作验证设备/会话；令牌里带设备标识，每次请求校验对应头，不一致即拒。
- **令牌声明校验**：签名通过后仍要校验 `sub`/`aud`/`exp`/设备绑定；限流与审计用可信声明，不用请求体自报的 username。
- **锁定与撤销实时生效**：撤销判据集中一处（区间判断用 `<=`，避免边界漏撤）；登出只撤当前会话/设备，改密才撤全部。
- **撤销表持久化**：重启后仍生效；按过期时间修剪，读路径不写盘。
- **防枚举**：统一错误消息 + 常量时间比较（含 dummy hash）；账号级锁定要配合 IP 级限流，避免攻击者换用户名绕过。
- 反例：改密后会话仍有效 → 攻击者继续访问。

## 6. 对象级授权（防 IDOR）
- **默认拒绝**：未显式允许的一律拒绝。
- **每个对象访问验证权限**：不只验证"已登录"，验证"对此对象有权限"。
- 反例：`/api/doc/{id}` 只验证登录 → 遍历 id 访问他人文档。
- 示例（伪代码，≤12 行）：
```python
def get_doc(user, doc_id):
    doc = db.find_doc(doc_id)
    if not doc: raise NotFound()
    if doc.owner != user.id and not user.is_admin:
        raise Forbidden()  # 对象级授权
    return doc
```

## 7. 批量上限
- 批量操作有总量上限（数量、字节数、句柄数）。
- 避免"每项一个任务"导致内存/句柄爆掉。
- 反例：批量导入无上限 → 上传 100 万行 → OOM。

## 8. 凭据与密钥
- **强制注入**：构建/启动期强制注入，缺失即失败，绝不静默传空；不要用"随机临时密钥"静默兜底。
- **加密存储**：存储加密 + 密钥文件权限最小化 + 备份兜底。
- **日志脱敏**：敏感信息只记长度/存在性（`hasX`/`xLen`），不记内容。
- **脱敏哨兵回传语义**：回传脱敏值一律视为"本次未提供"，否则会销毁真实凭据；哨兵定义单一来源。
- **密钥文件读取**：按键提取，不 `source`/`include`（会执行任意 shell）；不放临时目录；校验错误与构建日志不回显密钥。
- **轮换缺位要登记**：暂不支持轮换时，记录缺口与迁移计划，不能假装已具备。
- 反例：日志打印完整 token → 日志泄露。

## 9. 依赖与供应链
- **锁文件**：固定依赖版本。
- **来源校验**：校验下载来源/摘要。
- **已知漏洞扫描**：定期扫描，及时升级。
- **镜像固定摘要**：容器镜像用摘要而非 tag。
- 反例：依赖被投毒 → 供应链攻击。

## 10. 反序列化与解析资源上限
- 限制反序列化深度、大小、数量。
- 限制解析器资源（XML 实体展开、JSON 深度、压缩比）。
- 反例：XML 实体展开（XXE）→ 文件泄露/SSRF。

## 11. Web 条件项（若含 Web 前端）
- **CSP**：内容安全策略，默认拒绝内联执行/通配来源。
- **XSS**：输出转义 + CSP 双保险。
- **CORS**：跨域来源收紧到本机/同源/白名单，而不是 `*`。
- 反例：CORS 设 `*` → 任意站点可跨域读取。

### CSP 内联哈希的三个坑
1. **hash 覆盖 `script`/`style` 元素内容，不覆盖 `style` 属性**：属性要放行需 `style-src-attr 'unsafe-inline'`；更安全的做法是把 `style=""` 全部改成 class。
2. **CSP3 下 hash 与 `'unsafe-inline'` 并存会让后者失效**：想恢复属性样式必须先移除 hash，或先完成类化再移除 `'unsafe-inline'`。
3. **内联事件处理器（onclick 等）不在 hash 覆盖范围**：迁到 `data-*` + 事件委托，哈希数量与内联块数量一致。

静态页用 hash，动态内容（每次请求不同）用 nonce；改内联块必须重算哈希，并在真实浏览器确认 `securitypolicyviolation` 为 0（静态检查/接口测试抓不到哈希失配）。

## 12. 反向代理与身份头
- **请求头白名单**：只转发业务需要的头，不整包透传。
- **身份头由服务端覆盖**：`X-Forwarded-For`/`X-Real-IP`/用户身份头等，入口处覆盖为可信值，禁止客户端自报。
- **禁止透传浏览器凭据**：`Authorization`/`Cookie` 不原样转给上游，除非契约明确且做了隔离。
- 反例：上游直接信任 `X-User-ID` → 任意客户端伪造身份。

## 13. 状态损坏 fail-closed
- 区分"状态文件不存在"（可初始化）与"损坏/不可读"（隔离并拒绝继续）。
- 损坏时先备份/隔离原文件，再报错；绝不把空内存状态当成"全新安装"去创建管理员或放行。
- 恢复流程从隔离副本重建，并验证记录数/校验和。

## 检查清单
- [ ] 路径输入四重校验。
- [ ] 输出按上下文转义。
- [ ] 查询参数化。
- [ ] SSRF：拨号复检 + 重定向逐跳 + 跳数上限。
- [ ] 认证会话：设备绑定、令牌声明校验、撤销实时生效、防枚举。
- [ ] 撤销范围最小、判据集中、状态持久化。
- [ ] 对象级授权（防 IDOR）。
- [ ] 批量操作有总量上限。
- [ ] 凭据强制注入、加密存储、日志脱敏；密钥文件按需读取、不 source。
- [ ] 损坏状态 fail-closed。
- [ ] 反向代理头白名单、身份头服务端覆盖。
- [ ] 依赖有锁文件 + 漏洞扫描。
- [ ] 反序列化/解析有资源上限。
- [ ] （若含 Web 前端）CSP 哈希同步、真实浏览器 0 违规、CORS 白名单。

## 语言适配
| 语言 | 路径校验 | 参数化 | SSRF 防护 |
|---|---|---|---|
| Go | filepath.EvalSymlinks | database/sql | net.Dialer + 复检 |
| TS-JS | path.resolve+realpath | pg/mysql2 | dns.lookup + 复检 |
| Python | os.path.realpath | sqlite3/psycopg2 | socket + 复检 |
| Java-Kotlin | Path.toRealpath | PreparedStatement | InetAddress + 复检 |
| Rust | std::fs::canonicalize | sqlx | ToSocketAddrs + 复检 |
| 其它 | 按同构概念映射 | | |
