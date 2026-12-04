# 安全测试参考

> 语言与领域无关 ｜ 配合 `eng-security/SKILL.md` 使用

## 1. 静态扫描
- 扫描危险函数/模式：拼接 SQL、危险反序列化、硬编码密钥、不安全的随机源。
- 工具：语言对应的 linter + 安全规则集（按你的构建系统替换）。
- 反例：代码里硬编码 API key → 静态扫描应捕获。

## 2. 依赖审计
- 扫描已知漏洞（CVE）。
- 工具：`npm audit` / `pip-audit` / `cargo-audit` / `govulncheck` / trivy（按你的构建系统替换）。
- 定期运行，及时升级有漏洞的依赖。

## 3. 密钥泄漏扫描（含历史提交）
- 扫描当前代码 + 历史提交中的密钥/凭据。
- 工具：gitleaks / trufflehog（按你的构建系统替换）。
- 反例：密钥曾进版本库，即使后来删除，仍视为永久泄漏 → 必须轮换。

## 4. 配置审计
- 对比生产配置与开发配置差异。
- 检查：默认凭据、调试开关、过宽权限、不安全的协议。
- 反例：生产环境开着调试模式 → 信息泄露。

## 5. 越权/注入用例
- **越权用例**：他人资源 ID、未授权方法、参数篡改。
- **注入用例**：SQL 注入、命令注入、路径穿越、XSS（若含 Web 前端）。
- **边界用例**：超长输入、畸形输入、空输入、特殊字符。
- 示例（伪代码，≤12 行）：
```python
def test_idor():
    user_a = create_user(); user_b = create_user()
    doc = create_doc(owner=user_a)
    with pytest.raises(Forbidden):
        get_doc(user_b, doc.id)  # 越权访问

def test_path_traversal():
    with pytest.raises(Rejected):
        read_file("../../sensitive/target")  # 路径穿越
```

## 6. 动态抓包
- 用代理抓包工具（如 mitmproxy/Charles，按项目能力）观察真实流量。
- 检查：敏感信息是否明文传输、认证头是否正确、是否有意外泄露。
- 反例：抓包发现 token 在 URL 里 → 日志/历史泄露。

## 7. 模糊测试
- 对解析器/协议实现做模糊测试（随机/变异输入）。
- 工具：go-fuzz / AFL / libFuzzer / cargo-fuzz（按你的构建系统替换）。
- 目标：发现崩溃、资源耗尽、未处理异常。

## 8. 分级报告与挂账
- 高危：立即修复，先写复现测试。
- 中危：限期修复，挂账跟踪。
- 低危：记录，评估是否修复。
- 挂账的安全债必须可检索（有编号、有 owner、有期限）。
- 反例：审查完口头说"以后修" → 遗忘。

## 检查清单
- [ ] 静态扫描无危险函数/硬编码密钥。
- [ ] 依赖审计无已知漏洞。
- [ ] 密钥泄漏扫描（含历史）无泄漏。
- [ ] 配置审计无默认凭据/调试开关。
- [ ] 越权/注入/边界用例覆盖关键入口。
- [ ] 动态抓包确认无明文敏感信息。
- [ ] 模糊测试覆盖关键解析器。
- [ ] 安全债已分级、挂账、可检索。

## 语言适配
| 语言 | 静态扫描 | 依赖审计 | 模糊测试 |
|---|---|---|---|
| Go | gosec / staticcheck | govulncheck | go-fuzz / native fuzzing |
| TS-JS | eslint+security | npm audit | jsfuzz / AFL |
| Python | bandit / semgrep | pip-audit / safety | atheris |
| Java-Kotlin | spotbugs+find-sec-bugs | dependency-check | jazzer |
| Rust | clippy+sec | cargo-audit | cargo-fuzz |
| 其它 | 按同构概念映射 | | |
