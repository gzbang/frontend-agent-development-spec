# TypeScript 规范

## 基本要求

- 所有文件使用 `.ts` / `.vue` 扩展名，**不使用** `.js`
- 启用严格模式（`tsconfig.json` 中 `"strict": true`）
- 禁止使用 `any`，特殊情况必须添加注释说明原因

---

## 类型定义规范

### 类型文件组织

```
src/types/
├── type-user.ts        # 用户相关类型
├── type-download.ts    # 下载相关类型
├── type-cve.ts         # CVE 相关类型
├── type-common.ts      # 通用类型
└── index.ts            # 统一导出
```

### 接口 vs 类型别名

```typescript
// ✅ 对象结构使用 interface
interface UserInfo {
  id: string
  name: string
  email: string
  role: 'admin' | 'user'
  createdAt: string
}

// ✅ 联合类型、工具类型使用 type
type Theme = 'light' | 'dark'
type ApiResponse<T> = {
  code: number
  data: T
  message: string
}
type Optional<T> = T | undefined

// ✅ 继承扩展使用 interface extends
interface AdminUser extends UserInfo {
  permissions: string[]
}
```

### 泛型命名

```typescript
// 单个泛型参数：T
function identity<T>(value: T): T { return value }

// 多个泛型参数：使用语义化名称
function createMap<TKey, TValue>(pairs: [TKey, TValue][]): Map<TKey, TValue> {}

// API 响应泛型
interface PageData<T> {
  list: T[]
  total: number
  page: number
  pageSize: number
}
```

---

## 常用类型模式

### Props 类型

```typescript
// ✅ 推荐：直接在 defineProps 中定义
const props = defineProps<{
  userId: string
  config?: UserConfig
}>()

// ✅ 复杂 Props 抽取为独立 interface
interface CardProps {
  title: string
  description?: string
  tags: string[]
  onClick?: (id: string) => void
}
const props = defineProps<CardProps>()
```

### API 类型

```typescript
// types/type-user.ts

// 请求参数类型：QueryT 后缀
export interface UserListQueryT {
  page: number
  pageSize: number
  keyword?: string
  role?: 'admin' | 'user'
}

// 响应数据类型：T 后缀
export interface UserItemT {
  id: string
  name: string
  email: string
  createdAt: string
}

// 列表响应：ListT 后缀
export interface UserListT {
  list: UserItemT[]
  total: number
}

// 详情响应：DetailT 后缀
export interface UserDetailT extends UserItemT {
  permissions: string[]
  profile: UserProfileT
}
```

### Ref 类型标注

```typescript
// 基础类型自动推导，无需标注
const count = ref(0)
const name = ref('')

// 复杂类型需要显式标注
const user = ref<UserInfo | null>(null)
const list = ref<UserItem[]>([])

// ✅ 使用 Ref 类型
import type { Ref } from 'vue'
const loading: Ref<boolean> = ref(false)
```

---

## 枚举替代方案

```typescript
// ❌ 避免使用 enum（运行时有额外开销）
enum Status { Active, Inactive }

// ✅ 使用 const object + 类型
const STATUS = {
  ACTIVE: 'active',
  INACTIVE: 'inactive',
} as const

type StatusType = typeof STATUS[keyof typeof STATUS]
// => 'active' | 'inactive'
```

---

## 非空断言

```typescript
// ❌ 避免随意使用非空断言
const name = user!.name

// ✅ 使用可选链 + 空值合并
const name = user?.name ?? '未知'

// ✅ 提前检查
if (!user) return
const name = user.name
```

---

## JSDoc 注释规范

函数和方法必须添加 JSDoc 注释，特别是公共 API：

```typescript
/**
 * 获取用户列表
 * @param {UserListQueryT} params 查询参数
 * @returns {Promise<UserListT>} 用户列表数据
 */
export async function getUserList(params: UserListQueryT): Promise<UserListT> {
  return request.post('/api/users', params).then((res) => res.data)
}

/**
 * 格式化日期
 * @param {string | number} date 日期字符串或时间戳
 * @param {string} [format='YYYY-MM-DD'] 格式化模板
 * @returns {string} 格式化后的日期字符串
 */
export function formatDate(date: string | number, format = 'YYYY-MM-DD'): string {
  return dayjs(date).format(format)
}
```

---

## 禁止事项

```typescript
// ❌ 禁止 any（需注释说明时除外）
const data: any = {}

// ❌ 禁止 @ts-ignore（应修复类型错误）
// @ts-ignore
const result = badFunction()

// ❌ 禁止空 catch
try {
  await fetchData()
} catch {} // 必须处理或 console.error

// ❌ 禁止类型断言绕过类型检查
const user = {} as UserInfo
```
