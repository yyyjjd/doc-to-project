# Backend Patterns

## 1. server.js 核心结构

```javascript
const express = require('express')
const cors = require('cors')
const helmet = require('helmet')
const compression = require('compression')

const app = express()

app.use(helmet())
app.use(cors({ origin: process.env.CORS_ORIGIN || '*' }))
app.use(compression())
app.use(express.json({ limit: '10mb' }))
app.use(express.urlencoded({ extended: true }))

// Routes
app.use('/api/auth', require('./routes/auth'))
// ... 从 Phase 1 的 API 端点列表填充

app.use(require('./middleware/errorHandler'))

const PORT = process.env.PORT || 3000
app.listen(PORT, () => console.log(`Server running on port ${PORT}`))
```

这是最小骨架。限流、健康检查、优雅关闭、日志等增强能力见关注点文件：
- 限流 → `references/security.md` #6
- 健康检查 / 日志 → `references/deployment.md` #4
- 优雅关闭 → `references/deployment.md` #5

## 2. JWT 认证中间件

```javascript
const jwt = require('jsonwebtoken')

function authenticate(req, res, next) {
  const authHeader = req.headers.authorization
  if (!authHeader?.startsWith('Bearer ')) return res.status(401).json({ message: '请先登录' })
  try {
    req.user = jwt.verify(authHeader.split(' ')[1], process.env.JWT_SECRET)
    next()
  } catch { return res.status(401).json({ message: 'Token已过期，请重新登录' }) }
}

function optionalAuth(req, res, next) {
  const authHeader = req.headers.authorization
  if (authHeader?.startsWith('Bearer ')) {
    try { req.user = jwt.verify(authHeader.split(' ')[1], process.env.JWT_SECRET) }
    catch { /* 忽略过期 token */ }
  }
  next()
}

function authorize(...roles) {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) return res.status(403).json({ message: '权限不足' })
    next()
  }
}

module.exports = { authenticate, optionalAuth, authorize }
```

## 3. 统一响应格式 (utils/response.js)

```javascript
function success(res, data, message = 'success') {
  return res.json({ success: true, message, data })
}
function error(res, message = 'error', status = 400) {
  return res.status(status).json({ success: false, message })
}
function paginated(res, items, total, page, pageSize) {
  return res.json({
    success: true,
    data: {
      items,
      pagination: { page: parseInt(page), pageSize: parseInt(pageSize), total, totalPages: Math.ceil(total / pageSize) },
    },
  })
}
module.exports = { success, error, paginated }
```

## 4. 分页工具 (utils/helpers.js)

```javascript
function parsePagination(query) {
  const page = Math.max(1, parseInt(query.page) || 1)
  const pageSize = Math.min(100, Math.max(1, parseInt(query.pageSize) || 12))
  const offset = (page - 1) * pageSize
  return { page, pageSize, offset }
}
module.exports = { parsePagination }
```

## 5. CRUD 路由模式

每个文档中提取的核心实体，按以下模式创建路由文件：

```javascript
const express = require('express')
const router = express.Router()
const pool = require('../config/database')
const { authenticate, optionalAuth } = require('../middleware/auth')
const { body } = require('express-validator')
const { validate, sanitizeInput } = require('../middleware/validator')
const { success, error, paginated } = require('../utils/response')
const { parsePagination } = require('../utils/helpers')

// 列表（公开、分页、可过滤、可排序）
router.get('/', optionalAuth, async (req, res, next) => {
  try {
    const { page, pageSize, offset } = parsePagination(req.query)
    let where = 'WHERE 1=1'
    const params = []
    // 过滤和排序字段由文档决定，以下为示例结构
    const orderBy = req.query.sort === 'popular' ? 'view_count DESC' : 'created_at DESC'
    const [countRows] = await pool.query(`SELECT COUNT(*) as total FROM entity ${where}`, params)
    const [rows] = await pool.query(
      `SELECT * FROM entity ${where} ORDER BY ${orderBy} LIMIT ? OFFSET ?`, [...params, pageSize, offset])
    paginated(res, rows, countRows[0].total, page, pageSize)
  } catch (err) { next(err) }
})

// 详情
router.get('/:id', optionalAuth, async (req, res, next) => {
  try {
    const [rows] = await pool.query('SELECT * FROM entity WHERE id = ?', [req.params.id])
    if (!rows.length) return error(res, '不存在', 404)
    success(res, rows[0])
  } catch (err) { next(err) }
})

// 创建（认证 + 校验 + 事务）
router.post('/', authenticate, [
  body('title').trim().customSanitizer(sanitizeInput).notEmpty(),
  body('description').trim().customSanitizer(sanitizeInput),
], validate, async (req, res, next) => {
  const conn = await pool.getConnection()
  try {
    await conn.beginTransaction()
    const [result] = await conn.query('INSERT INTO entity SET ?', { ...req.body, author_id: req.user.id })
    await conn.commit()
    success(res, { id: result.insertId }, '创建成功')
  } catch (err) { await conn.rollback(); next(err) } finally { conn.release() }
})

// 更新（认证 + 权限检查）
router.put('/:id', authenticate, async (req, res, next) => {
  try {
    const [rows] = await pool.query('SELECT * FROM entity WHERE id = ?', [req.params.id])
    if (!rows.length) return error(res, '不存在', 404)
    if (rows[0].author_id !== req.user.id && req.user.role !== 'admin') return error(res, '权限不足', 403)
    await pool.query('UPDATE entity SET ? WHERE id = ?', [req.body, req.params.id])
    success(res, null, '更新成功')
  } catch (err) { next(err) }
})

// 删除（认证 + 权限检查）
router.delete('/:id', authenticate, async (req, res, next) => {
  try {
    const [rows] = await pool.query('SELECT * FROM entity WHERE id = ?', [req.params.id])
    if (!rows.length) return error(res, '不存在', 404)
    if (rows[0].author_id !== req.user.id && req.user.role !== 'admin') return error(res, '权限不足', 403)
    await pool.query('DELETE FROM entity WHERE id = ?', [req.params.id])
    success(res, null, '删除成功')
  } catch (err) { next(err) }
})

module.exports = router
```

> **注意：** 所有创建/更新路由的校验链中应使用 XSS 清洗，具体实现见 `references/security.md` #2。
