# 前端开发规范 · Claude 工作指南

本文件为 Claude Code 在前端项目中工作时的核心规范，基于 openEuler Portal 项目的实际工程实践总结而来。

---

## 技术栈

| 类别 | 技术选型 |
|------|---------|
| 前端框架 | Vue 3 (Composition API + `<script setup>`) |
| 语言 | TypeScript（严格模式） |
| 构建工具 | Vite / VitePress |
| 状态管理 | Pinia |
| HTTP 请求 | axios（封装实例） |
| CSS 预处理器 | SCSS |
| 包管理器 | **pnpm**（不使用 npm / yarn） |
| 代码检查 | ESLint + Prettier |
| Git Hooks | Husky + lint-staged |

---

## 目录结构规范

```
src/
├── api/           # 接口请求（按业务模块拆分，如 api-user.ts）
├── assets/        # 静态资源（图片、字体等）
├── components/    # 通用组件（PascalCase 命名）
├── composables/   # 组合式函数（use 前缀，如 useScreen.ts）
├── directive/     # 自定义指令
├── i18n/          # 国际化翻译文件（按模块拆分）
├── layouts/       # 布局组件
├── router/        # 路由配置
├── stores/        # Pinia 状态管理（按业务模块拆分）
├── types/         # TypeScript 类型定义（type-xxx.ts）
├── utils/         # 工具函数
└── views/         # 页面级组件（对应路由页面）
```

---

## 快速规范索引

- 命名约定 → `.claude/rules/01-naming.md`
- 组件规范 → `.claude/rules/02-components.md`
- TypeScript 规范 → `.claude/rules/03-typescript.md`
- API 与状态管理 → `.claude/rules/04-api-and-state.md`
- 样式规范 → `.claude/rules/05-styling.md`
- Git 工作流 → `.claude/rules/06-git.md`

---

## 强制要求（所有任务必须遵守）

1. **包管理器**：只使用 `pnpm`，禁止使用 `npm install` 或 `yarn add`
2. **类型安全**：所有新代码必须有 TypeScript 类型，禁止 `any`（特殊情况需注释说明）
3. **组件格式**：Vue SFC 使用 `<script setup lang="ts">`，不使用 Options API
4. **错误处理**：异步操作必须使用 `try/catch`
5. **代码检查**：提交前执行 `pnpm lint`，确保零错误
6. **样式隔离**：组件样式使用 `<style lang="scss" scoped>`
7. **不修改规范**：不得在未经确认的情况下修改 ESLint / Prettier 配置

---

## 常用命令

```bash
pnpm dev          # 启动开发服务器
pnpm build        # 生产构建
pnpm lint         # ESLint 检查
pnpm fix          # ESLint 自动修复
pnpm slint        # StyleLint 检查并修复
```

---

## 重要路径别名

```typescript
'@/*'   → 'src/*'       // 主源码目录
```
