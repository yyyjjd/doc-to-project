# Security Reference（安全加固）

> 触发条件：文档或用户提及"安全"、"防注入"、"权限"、"加密"、"XSS"、"CSRF"、"认证加固"时激活。

## 1. 认证加固

### 密码安全
- 前端：密码复杂度校验（至少 8 位，含大小写+数字）
- 后端：bcrypt 哈希（salt rounds = 10-12），绝不存储明文
- 登录失败计数 + 临时锁定（Redis TTL 15 分钟）

```javascript
const bcrypt = require('bcryptjs')
const SALT_ROUNDS = 10

// 注册
const hash = await bcrypt.hash(password, SALT_ROUNDS)
await pool.query('INSERT INTO users SET ?', { ...userData, password: hash })

// 登录
const [rows] = await pool.query('SELECT * FROM users WHERE email = ?', [email])
if (!rows.length || !await bcrypt.compare(password, rows[0].password)) {
  // 记录失败次数
  await redis.incr(`login_fail:${email}`)
  await redis.expire(`login_fail:${email}`, 900)
  return error(res, '邮箱或密码错误', 401)
}

// 检查是否被临时锁定
const failCount = parseInt(await redis.get(`login_fail:${email}`) || '0')
if (failCount >= 5) return error(res, '登录失败次数过多，请15分钟后再试', 429)
```

### Token 刷新机制
- Access Token：短有效期（15 分钟），存内存/localStorage
- Refresh Token：长有效期（7 天），存 Redis 或 HttpOnly Cookie
- 前端 Axios 拦截器自动刷新（见 SKILL.md Phase 5）
- 登出时将 Token 加入 Redis 黑名单

```javascript
// 登出 - Token 黑名单
router.post('/logout', authenticate, async (req, res) => {
  const token = req.headers.authorization.split(' ')[1]
  const decoded = jwt.decode(token)
  const ttl = decoded.exp - Math.floor(Date.now() / 1000)
  await redis.setex(`blacklist:${token}`, ttl, '1')
  success(res, null, '已登出')
})

// 认证中间件中检查黑名单
if (await redis.exists(`blacklist:${token}`)) {
  return res.status(401).json({ message: 'Token已失效' })
}
```

## 2. XSS 防护

### 输入清洗（全量入口）

```javascript
const xss = require('xss')
const sanitizeInput = (value) => {
  if (typeof value !== 'string') return value
  return xss(value, {
    whiteList: {},  // 不允许任何 HTML 标签
    stripIgnoreTag: true,
    stripIgnoreTagBody: ['script', 'style'],
  })
}

// 在所有创建/更新路由的校验链中使用
body('title').trim().customSanitizer(sanitizeInput).notEmpty()
body('description').trim().customSanitizer(sanitizeInput)
```

### CSP 头（helmet 配置）

```javascript
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      imgSrc: ["'self'", "data:", "https:"],
    },
  },
}))
```

## 3. SQL 注入防护

- **始终使用参数化查询**，永远不拼接用户输入到 SQL
- 使用 `pool.query('... WHERE id = ?', [id])` 而非模板字符串
- 批量操作使用 `IN (?)` 配合参数数组

```javascript
// 正确
const [rows] = await pool.query('SELECT * FROM users WHERE id IN (?)', [idArray])

// 错误 - 绝对不要这样做
const [rows] = await pool.query(`SELECT * FROM users WHERE id IN (${idArray.join(',')})`)
```

## 4. RBAC 权限模型

```javascript
// 权限矩阵定义
const PERMISSIONS = {
  admin:     ['read', 'write', 'delete', 'manage'],
  editor:    ['read', 'write', 'create'],
  viewer:    ['read'],
}

// 细粒度权限检查中间件
function requirePermission(action) {
  return (req, res, next) => {
    const userPerms = PERMISSIONS[req.user.role] || []
    if (!userPerms.includes(action)) return res.status(403).json({ message: '权限不足' })
    next()
  }
}

// 使用
router.delete('/:id', authenticate, requirePermission('delete'), handler)
```

## 5. 敏感数据保护

- `.env` 文件不入版本控制（.gitignore）
- 密码字段在 API 响应中过滤掉：`SELECT id, username, email, role FROM users`
- 生产环境 HTTPS 强制（Nginx 301 重定向）
- 日志脱敏：密码、Token 等字段在 pino 日志中 mask

## 6. 接口限流

```javascript
// 全局限流
const limiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 200, standardHeaders: true })
app.use('/api/', limiter)

// 认证接口加严限流
const authLimiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 20 })
app.use('/api/auth/login', authLimiter)
app.use('/api/auth/register', authLimiter)

// 写入接口中等限流
const writeLimiter = rateLimit({ windowMs: 60 * 1000, max: 30 })
app.use('/api/*/create', writeLimiter)
```

## 7. 前端安全

基础的路由守卫和 Token 刷新拦截器已在 `references/frontend-patterns.md` #5、#3 中实现，此处仅补充安全相关的增强要点：

- 敏感页面（个人中心、管理后台）设置 `Cache-Control: no-store` 响应头
- 登出时清除所有本地存储（localStorage + sessionStorage）
- `v-html` 只用于经过 marked 渲染的受信内容，用户纯文本用 `{{ }}` 插值（Vue 自动转义）
- 如需渲染用户富文本，使用 DOMPurify 二次过滤
