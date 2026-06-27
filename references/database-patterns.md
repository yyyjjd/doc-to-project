# Database Patterns

## 1. DDL 通用模式

```sql
CREATE TABLE IF NOT EXISTS entity_name (
  id INT AUTO_INCREMENT PRIMARY KEY,
  -- 业务字段
  -- 关系字段（外键）
  -- 反规范化聚合字段（根据文档需求添加，如统计计数、均分等）
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX idx_field (field),
  UNIQUE INDEX idx_unique (field1, field2),
  FULLTEXT INDEX idx_ft (text_field1, text_field2)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## 2. 字段类型选择

| 数据含义 | MySQL 类型 | 备注 |
|---------|-----------|------|
| 短文本（名称、标题） | VARCHAR(255) | |
| 长文本（描述） | TEXT | |
| 超长文本（文档） | LONGTEXT | |
| 密码 | VARCHAR(255) | bcrypt 哈希 |
| 枚举（角色、状态） | ENUM('a','b','c') | 带 DEFAULT |
| JSON（配置、Schema） | JSON | |
| 时间戳 | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |
| 布尔 | TINYINT(1) | 0/1 |
| URL | VARCHAR(2048) | |
| 邮箱 | VARCHAR(255) | UNIQUE |

## 3. 外键规则

- 所有外键：`ON DELETE CASCADE` 或 `ON DELETE SET NULL`
- 多对多：关联表 + 复合主键
- 树结构：`parent_id INT NULL, FOREIGN KEY (parent_id) REFERENCES self(id) ON DELETE SET NULL`
- 外键列必须加索引

## 4. 自动建表脚本 (config/initDb.js)

```javascript
const fs = require('fs')
const path = require('path')
const pool = require('./database')

async function initDatabase() {
  const dbName = process.env.DB_NAME
  await pool.query(`CREATE DATABASE IF NOT EXISTS \`${dbName}\``)
  await pool.query(`USE \`${dbName}\``)
  const [tables] = await pool.query('SHOW TABLES')
  if (tables.length === 0) {
    const initSql = fs.readFileSync(path.join(__dirname, '../../database/init.sql'), 'utf8')
    for (const stmt of initSql.split(';').filter(s => s.trim())) await pool.query(stmt)
    const seedSql = fs.readFileSync(path.join(__dirname, '../../database/seed.sql'), 'utf8')
    for (const stmt of seedSql.split(';').filter(s => s.trim())) await pool.query(stmt)
  }
}
module.exports = initDatabase
```
