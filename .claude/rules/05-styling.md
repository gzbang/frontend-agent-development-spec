# 样式规范

## 样式文件组织

```
src/assets/styles/
├── base.scss              # 基础重置与全局样式
├── index.scss             # 主入口（按顺序导入其他样式）
├── variables.scss         # SCSS 变量（颜色、间距等）
├── mixins.scss            # SCSS 混入
├── theme-light.scss       # 浅色主题（通常为默认）
├── theme-dark.scss        # 深色主题
└── element-plus/          # UI 组件库样式覆盖
    ├── index.scss
    ├── _button.scss
    └── _input.scss
```

## CSS 变量命名规范

使用 `--[前缀]-[类型]-[名称][编号]` 格式：

```css
/* 颜色变量 */
--e-color-bg1             /* 背景色 */
--e-color-bg2
--e-color-text1           /* 文本色 */
--e-color-text4
--e-color-brand1          /* 品牌主色 */
--e-color-link1           /* 链接色 */
--e-color-border2         /* 边框色 */

/* 间距变量 */
--e-spacing-h1            /* 水平间距 */
--e-spacing-v1            /* 垂直间距 */

/* 字体大小 */
--e-font-size-h1
--e-font-size-base

/* 行高 */
--e-line-height-h1
--e-line-height-base

/* 阴影 */
--e-shadow-l1
--e-shadow-l2

/* 圆角 */
--e-radius-s
--e-radius-m
--e-radius-l
```

### 主题变量定义

```scss
// theme-light.scss（默认主题）
:root {
  --e-color-bg1: #ffffff;
  --e-color-bg2: #f5f6f8;
  --e-color-text1: #000000;
  --e-color-text4: #8d98aa;
  --e-color-brand1: #002fa7;
  --e-color-link1: #002fa7;
  --e-color-border2: #dfe1e8;
  --e-shadow-l1: 0 4px 16px 0 rgba(45, 47, 51, 0.12);
}

// theme-dark.scss
:root.dark {
  --e-color-bg1: #1d1d1f;
  --e-color-bg2: #2e2e30;
  --e-color-text1: #ffffff;
  --e-color-text4: #8d98aa;
  --e-color-brand1: #4d7cff;
  --e-color-link1: #4d7cff;
  --e-color-border2: #3d3d3f;
}
```

---

## SCSS 编写规范

### 组件样式模板

```vue
<style lang="scss" scoped>
// ✅ 使用 kebab-case 类名
.user-card {
  padding: var(--e-spacing-h4);
  background-color: var(--e-color-bg1);
  border-radius: var(--e-radius-m);
  border: 1px solid var(--e-color-border2);

  // ✅ BEM 子元素用 & 嵌套
  &__header {
    display: flex;
    align-items: center;
    margin-bottom: 12px;
  }

  &__title {
    font-size: var(--e-font-size-h5);
    color: var(--e-color-text1);
    font-weight: 500;
  }

  // ✅ BEM 修饰符
  &--active {
    border-color: var(--e-color-brand1);
  }

  // ✅ 深色主题适配（使用 CSS 变量自动适配，无需 :root.dark 嵌套）
}
</style>
```

### SCSS Mixins 使用

```scss
// mixins.scss
@mixin in-dark {
  :root.dark & {
    @content;
  }
}

@mixin hover {
  @media (hover: hover) {
    &:hover {
      @content;
    }
  }
}

@mixin respond-to($breakpoint) {
  @if $breakpoint == 'mobile' {
    @media (max-width: 767px) { @content; }
  } @else if $breakpoint == 'tablet' {
    @media (max-width: 1100px) { @content; }
  } @else if $breakpoint == 'desktop' {
    @media (min-width: 1440px) { @content; }
  }
}

// 使用方式
.nav-item {
  color: var(--e-color-text1);

  @include hover {
    color: var(--e-color-brand1);
  }

  @include in-dark {
    // 仅深色模式下生效的特殊样式（通常 CSS 变量已自动处理）
    background-image: url('../assets/bg_dark.png');
  }

  @include respond-to('mobile') {
    display: none;
  }
}
```

---

## 响应式断点规范

| 断点名 | 宽度 | 说明 |
|--------|------|------|
| mobile | ≤ 767px | 手机端 |
| tablet | ≤ 1100px | 平板 / 小屏笔记本 |
| desktop | ≥ 1440px | 大屏 |

```scss
// ✅ 优先使用 CSS 变量和弹性布局，减少媒体查询
// ✅ 断点使用 mixin，不要硬编码数字
@include respond-to('mobile') {
  .app-header { padding: 0 16px; }
}

// ❌ 避免
@media (max-width: 768px) {  // 不统一的断点
  .app-header { padding: 0 16px; }
}
```

---

## 主题切换规范

```typescript
// ✅ 通过切换 :root class 来切换主题
document.documentElement.classList.toggle('dark')

// ✅ 组件中监听主题变化
const { theme } = storeToRefs(useCommonStore())
watch(theme, (newTheme) => {
  document.documentElement.className = newTheme
})
```

```scss
// ✅ 优先使用 CSS 变量（自动适配主题）
.card {
  background: var(--e-color-bg1);   // 自动在亮/暗主题间切换
  color: var(--e-color-text1);
}

// ❌ 避免硬编码颜色
.card {
  background: #ffffff;
  color: #000000;
}
```

---

## 深度选择器

```scss
// ✅ 覆盖第三方组件样式时使用 :deep()
.my-form {
  :deep(.el-input__inner) {
    border-radius: var(--e-radius-s);
  }
}

// ❌ 避免不加作用域的全局样式修改
.el-input__inner {
  border-radius: 4px;
}
```

---

## 禁止事项

- 禁止使用内联样式（`style="..."`)，特殊动态样式除外（如动态宽度）
- 禁止硬编码颜色值，统一使用 CSS 变量
- 禁止 `!important`，通过提高选择器优先级解决
- 禁止超过 3 层的 SCSS 嵌套
- 全局 `<style>` 块必须添加注释说明原因
