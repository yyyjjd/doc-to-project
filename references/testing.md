# Testing Reference（测试策略）

> 触发条件：文档或用户提及"测试"、"质量"、"覆盖率"、"CI"、"自动化测试"时激活。

## 1. 测试基础设施

### vitest 配置

```javascript
// vitest.config.js（backend/ 和 frontend/ 各一份）
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',       // 后端用 'node'，前端用 'jsdom'
    testTimeout: 10000,
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
    },
  },
})
```

### 测试脚本（package.json）

```json
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage"
  }
}
```

## 2. 后端测试

### 认证流程测试（supertest）

```javascript
import { describe, it, expect } from 'vitest'
import request from 'supertest'
import app from '../../server'

describe('Auth API', () => {
  it('rejects registration with missing fields', async () => {
    const res = await request(app).post('/api/auth/register').send({})
    expect(res.status).toBe(400)
    expect(res.body.success).toBe(false)
  })

  it('rejects registration with invalid email', async () => {
    const res = await request(app).post('/api/auth/register').send({
      username: 'test', email: 'invalid', password: 'Test1234',
    })
    expect(res.status).toBe(400)
  })

  it('rejects registration with weak password', async () => {
    const res = await request(app).post('/api/auth/register').send({
      username: 'test', email: 'test@test.com', password: '123',
    })
    expect(res.status).toBe(400)
  })

  it('requires authentication for protected routes', async () => {
    const res = await request(app).get('/api/auth/profile')
    expect(res.status).toBe(401)
  })

  it('rejects invalid token', async () => {
    const res = await request(app)
      .get('/api/auth/profile')
      .set('Authorization', 'Bearer invalid_token')
    expect(res.status).toBe(401)
  })

  it('allows access with valid token', async () => {
    // 先注册登录拿 token
    const regRes = await request(app).post('/api/auth/register').send({
      username: 'testuser', email: 'test@test.com', password: 'Test1234',
    })
    const loginRes = await request(app).post('/api/auth/login').send({
      email: 'test@test.com', password: 'Test1234',
    })
    const token = loginRes.body.data.token
    const res = await request(app)
      .get('/api/auth/profile')
      .set('Authorization', `Bearer ${token}`)
    expect(res.status).toBe(200)
    expect(res.body.data.username).toBe('testuser')
  })
})
```

### XSS 清洗测试

```javascript
describe('XSS Sanitization', () => {
  it('strips script tags from title', async () => {
    const res = await request(app)
      .post('/api/entities')
      .set('Authorization', `Bearer ${token}`)
      .send({ title: '<script>alert(1)</script>Hello', description: 'test' })
    expect(res.body.data.title).not.toContain('<script>')
    expect(res.body.data.title).toContain('Hello')
  })

  it('strips img onerror from description', async () => {
    const res = await request(app)
      .post('/api/entities')
      .set('Authorization', `Bearer ${token}`)
      .send({ title: 'Test', description: '<img src=x onerror=alert(1)>Safe text' })
    expect(res.body.data.description).not.toContain('onerror')
    expect(res.body.data.description).toContain('Safe text')
  })

  it('preserves plain text', async () => {
    const res = await request(app)
      .post('/api/entities')
      .set('Authorization', `Bearer ${token}`)
      .send({ title: 'Normal Title', description: 'Normal description with 中文' })
    expect(res.body.data.title).toBe('Normal Title')
  })
})
```

### CRUD 路由测试模式

```javascript
describe('Entity CRUD', () => {
  let entityId

  it('creates entity', async () => {
    const res = await request(app)
      .post('/api/entities')
      .set('Authorization', `Bearer ${token}`)
      .send({ title: 'Test Entity', description: 'A test entity' })
    expect(res.status).toBe(200)
    expect(res.body.data.id).toBeDefined()
    entityId = res.body.data.id
  })

  it('lists entities with pagination', async () => {
    const res = await request(app).get('/api/entities?page=1&pageSize=10')
    expect(res.body.data.items).toBeInstanceOf(Array)
    expect(res.body.data.pagination.total).toBeGreaterThan(0)
  })

  it('updates entity (owner only)', async () => {
    const res = await request(app)
      .put(`/api/entities/${entityId}`)
      .set('Authorization', `Bearer ${token}`)
      .send({ title: 'Updated Title' })
    expect(res.status).toBe(200)
  })

  it('deletes entity (owner only)', async () => {
    const res = await request(app)
      .delete(`/api/entities/${entityId}`)
      .set('Authorization', `Bearer ${token}`)
    expect(res.status).toBe(200)
  })
})
```

