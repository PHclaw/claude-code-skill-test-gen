# Claude Code Skill: Test Generator

> 读取源码自动生成全面的单元测试，支持 pytest/jest/go test/JUnit 5。

## 安装

将 `CLAUDE.md` 放入项目根目录，将 `commands/test-gen.md` 放入 `.claude/commands/`：

```bash
cp CLAUDE.md <project-root>/CLAUDE.md
cp commands/test-gen.md <project-root>/.claude/commands/test-gen.md
```

或全局安装（影响所有项目）：
```bash
mkdir -p ~/.claude/commands
cp CLAUDE.md ~/.claude/CLAUDE.md
cp commands/test-gen.md ~/.claude/commands/test-gen.md
```

## 使用

### 方式一：Slash Command
```
/test-gen src/services/user_service.py
/test-gen src/api/auth.ts
```

### 方式二：自然语言
```
Generate tests for the UserService module
Write unit tests for src/services/order.py
Add test coverage for the auth middleware
```

## 覆盖的测试场景

| 场景 | 说明 |
|------|------|
| Happy Path | 正常输入，预期输出 |
| Empty/Zero | 空字符串、空列表、None |
| Boundary | 最小值、最大值、单元素 |
| Invalid Input | 类型错误、范围超限、格式错误 |
| External Failure | API 超时、DB 错误、文件不存在 |
| Multiple Inputs | 有效/无效输入组合 |
| State Changes | 副作用验证 |

## 支持的语言和框架

- **Python**: pytest + unittest.mock
- **JavaScript/TypeScript**: Jest / Vitest
- **Go**: go test + table-driven tests
- **Rust**: cargo test + #[cfg(test)]
- **Java**: JUnit 5 + Mockito
- **Ruby**: RSpec

## 输出示例

```
## Test Generation Summary

**Target**: `src/services/user_service.py`
**Framework**: pytest
**Tests generated**: 12 cases
**Coverage estimate**: ~85%
**File**: `tests/test_user_service.py`

Run: pytest tests/test_user_service.py -v
```

## License

MIT
