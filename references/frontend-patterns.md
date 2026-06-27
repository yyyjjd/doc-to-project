# Frontend Patterns

## 1. 入口文件 (main.js)

```javascript
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import ElementPlus from 'element-plus'
import 'element-plus/dist/main.css'
import App from './App.vue'
import router from './router'

const app = createApp(App)
app.use(createPinia())
app.use(router)
app.use(ElementPlus)
app.mount('#app')
```

## 2. Vite 配置 (vite.config.js)

```javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  server: {
    port: 5173,
    proxy: {
      '/api': { target: 'http://localhost:3000', changeOrigin: true },
    },
  },
})
```

## 3. Axios 实例 + Token 刷新拦截器 (api/index.js)

```javascript
import axios from 'axios'
import { ElMessage } from 'element-plus'

const api = axios.create({ baseURL: '/api', timeout: 15000 })

api.interceptors.request.use(config => {
  const token = localStorage.getItem('token')
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
})

let isRefreshing = false
let refreshQueue = []

api.interceptors.response.use(
  res => res,
  async error => {
    const { response, config } = error
    if (!response) { ElMessage.error('网络连接失败'); return Promise.reject(error) }
    const { status } = response
    if (status === 401 && !config._retry
        && !config.url.includes('/auth/refresh')
        && !config.url.includes('/auth/login')) {
      if (isRefreshing) {
        return new Promise(resolve => {
          refreshQueue.push(token => {
            config.headers.Authorization = `Bearer ${token}`
            resolve(api(config))
          })
        })
      }
      config._retry = true; isRefreshing = true
      try {
        const { data } = await axios.post('/api/auth/refresh', {}, {
          headers: { Authorization: `Bearer ${localStorage.getItem('token')}` }
        })
        const newToken = data.data?.token
        if (newToken) {
          localStorage.setItem('token', newToken)
          refreshQueue.forEach(cb => cb(newToken))
          refreshQueue = []
          config.headers.Authorization = `Bearer ${newToken}`
          return api(config)
        }
      } catch {
        refreshQueue = []; localStorage.removeItem('token'); window.location.href = '/login'
      } finally { isRefreshing = false }
    }
    if (status === 429) ElMessage.warning('操作过于频繁，请稍后再试')
    else ElMessage.error(response.data?.message || '请求失败')
    return Promise.reject(error)
  }
)
export default api
```

## 4. 每个实体一个 API 文件 (api/[entity].js)

```javascript
import api from './index'
export default {
  getList: (params) => api.get('/entity', { params }),
  getDetail: (id) => api.get(`/entity/${id}`),
  create: (data) => api.post('/entity', data),
  update: (id, data) => api.put(`/entity/${id}`, data),
  delete: (id) => api.delete(`/entity/${id}`),
}
```

## 5. 路由配置 + 导航守卫 (router/index.js)

```javascript
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  { path: '/', name: 'Home', component: () => import('../views/Home.vue') },
  { path: '/login', name: 'Login', component: () => import('../views/Login.vue'), meta: { guest: true } },
  { path: '/register', name: 'Register', component: () => import('../views/Register.vue'), meta: { guest: true } },
  // ... 从 Phase 1 的页面路由列表填充
  { path: '/profile', name: 'Profile', component: () => import('../views/Profile.vue'), meta: { auth: true } },
  { path: '/:pathMatch(.*)*', name: 'NotFound', component: () => import('../views/NotFound.vue') },
]

const router = createRouter({ history: createWebHistory(), routes })

router.beforeEach((to, from, next) => {
  const token = localStorage.getItem('token')
  const user = JSON.parse(localStorage.getItem('user') || '{}')
  if (to.meta.auth && !token) return next('/login')
  if (to.meta.admin && user.role !== 'admin') return next('/')
  if (to.meta.guest && token) return next('/')
  document.title = `${to.name} - 项目名`
  next()
})
export default router
```

## 6. Pinia 用户 Store (stores/user.js)

```javascript
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import authApi from '../api/auth'

export const useUserStore = defineStore('user', () => {
  const token = ref(localStorage.getItem('token') || '')
  const user = ref(JSON.parse(localStorage.getItem('user') || 'null'))
  const isLoggedIn = computed(() => !!token.value)

  async function login(email, password) {
    const { data } = await authApi.login({ email, password })
    token.value = data.data.token
    user.value = data.data.user
    localStorage.setItem('token', data.data.token)
    localStorage.setItem('user', JSON.stringify(data.data.user))
  }

  async function logout() {
    try { await authApi.logout() } catch {}
    token.value = ''; user.value = null
    localStorage.removeItem('token'); localStorage.removeItem('user')
  }

  return { token, user, isLoggedIn, login, logout }
})
```

## 7. 页面组件模板

### 列表页（卡片网格 + 分页 + 过滤排序）

使用 `<el-row>` + `<el-card>` + `<el-pagination>` + `v-loading`，`onMounted` 调用 `getList`。

### 详情页（字段展示 + 元信息）

展示实体的核心字段和关联数据，根据文档描述的字段类型选择渲染方式（纯文本用 `{{ }}`，富文本用 `v-html` + DOMPurify）。

### 表单页（创建/编辑复用）

使用 `<el-form>` + `rules` 校验 + `reactive` 表单，通过 `route.params.id` 判断编辑模式，`router.push` 回列表页。

### 错误边界组件

使用 `onErrorCaptured` 捕获子组件异常，展示降级 UI。
