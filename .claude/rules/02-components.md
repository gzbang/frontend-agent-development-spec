# 组件规范

## SFC 文件结构顺序

Vue 单文件组件必须按以下顺序排列：

```vue
<script setup lang="ts">
// 1. Vue 核心导入
import { ref, computed, onMounted } from 'vue'
// 2. 第三方库导入
import { useRouter } from 'vue-router'
// 3. 内部模块导入（store、composables、utils）
import { useUserStore } from '@/stores/user'
import { useScreen } from '@/composables/useScreen'
// 4. 组件导入
import AppCard from '@/components/AppCard.vue'
// 5. 类型导入
import type { UserInfo } from '@/types/type-user'

// 6. Props 定义
const props = defineProps<{
  userId: string
  isAdmin?: boolean
}>()

// 7. Emits 定义
const emit = defineEmits<{
  'user-updated': [user: UserInfo]
}>()

// 8. 响应式状态
const loading = ref(false)
const userData = ref<UserInfo | null>(null)

// 9. Computed 属性
const displayName = computed(() => userData.value?.name ?? '未知用户')

// 10. Methods
const fetchUser = async () => {
  loading.value = true
  try {
    userData.value = await getUserById(props.userId)
  } catch (error) {
    console.error('获取用户信息失败:', error)
  } finally {
    loading.value = false
  }
}

// 11. 生命周期
onMounted(() => {
  fetchUser()
})
</script>

<template>
  <div class="user-profile">
    <!-- 模板内容 -->
  </div>
</template>

<style lang="scss" scoped>
.user-profile {
  // 样式
}
</style>
```

---

## Props 规范

```typescript
// ✅ 使用 TypeScript 泛型语法（推荐）
const props = defineProps<{
  title: string
  count?: number          // 可选用 ?
  items: string[]
  config?: {
    size: 'sm' | 'md' | 'lg'
    color?: string
  }
}>()

// ✅ 需要默认值时使用 withDefaults
const props = withDefaults(defineProps<{
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
  placeholder?: string
}>(), {
  size: 'md',
  disabled: false,
  placeholder: '请输入',
})

// ❌ 避免使用 runtime props（字符串形式）
const props = defineProps(['title', 'count'])
```

---

## Emits 规范

```typescript
// ✅ 使用 TypeScript 泛型语法
const emit = defineEmits<{
  'update:modelValue': [value: string]    // v-model 支持
  'nav-click': [item: NavItem]
  'close': []                             // 无参数
}>()

// 触发事件
emit('nav-click', navItem)
emit('update:modelValue', newValue)
emit('close')
```

---

## Composable 规范

```typescript
// composables/useWindowResize.ts
import { ref, onMounted, onUnmounted } from 'vue'

export const useWindowResize = () => {
  const screenWidth = ref(window.innerWidth)

  const onResize = () => {
    screenWidth.value = window.innerWidth
  }

  onMounted(() => window.addEventListener('resize', onResize))
  onUnmounted(() => window.removeEventListener('resize', onResize))

  return { screenWidth }
}

// 使用
const { screenWidth } = useWindowResize()
const isMobile = computed(() => screenWidth.value <= 1100)
```

规则：
- 文件名 `useXxx.ts`，函数名 `useXxx`
- 必须在 `onMounted` / `onUnmounted` 中处理副作用的注册和清理
- 返回对象而非单值（便于扩展）

---

## 组件复用层级

| 层级 | 目录 | 说明 |
|------|------|------|
| 基础组件 | `src/components/` | 无业务逻辑，高度复用 |
| 业务组件 | `src/views/[module]/components/` | 特定业务模块的组件 |
| 页面组件 | `src/views/` | 路由对应的页面 |
| 布局组件 | `src/layouts/` | 页面整体布局框架 |

---

## 模板规范

```vue
<template>
  <!-- ✅ 单根元素 -->
  <div class="page-wrapper">

    <!-- ✅ 条件渲染：v-if 优先于 v-show（除非有频繁切换需求） -->
    <AppLoader v-if="loading" />
    <UserList v-else :items="users" />

    <!-- ✅ 列表渲染：必须提供 :key，不用 index（除无序静态列表） -->
    <UserCard
      v-for="user in userList"
      :key="user.id"
      :user="user"
      @click="handleCardClick(user)"
    />

    <!-- ✅ 多属性时每行一个，最后一个属性后的 > 另起一行 -->
    <OButton
      type="primary"
      size="md"
      :disabled="isSubmitting"
      @click="handleSubmit"
    >
      提交
    </OButton>
  </div>
</template>
```

---

## 禁止事项

- 禁止在 `<template>` 中直接写业务逻辑，抽取为 computed 或 method
- 禁止组件超过 400 行（考虑拆分）
- 禁止同一元素上同时使用 `v-if` 和 `v-for`（用 computed 过滤）
- 禁止直接修改 props（通过 emit 通知父组件）
- 禁止使用 `<style>` 不加 `scoped`（全局样式除外，需注释说明）
