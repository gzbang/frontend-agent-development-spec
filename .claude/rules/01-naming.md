# 命名规范

## 命名形式定义

| 形式 | 格式 | 示例 |
|------|------|------|
| camelCase | 小驼峰 | `getUserName` |
| PascalCase | 大驼峰 | `UserProfile` |
| kebab-case | 短横线 | `user-profile` |
| SCREAMING_SNAKE_CASE | 全大写下划线 | `MAX_RETRY_COUNT` |

---

## 文件与目录命名

| 类型 | 规范 | 示例 |
|------|------|------|
| **文件夹** | kebab-case | `user-management/` |
| **Vue SFC** | PascalCase | `AppHeader.vue`, `UserCard.vue` |
| **TypeScript 文件** | kebab-case | `api-user.ts`, `use-screen.ts` |
| **样式文件** | kebab-case | `base.scss`, `theme-dark.scss` |
| **类型定义文件** | `type-` 前缀 + kebab-case | `type-user.ts`, `type-download.ts` |
| **API 文件** | `api-` 前缀 + kebab-case | `api-cve.ts`, `api-security.ts` |
| **Composable 文件** | `use` 前缀 + camelCase | `useScreen.ts`, `useWindowResize.ts` |
| **Store 文件** | camelCase | `common.ts`, `userStore.ts` |

### 静态资源命名

格式：`[name]_[theme]_[language].ext`

```
homeBanner_light_zh.png   ✅
logo_dark_en.svg          ✅
banner_light_ru.jpg       ✅
```

---

## 代码命名

### 变量 / 常量
```typescript
// 普通变量：camelCase
const userName = 'Alice'
const isLoading = ref(false)

// 布尔值：is / has / can 前缀
const isVisible = ref(true)
const hasPermission = computed(() => ...)
const canSubmit = computed(() => ...)

// 常量：SCREAMING_SNAKE_CASE
const MAX_RETRY_COUNT = 3
const API_BASE_URL = '/api'
```

### 函数 / 方法
```typescript
// 动词开头，动宾结构
const getUserList = () => {}
const fetchSecurityData = async () => {}
const handleSubmit = () => {}
const formatDate = (date: string) => {}

// 布尔返回值：is / has / check 前缀
const isValidEmail = (email: string): boolean => {}
const hasPermission = (role: string): boolean => {}
```

### 组件
```typescript
// 在模板中：PascalCase（非自闭合用自闭合标签）
<AppHeader />
<UserCard :user="user" />
<OButton type="primary">提交</OButton>

// defineProps 中：camelCase
const props = defineProps<{
  userName: string
  isActive: boolean
}>()

// emit 事件：kebab-case
const emit = defineEmits<{
  'nav-click': [item: NavItem]
  'update:modelValue': [value: string]
}>()
```

### CSS 类名
```scss
// kebab-case
.app-header { }
.user-card { }
.nav-item { }
.nav-item--active { }    // BEM 修饰符
.nav-item__link { }      // BEM 子元素
```

### Icon 导入
```typescript
// Icon 组件必须加 Icon 前缀
import IconDownload from '~icons/app/download'
import IconSearch from '~icons/app/search'
```

---

## 禁止事项

- 禁止单字母变量名（循环索引 `i`, `j`, `k` 除外）
- 禁止使用无意义的命名：`data`, `info`, `temp`, `res2`, `obj1`
- 禁止拼音命名：`yonghu`, `liebiao`
- 禁止 Vue SFC 文件使用 kebab-case：`app-header.vue` ❌
