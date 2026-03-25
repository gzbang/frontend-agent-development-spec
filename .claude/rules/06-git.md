# Git 工作流规范

## Commit 消息规范

遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范。

### 格式

```
<type>(<scope>): <subject>

[body]

[footer]
```

### Type 类型

| Type | 说明 |
|------|------|
| `feat` | 新功能 |
| `fix` | Bug 修复 |
| `refactor` | 代码重构（非新功能、非 Bug） |
| `style` | 代码格式调整（不影响逻辑） |
| `docs` | 文档变更 |
| `test` | 测试相关 |
| `chore` | 构建配置、依赖更新等 |
| `perf` | 性能优化 |
| `revert` | 回滚提交 |

### Scope 范围（可选）

使用模块名或功能名：`user`, `cve`, `security`, `header`, `download` 等

### 示例

```bash
# ✅ 新功能
feat(user): add user profile edit page

# ✅ Bug 修复
fix(cve): fix pagination not reset on filter change

# ✅ 样式调整
style(header): adjust nav item spacing on mobile

# ✅ 重构
refactor(api): extract common request error handling

# ✅ 依赖更新
chore: upgrade axios to 1.8.2

# ✅ 中文（团队内部项目可用中文）
feat(user): 新增用户详情页
fix(security): 修复安全公告列表分页错误
```

---

## 分支策略

```
main           # 主分支，与生产环境一致
develop        # 开发分支，集成测试
feature/xxx    # 功能开发分支（从 develop 分出）
fix/xxx        # Bug 修复分支
hotfix/xxx     # 紧急修复（从 main 分出）
release/x.x.x  # 发布分支
```

### 分支命名规范

```bash
feature/add-user-profile        # 新功能
fix/cve-pagination-bug          # Bug 修复
refactor/api-error-handling     # 重构
hotfix/login-token-expired      # 紧急修复
```

---

## 提交前检查流程

```bash
# 1. 暂存需要提交的文件
git add src/components/UserCard.vue

# 2. 执行代码检查（husky pre-commit hook 会自动执行）
pnpm lint

# 3. 样式检查（如修改了 .scss / .vue 样式）
pnpm slint

# 4. 确认无错误后提交
git commit -m "feat(user): add user card component"
```

### husky pre-commit 配置

```bash
# .husky/pre-commit
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

pnpm lint-staged
```

### lint-staged 配置（package.json）

```json
{
  "lint-staged": {
    "src/**/*.{js,ts,vue,jsx,tsx}": ["pnpm lint"],
    "src/**/*.{vue,scss}": ["pnpm slint"]
  }
}
```

---

## Pull Request 规范

### PR 标题格式

与 Commit 消息规范一致：
```
feat(user): add user profile edit page
fix(cve): fix pagination not reset on filter change
```

### PR 描述模板

```markdown
## 变更内容

简要描述本次 PR 的改动。

## 变更类型

- [ ] 新功能
- [ ] Bug 修复
- [ ] 代码重构
- [ ] 文档更新
- [ ] 样式调整

## 测试

- [ ] 本地测试通过
- [ ] lint 检查通过

## 相关 Issue

Closes #xxx
```

### PR 规则

- PR 标题必须遵循 Conventional Commits 规范
- 每个 PR 只做一件事，避免混合多个功能
- PR 描述必须说明改动原因和影响范围
- 大型功能必须拆分为多个小 PR
- 合并前必须通过 CI 检查

---

## 禁止事项

- 禁止直接向 `main` 分支推送（通过 PR 合并）
- 禁止 `git push --force`（紧急情况需团队审批）
- 禁止在 commit 中包含 console.log / debugger（lint 规则会检查）
- 禁止提交构建产物（`dist/`, `node_modules/`）
- 禁止提交敏感信息（密钥、密码、token）

---

## .gitignore 规范

```gitignore
# 依赖
node_modules/
.pnpm-store/

# 构建产物
dist/
.vitepress/dist/
.vitepress/cache/

# 环境变量（敏感信息）
.env.local
.env.*.local

# IDE
.vscode/settings.json
.idea/
*.swp

# 系统文件
.DS_Store
Thumbs.db

# 日志
*.log
npm-debug.log*
```