## 3. 前端测试

### Pinia Store 测试（vi.mock 模拟 API）

```javascript
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { setActivePinia, createPinia } from 'pinia'

// Mock API 必须在 import store 之前声明
vi.mock('../../api/auth', () => ({
  default: {
    login: vi.fn().mockResolvedValue({
      data: { data: { token: 'test-token', user: { id: 1, username: 'test', role: 'user' } } }
    }),
    logout: vi.fn().mockResolvedValue({ success: true }),
  },
}))

describe('User Store', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
    localStorage.clear()
  })

  it('login stores token and user', async () => {
    const { useUserStore } = await import('../../stores/user')
    const store = useUserStore()
    await store.login('test@test.com', 'Test1234')
    expect(store.token).toBe('test-token')
    expect(store.user).toEqual({ id: 1, username: 'test', role: 'user' })
    expect(store.isLoggedIn).toBe(true)
    expect(localStorage.getItem('token')).toBe('test-token')
  })

  it('logout clears state even if API fails', async () => {
    const authApi = (await import('../../api/auth')).default
    authApi.logout.mockRejectedValueOnce(new Error('Network'))
    const { useUserStore } = await import('../../stores/user')
    const store = useUserStore()
    await store.login('test@test.com', 'Test1234')
    await store.logout()
    expect(store.token).toBe('')
    expect(store.user).toBeNull()
  })
})
```

### 路由守卫测试（DummyComponent + createMemoryHistory）

```javascript
import { describe, it, expect, beforeEach } from 'vitest'
import { defineComponent, h } from 'vue'
import { createRouter, createMemoryHistory } from 'vue-router'
import { createPinia, setActivePinia } from 'pinia'

const DummyComponent = defineComponent({ render: () => h('div', 'dummy') })

function createTestRouter() {
  return createRouter({
    history: createMemoryHistory(),
    routes: [
      { path: '/', name: 'Home', component: DummyComponent },
      { path: '/login', name: 'Login', component: DummyComponent, meta: { guest: true } },
      { path: '/create', name: 'Create', component: DummyComponent, meta: { auth: true } },
      { path: '/admin', name: 'Admin', component: DummyComponent, meta: { auth: true, admin: true } },
    ],
  })
}

describe('Router Guards', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
    localStorage.clear()
  })

  it('redirects unauthenticated user to login', async () => {
    const router = createTestRouter()
    router.beforeEach((to, from, next) => {
      const token = localStorage.getItem('token')
      if (to.meta.auth && !token) return next('/login')
      next()
    })
    await router.push('/create')
    await router.isReady()
    expect(router.currentRoute.value.path).toBe('/login')
  })

  it('redirects non-admin from admin page', async () => {
    localStorage.setItem('token', 'valid-token')
    localStorage.setItem('user', JSON.stringify({ role: 'user' }))
    const router = createTestRouter()
    router.beforeEach((to, from, next) => {
      const token = localStorage.getItem('token')
      const u = JSON.parse(localStorage.getItem('user') || '{}')
      if (to.meta.auth && !token) return next('/login')
      if (to.meta.admin && u.role !== 'admin') return next('/')
      next()
    })
    await router.push('/admin')
    await router.isReady()
    expect(router.currentRoute.value.path).toBe('/')
  })
})
```

## 4. 常见陷阱

1. **Store 异步方法必须 await** — `await store.logout()` 而非 `store.logout()`
2. **路由守卫测试必须用 DummyComponent + createMemoryHistory** — 懒加载组件在 jsdom 中会超时
3. **`vi.mock` 必须在 `import` 之前声明** — 顶层提升机制
4. **需要数据库的后端测试** — 要么确保测试 DB 可用，要么 mock DB 层
5. **测试隔离** — `beforeEach` 必须清空 localStorage、重置 Pinia、恢复 mock
6. **密码校验** — 前端规则和后端规则要分别测试
