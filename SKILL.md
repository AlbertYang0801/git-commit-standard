---
name: git-commit-standard
description: Use when creating any git commit, before writing the commit message. Addresses pressure-induced shortcuts and inconsistent formats.
---

# Git Commit 标准规范

## 概述

**核心原则：** 每一条 commit message 都要清晰说明"做了什么"和"为什么做"，便于未来追溯和协作。

**违反字面规则就是违反精神规则。**

## 何时使用

**每次 git commit 都必须使用本规范：**
- 新功能
- Bug 修复
- 重构
- 配置变更
- 文档更新

**无例外。** 想着"这次跳过"？停下。那是 rationalization。

## 强制模板

```
<类型>(<范围>): <简短描述>

[可选的详细说明]

[可选的 footer]
```

### 类型（必填）

| 类型 | 用途 | 示例 |
|------|------|------|
| `feat` | 新功能 | feat(auth): 添加密码重置功能 |
| `fix` | Bug修复 | fix(api): 修复空指针异常 |
| `refactor` | 重构（不改变功能） | refactor(utils): 提取公共方法 |
| `docs` | 文档变更 | docs(readme): 更新安装说明 |
| `style` | 代码风格（不影响逻辑） | style: 移除多余空行 |
| `test` | 测试相关 | test(user): 添加登录单元测试 |
| `chore` | 构建/工具/依赖 | chore(deps): 升级依赖版本 |
| `perf` | 性能优化 | perf(cache): 优化缓存策略 |
| `ci` | CI/CD配置 | ci: 添加自动化部署脚本 |
| `revert` | 回滚提交 | revert: 回滚 commit abc123 |

### 范围（可选）

用括号标明影响范围：
- `feat(api): 添加用户查询接口`
- `fix(ui): 修复按钮样式问题`
- `docs(changelog): 更新版本变更日志`

### 简短描述（必填）

- 使用**动词开头**，描述做了什么
- 中文描述，简洁明了
- 不超过50个字符
- 不以句号结尾

**正确示例：**
- `feat(auth): 添加 JWT 令牌验证`
- `fix(db): 修复连接池泄漏问题`

**错误示例：**
- `feat(auth): 添加了 JWT 令牌验证` (过去式)
- `update` (太模糊)
- `各种修复` (无意义)

### 详细说明（可选）

用 bullet points 列出重要变更：

```
feat(auth): 添加密码重置功能

- 新增 PasswordResetService 处理重置逻辑
- 添加 ResetController 提供 API 接口
- 集成邮件模板发送重置链接
- 添加 token 过期验证（24小时有效期）
```

### Footer（可选）

用于关联 issue 或标记 breaking change：

```
fix(api): 重构用户查询接口

- 移除废弃的旧接口
- 新接口返回格式变更

BREAKING CHANGE: 旧接口已移除，请使用新接口
Closes #123
```

## 原子提交原则

**一个 commit 只做一件事。**

```dot
digraph atomic_commit {
    "修改内容" [shape=ellipse];
    "多个不相关变更?" [shape=diamond];
    "拆分为多个 commit" [shape=box];
    "一个 commit" [shape=box];
    "检查 commit message" [shape=diamond];
    "模板符合?" [shape=diamond];
    "修正 message" [shape=box];
    "提交" [shape=ellipse];

    "修改内容" -> "多个不相关变更?";
    "多个不相关变更?" -> "拆分为多个 commit" [label="是"];
    "多个不相关变更?" -> "一个 commit" [label="否"];
    "拆分为多个 commit" -> "检查 commit message";
    "一个 commit" -> "检查 commit message";
    "检查 commit message" -> "模板符合?";
    "模板符合?" -> "修正 message" [label="否"];
    "模板符合?" -> "提交" [label="是"];
    "修正 message" -> "提交";
}
```

**不相关变更必须分开：**

```
# 错误：一个 commit 包含不相关变更
git commit -m "修复登录、更新配置、改按钮颜色"

# 正确：分开提交
git commit -m "fix(auth): 修复登录验证逻辑"
git commit -m "chore(config): 更新超时配置"
git commit -m "style(ui): 调整按钮颜色"
```

## 常见 Rationalization 及反驳

