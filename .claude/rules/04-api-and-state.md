# API 与状态管理规范

## API 模块规范

### 文件组织

```
src/api/
├── api-user.ts        # 用户相关接口
├── api-cve.ts         # CVE 相关接口
├── api-security.ts    # 安全公告接口
├── api-search.ts      # 搜索接口
└── index.ts           # 统一导出（可选）
```

命名规则：`api-[模块名].ts`

### axios 实例配置

```typescript
// src/utils/request.ts
import axios from 'axios'
import type { AxiosInstance, AxiosRequestConfig, AxiosResponse } from 'axios'

const request: AxiosInstance = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 30000,
  headers: { 'Content-Type': 'application/json' },
})

// 请求拦截器
request.interceptors.request.use(
  (config) => {
    // 添加 token 等认证信息
    const token = localStorage.getItem('token')
    if (token) {
      config.headers.Authorization = `Bearer ${token}`
    }
    return config
  },
  (error) => Promise.reject(error)
)

// 响应拦截器
request.interceptors.response.use(
  (response: AxiosResponse) => response,
  (error) => {
    // 统一错误处理
    console.error('请求错误:', error.response?.data?.message ?? error.message)
    return Promise.reject(error)
  }
)

export default request
```

### API 函数编写规范

```typescript
// src/api/api-user.ts
import request from '@/utils/request'
import type { AxiosResponse } from 'axios'
import type { UserListQueryT, UserListT, UserDetailT } from '@/types/type-user'

/**
 * 获取用户列表
 * @param {UserListQueryT} params 列表查询参数
 * @returns {Promise<UserListT>} 用户列表
 */
export function getUserList(params: UserListQueryT): Promise<UserListT> {
  return request
    .post('/api/user/list', params)
    .then((res: AxiosResponse) => res.data.result)
}

/**
 * 获取用户详情
 * @param {string} userId 用户 ID
 * @returns {Promise<UserDetailT>} 用户详情
 */
export function getUserDetail(userId: string): Promise<UserDetailT> {
  return request
    .get(`/api/user/${userId}`)
    .then((res: AxiosResponse) => res.data.result)
}

/**
 * 更新用户信息
 * @param {string} userId 用户 ID
 * @param {Partial<UserDetailT>} data 更新数据
 * @returns {Promise<void>}
 */
export function updateUser(
  userId: string,
  data: Partial<UserDetailT>
): Promise<void> {
  return request
    .put(`/api/user/${userId}`, data)
    .then((res: AxiosResponse) => res.data)
}
```

### 调用规范

```typescript
// ✅ 组件中调用 API（必须用 try/catch）
const fetchUserData = async () => {
  loading.value = true
  try {
    const data = await getUserList(queryParams.value)
    userList.value = data.list
    total.value = data.total
  } catch (error) {
    console.error('获取用户列表失败:', error)
    // 可选：显示错误提示
  } finally {
    loading.value = false
  }
}

// ❌ 禁止不处理错误
const data = await getUserList(params)  // 无 try/catch
```

---

## Pinia 状态管理规范

### Store 文件组织

```
src/stores/
├── common.ts      # 全局通用状态（主题、语言等）
├── user.ts        # 用户状态（登录信息、权限等）
├── search.ts      # 搜索相关状态
└── download.ts    # 下载相关状态
```

### Store 编写规范

```typescript
// src/stores/user.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import { getUserDetail } from '@/api/api-user'
import type { UserInfo } from '@/types/type-user'

// ✅ 使用 Setup Store（Composition API 风格）
export const useUserStore = defineStore('user', () => {
  // State
  const userInfo = ref<UserInfo | null>(null)
  const isLoggedIn = ref(false)

  // Getters（computed）
  const userName = computed(() => userInfo.value?.name ?? '未登录')
  const isAdmin = computed(() => userInfo.value?.role === 'admin')

  // Actions
  const fetchUserInfo = async (userId: string) => {
    try {
      userInfo.value = await getUserDetail(userId)
      isLoggedIn.value = true
    } catch (error) {
      console.error('获取用户信息失败:', error)
      isLoggedIn.value = false
    }
  }

  const logout = () => {
    userInfo.value = null
    isLoggedIn.value = false
  }

  return {
    userInfo,
    isLoggedIn,
    userName,
    isAdmin,
    fetchUserInfo,
    logout,
  }
})
```

### Store 使用规范

```typescript
// ✅ 在组件中使用
import { useUserStore } from '@/stores/user'
import { storeToRefs } from 'pinia'

const userStore = useUserStore()

// 解构响应式数据必须使用 storeToRefs
const { userInfo, isLoggedIn, userName } = storeToRefs(userStore)

// 方法直接解构（不需要 storeToRefs）
const { fetchUserInfo, logout } = userStore

// ❌ 直接解构会丢失响应性
const { userInfo } = userStore  // 丢失响应性！
```

### Store 命名规范

| 类型 | 命名规范 | 示例 |
|------|---------|------|
| Store ID | camelCase | `'userStore'`, `'commonStore'` |
| 使用函数 | `use` + PascalCase + `Store` | `useUserStore`, `useCommonStore` |
| State 字段 | camelCase | `userInfo`, `isLoading` |
| Getter | camelCase，描述性 | `userName`, `isAdmin` |
| Action | camelCase，动词开头 | `fetchUser`, `updateProfile` |

---

## 全局状态 vs 本地状态

```typescript
// ✅ 使用 Pinia（全局状态）
// - 多组件共享的数据
// - 需要持久化的数据
// - 跨路由保持的状态

// ✅ 使用 ref/reactive（本地状态）
// - 仅当前组件使用
// - 临时 UI 状态（loading、展开/折叠）
// - 表单数据（提交后不需要保留）
```
