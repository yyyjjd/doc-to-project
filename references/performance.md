# Performance Reference（性能优化）

> 触发条件：文档或用户提及"性能"、"缓存"、"并发"、"慢查询"、"优化"、"响应速度"时激活。

## 1. Redis 缓存策略

### Cache-Aside 模式（最常用）

```javascript
async function getCached(key, ttl, fetchFn) {
  // 1. 先查缓存
  const cached = await redis.get(key)
  if (cached) return JSON.parse(cached)

  // 2. 缓存未命中，查数据库
  const data = await fetchFn()

  // 3. 写入缓存
  await redis.setex(key, ttl, JSON.stringify(data))
  return data
}

// 使用示例：高频查询结果缓存（TTL 60 秒）
router.get('/hot', async (req, res, next) => {
  try {
    const items = await getCached('hot:items', 60, async () => {
      const [rows] = await pool.query(
        'SELECT * FROM entity ORDER BY created_at DESC LIMIT 20')
      return rows
    })
    success(res, items)
  } catch (err) { next(err) }
})
```

### 缓存失效策略
- **写操作时主动删除**：创建/更新/删除时 `redis.del(key)`
- **TTL 自动过期**：热数据 60-300 秒，统计类 300-600 秒
- **Redis 不可用时降级**：直接查数据库，不阻塞请求

```javascript
// 降级处理
async function redisGet(key) {
  try { return await redis.get(key) }
  catch { return null }  // Redis 挂了，返回 null，走 DB
}
```

### 常见缓存 Key 设计
| 数据 | Key 模式 | TTL |
|------|---------|-----|
| 列表查询 | `list:{type}:{hash}` | 60s |
| 资源详情 | `entity:{id}` | 300s |
| 用户会话 | `session:{userId}` | 与 Token 同步 |

## 2. 数据库索引优化

### 索引设计原则
- 频繁 WHERE 条件的列加索引
- 联合查询用复合索引（最左前缀原则）
- 排序字段加入复合索引尾部
- 区分度低的列（如 status 只有 3 个值）考虑不加

```sql
-- 频繁查询的复合索引示例（字段由文档决定）
INDEX idx_query (field_a, field_b, created_at DESC)

-- 全文搜索（MySQL FULLTEXT）
FULLTEXT INDEX idx_ft (title, description)

-- 唯一约束
UNIQUE INDEX uk_unique (user_id, entity_id)  -- 防止重复关联
```

### 查询优化
- **EXPLAIN 分析**：对慢查询执行 `EXPLAIN` 确认索引命中
- **避免 SELECT \***：只查需要的字段
- **分页优化**：大偏移量时用 `WHERE id > ?` 替代 `OFFSET`

```javascript
// 偏移量分页（小数据量可用）
const [rows] = await pool.query('SELECT * FROM entity LIMIT ? OFFSET ?', [pageSize, offset])

// 游标分页（大数据量推荐）
const [rows] = await pool.query(
  'SELECT * FROM entity WHERE id > ? ORDER BY id ASC LIMIT ?', [lastId, pageSize])
```

## 3. N+1 查询防护

```javascript
// 错误：N+1 查询
const [entities] = await pool.query('SELECT * FROM entity')
for (const e of entities) {
  const [author] = await pool.query('SELECT username FROM users WHERE id = ?', [e.author_id])
  e.author_name = author[0]?.username
}

// 正确：JOIN 一次查出
const [rows] = await pool.query(`
  SELECT e.*, u.username as author_name
  FROM entity e
  LEFT JOIN users u ON e.author_id = u.id
  ORDER BY e.created_at DESC
  LIMIT ? OFFSET ?
`, [pageSize, offset])
```

## 4. 连接池配置

```javascript
const mysql = require('mysql2/promise')
const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  waitForConnections: true,
  connectionLimit: 10,     // 最大连接数
  queueLimit: 0,           // 等待队列长度（0=无限）
  enableKeepAlive: true,
  keepAliveInitialDelay: 10000,
})
```

## 5. 静态资源与前端性能

- Vite 生产构建自动代码分割 + 树摇
- Nginx gzip 压缩 + 静态资源长缓存（见 `assets/nginx.conf`）
- 图片懒加载：`<el-image lazy :src="url" />`
- 路由懒加载：`component: () => import('../views/Xxx.vue')`

## 6. Elasticsearch 搜索性能

- 批量写入用 `bulk` API
- 搜索结果高亮：`highlight: { fields: { title: {}, description: {} } }`
- 查询超时设置：`timeout: '5s'`
- ES 不可用时降级到 MySQL FULLTEXT
