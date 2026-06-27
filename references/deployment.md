# Deployment Reference（部署运维）

> 触发条件：文档或用户提及"部署"、"上线"、"容器"、"Docker"、"运维"、"Nginx"时激活。

## 1. Docker 编排

### docker-compose.yml（完整模板见 `assets/docker-compose.yml`）

```yaml
services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
    volumes:
      - mysql_data:/var/lib/mysql
      - ./database/init.sql:/docker-entrypoint-initdb.d/01-init.sql
      - ./database/seed.sql:/docker-entrypoint-initdb.d/02-seed.sql
    ports:
      - "3306:3306"
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      retries: 3

  backend:
    build: ./backend
    env_file: .env
    depends_on:
      mysql:
        condition: service_healthy
      redis:
        condition: service_healthy
    ports:
      - "3000:3000"

  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend

volumes:
  mysql_data:
```

### 后端 Dockerfile

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

### 前端 Dockerfile（多阶段构建）

```dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## 2. Nginx 配置（完整模板见 `assets/nginx.conf`）

关键配置要点：

```nginx
server {
    listen 80;
    server_name _;

    # Gzip 压缩
    gzip on;
    gzip_types text/plain application/json application/javascript text/css;
    gzip_min_length 1000;

    # 静态资源长缓存
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff2?)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # SPA 路由回退
    location / {
        root /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;
    }

    # API 反向代理
    location /api/ {
        proxy_pass http://backend:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 安全头
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
}
```

## 3. 环境变量管理

### .env 文件结构（模板见 `assets/env.example`）

```bash
# 应用配置
NODE_ENV=production
PORT=3000

# 数据库
DB_HOST=mysql
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_secure_password
DB_NAME=your_database

# Redis
REDIS_HOST=redis
REDIS_PORT=6379

# JWT
JWT_SECRET=your_jwt_secret_at_least_32_chars
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# CORS
CORS_ORIGIN=https://yourdomain.com

# Elasticsearch（可选）
ES_HOST=http://elasticsearch:9200
```

### 环境分离
- `.env.development` — 本地开发（localhost 连接）
- `.env.production` — 生产环境（容器内连接）
- 敏感值通过 Docker Secrets 或 CI/CD 变量注入，不写入代码仓库

## 4. 健康检查与监控

### 后端健康检查端点

```javascript
app.get('/api/health/live', (req, res) => res.json({ status: 'ok' }))

app.get('/api/health', async (req, res) => {
  const checks = {}
  try { await pool.getConnection(); checks.db = 'ok' } catch { checks.db = 'error' }
  try { await redis.ping(); checks.redis = 'ok' } catch { checks.redis = 'degraded' }
  const ok = checks.db === 'ok'
  res.status(ok ? 200 : 503).json({ status: ok ? 'ok' : 'degraded', checks })
})
```

### 日志配置（pino）

```javascript
const pino = require('pino')
const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
  transport: process.env.NODE_ENV === 'development'
    ? { target: 'pino-pretty' } : undefined,
  redact: ['req.headers.authorization', 'password'],  // 日志脱敏
})
module.exports = logger
```

## 5. 优雅关闭

```javascript
const gracefulShutdown = async (signal) => {
  logger.info(`Received ${signal}, shutting down...`)
  const timer = setTimeout(() => process.exit(1), 10000)
  timer.unref()

  // 停止接收新请求
  await new Promise(resolve => server.close(resolve))

  // 关闭数据库连接
  try { await pool.end() } catch (e) { logger.error(e.message) }
  try { await redis.quit() } catch (e) { logger.error(e.message) }

  process.exit(0)
}
process.on('SIGTERM', () => gracefulShutdown('SIGTERM'))
process.on('SIGINT', () => gracefulShutdown('SIGINT'))
```

## 6. README 模板

部署完成后，项目根目录应包含 README.md，涵盖：

- 项目名称和简介
- 技术栈说明
- 环境要求（Node.js 版本、MySQL 版本等）
- 本地开发启动步骤（npm install → 配置 .env → npm run dev）
- Docker 一键启动命令（docker-compose up -d）
- 环境变量清单
- API 文档入口（如有）
- 项目目录结构说明