| 借口 | 现实 |
|------|------|
| "它们都在同一个分支" | 同一分支不代表可以混在一起。`git blame` 时你会后悔。 |
| "合并前我会清理历史" | 你不会的。疲惫的你会忘记，然后永远的"各种修复"进入主分支。 |
| "没人看commit message" | 有人看的。调试时、回滚时、新人了解历史时。你自己也会看。 |
| "周五了，先这样吧" | 周五的烂commit是周一的噩梦。30秒写好message，省数小时debug。 |
| "我之后可以 amend" | 你会忘记。即使记得，amend过的message依然错过代码审查时机。 |
| "至少我commit了" | 糟糕的commit比不commit更糟。它污染历史，误导未来调试者。 |
| "太简单不用写详细" | 简单代码也会出bug。好message是免费文档。 |
| "紧急，客户等着" | 紧急更需要好message。紧急回滚时你靠的就是message。 |

## 红色警报 - 立即停止

- 写了"各种修复"、"更新"、"misc changes"
- 一个commit包含3+个不相关变更
- "我先commit，之后再整理"
- 以时间压力为借口跳过规范
- "没人看message所以无所谓"
- "之后可以amend/squash"
- "这是个快速hotfix"

**这些全部意味着：拆分commit，按模板重写message。**

## 快速参考

```
# 最简格式
<类型>: <描述>

# 常用格式
<类型>(<范围>): <描述>

# 复杂格式
<类型>(<范围>): <描述>

- 详细说明1
- 详细说明2

Closes #issue号
```

**类型速查：**
- 新功能 → `feat`
- 修bug → `fix`
- 重构 → `refactor`
- 文档 → `docs`
- 其他 → `chore`

## 示例

**简单的bug修复：**
```
fix(user): 添加空值检查防止 NPE

在调用 getName() 前检查 user 对象是否为 null
```

**功能添加：**
```
feat(auth): 添加密码重置功能

- 新增 PasswordResetService 处理重置 token
- 添加 ResetController API 接口
- 集成邮件通知发送重置链接
```

**重构：**
```
refactor(data): 提取常量提升可读性

- 变量 'tmp' 重命名为 'temporaryResult'
- 魔数 86400 提取为 SECONDS_PER_DAY 常量
```

**Breaking change：**
```
refactor(api): 重构用户查询接口

移除废弃接口，新接口返回格式变更

BREAKING CHANGE: 旧接口已移除，迁移指南见 docs/migration.md
Closes #42
```

## 工作流程

每次 commit前强制执行：

1. **检查变更范围：** `git status` 确认修改内容
2. **评估原子性：** 是否包含不相关变更？拆分。
3. **选择类型：** feat/fix/refactor/docs/chore等
4. **确定范围：** 受影响的模块/组件
5. **撰写描述：** 动词开头，简洁明了
6. **添加详情：** 复杂变更用 bullet points
7. **关联issue：** 有相关issue添加 footer

## 常见错误

| 错误 | 正确 |
|------|------|
| `fix: 修复bug` | `fix(api): 修复登录验证逻辑` |
| `添加功能` | `feat(auth): 添加JWT验证` |
| `update` | `chore(deps): 升级依赖版本` |
| `various fixes` | 拆分为多个独立commit |
| `Fixed xxx` | `fix(xxx): 修复xxx` |

## 检查清单

提交前必须确认：

- [ ] 类型正确（feat/fix/refactor等）
- [ ] 范围明确（可选但推荐）
- [ ] 描述使用动词开头
- [ ] 描述不超过50字符
- [ ] 不相关变更已拆分
- [ ] 复杂变更有详细说明
- [ ] 相关issue已关联
- [ ] 无 "各种修复" 类模糊描述

无法全部确认？停下。修正commit message。

## 最终规则

```
git commit → message必须符合模板
否则 → 不符合规范，不能提交
```

未经用户明确许可，无例外。

## 用户/团队约定优先

**本规范是默认标准，不是强制命令。**

如果用户明确指示：
- "我的团队有不同的commit规范，按那个来"
- "这是个人项目，随便写就行"
- "我们用squash-merge，feature branch可以放松"

**必须遵守用户指令。** 用户有最终决定权。

**判断标准：**
- "团队leader说..." → 需要用户确认才能生效
- 用户直接说"按我们的规矩来" → 立即生效
- 模糊指令 → 遵守本规范，同时询问用户

## Squash-Merge 工作流

如果团队明确使用 squash-merge workflow（feature branch → squash → main）：

**feature branch interim commits:**
- 可以使用简化格式：`类型: 描述`（无需严格模板）
- 仍需遵守原子提交原则（不相关变更分开）
- 保持基本的可读性

**最终 squash commit:**
- 必须使用完整模板：`类型(范围): 描述 + 详细说明`
- 这是进入主分支的永久记录

**前提条件：**
- 用户明确说明使用squash-merge workflow
- 有可靠的流程保证最终squash commit质量
- 不能用"之后会squash"作为跳过规范的借口（除非用户明确授权）