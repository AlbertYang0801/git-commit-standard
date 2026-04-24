# Git Commit Standard

A Claude Code skill that enforces standardized git commit messages with Chinese descriptions and Conventional Commits format.

## Overview

This skill ensures every commit message clearly describes "what changed" and "why", making future debugging and collaboration easier.

**Core principle:** Violating the letter of the rules is violating the spirit of the rules.

## Template

```
<type>(<scope>): <short description>

[optional body]

[optional footer]
```

### Types

| Type | Usage |
|------|-------|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code refactoring |
| `docs` | Documentation |
| `style` | Code style (no logic change) |
| `test` | Testing |
| `chore` | Build/tools/dependencies |
| `perf` | Performance optimization |
| `ci` | CI/CD configuration |
| `revert` | Revert commit |

### Description Rules

- Start with a verb
- Chinese description (concise)
- Max 50 characters
- No trailing period

## Atomic Commit Principle

**One commit = one logical change**

Unrelated changes must be split into separate commits.

## Installation

### For Claude Code

```bash
# Clone the repository
git clone git@github.com:yangjunwei/git-commit-standard.git

# Create skill directory
mkdir -p ~/.agents/skills/git-commit-standard

# Copy skill file
cp git-commit-standard/SKILL.md ~/.agents/skills/git-commit-standard/

# Create symlink (optional)
ln -s ~/.agents/skills/git-commit-standard ~/.claude/skills/git-commit-standard
```

### Usage in Claude Code

The skill is automatically loaded when creating git commits. Invoke it with:

```
/git-commit-standard
```

Or through the Skill tool:
```
Skill tool with skill="git-commit-standard"
```

## Examples

**Bug fix:**
```
fix(user): 添加空值检查防止 NPE

在调用 getName() 前检查 user 对象是否为 null
```

**Feature:**
```
feat(auth): 添加密码重置功能

- 新增 PasswordResetService 处理重置 token
- 添加 ResetController API 接口
- 集成邮件通知发送重置链接
```

**Refactoring:**
```
refactor(data): 提取常量提升可读性

- 变量 'tmp' 重命名为 'temporaryResult'
- 魔数 86400 提取为 SECONDS_PER_DAY 常量
```

## Rationalization Resistance

The skill includes a comprehensive table of common excuses and rebuttals:

| Excuse | Reality |
|--------|---------|
| "It's Friday" | Friday's bad commit is Monday's nightmare |
| "I'll amend later" | You'll forget. Even if you remember, amended messages miss code review timing |
| "No one reads commit messages" | Someone does - during debugging, rollback, or when new team members learn history |

## User Override

The skill respects explicit user instructions. If you say:
- "My team has different conventions"
- "This is a personal project"
- "We use squash-merge"

The skill will adapt accordingly.

## License

MIT License - see [LICENSE](LICENSE) file.