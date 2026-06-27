# Document Parsing & Requirements Structuring

## 1. Document Reading Methods

```bash
# Word 文档
pandoc document.docx -o document.md

# 如果 pandoc 不可用，用 docx skill 的 unpack 方式
# PDF 文档 → 使用 Read 工具直接读取
```

## 2. Document Chapter → Information Mapping

课程设计文档通常包含以下章节，需要从中提取不同信息：

| 文档章节 | 提取信息 |
|---------|---------|
| 选题背景/研究意义 | 项目名称、项目描述、核心定位 |
| 国内外研究现状 | 竞品参考、功能对标点 |
| 技术选型/系统设计 | 前端框架、后端框架、数据库、中间件 |
| 项目计划/任务分解 | P0/P1/P2 功能列表、里程碑 |
| 风险分析 | 安全重点、性能关注点 |
| 数据库设计（如有） | 表结构、字段、关系 |
| 接口设计（如有） | API 端点、请求/响应格式 |

## 3. Tech Stack Keyword Extraction

在文档中搜索以下关键词确定技术栈：

```
前端: Vue.js, React, Angular, Element Plus, Ant Design, Vite, Webpack
后端: Node.js, Express, Koa, NestJS, Django, Flask, Spring Boot, FastAPI
数据库: MySQL, PostgreSQL, MongoDB, SQLite
缓存: Redis, Memcached
搜索: Elasticsearch, Meilisearch, Algolia
部署: Docker, Nginx, PM2, Kubernetes
```

## 4. Entity Extraction Method

从文档的功能描述中提取数据实体。搜索文档中的名词，识别哪些是持久化实体。

**通用实体模式：** 几乎所有 Web 项目都包含以下实体：

| 实体类型 | 说明 |
|---------|------|
| 用户 | 认证 + 个人资料 |
| 核心资源 | 项目的核心业务对象（名称由文档决定） |

其他实体（分类、标签、评论、关系、日志等）完全由文档描述的功能决定，不要预设。

每个实体需要确定：核心字段（名称、类型、约束）、实体间关系（一对多、多对多、自引用）、审计字段（created_at, updated_at）。

## 5. API Endpoint Derivation

从每个实体的操作需求推导 API 端点：

```
CRUD 推导规则：
  实体X → GET    /api/X        （列表，分页+过滤+排序）
  实体X → POST   /api/X        （创建）
  实体X → GET    /api/X/:id    （详情）
  实体X → PUT    /api/X/:id    （更新）
  实体X → DELETE /api/X/:id    （删除）

关系端点：根据文档中描述的实体间交互推导（如"用户A与实体B的某种操作"），
具体端点名称和 HTTP 方法由文档功能描述决定。
```

**端点权限映射：**

| 操作 | 认证要求 | 角色限制 |
|------|---------|---------|
| 列表/详情 | 可选认证（登录用户获得额外信息） | 无 |
| 创建 | 必须认证 | 视文档定义的角色 |
| 更新/删除 | 必须认证 | 创建者或管理员 |
| 管理操作 | 必须认证 | 仅管理员 |
| 公开统计 | 无 | 无 |

## 6. Page Route Derivation

从文档的功能描述推导前端页面：

```
页面推导规则：
  "首页"     → /                   → Home.vue
  "注册登录" → /login, /register   → Login.vue, Register.vue
  "X列表"    → /X                  → XList.vue
  "X详情"    → /X/:id              → XDetail.vue
  "创建X"    → /X/create           → XCreate.vue（需认证）
  "编辑X"    → /X/:id/edit         → XEdit.vue（需认证）
  "搜索"     → /search             → SearchResults.vue
  "个人中心" → /profile            → Profile.vue（需认证）
  "管理后台" → /admin              → AdminPanel.vue（需管理员）
  "数据看板" → /dashboard          → Dashboard.vue
  "404"      → /:pathMatch(.*)*    → NotFound.vue
```

**路由守卫规则：**
- `meta.auth` — 需要登录才能访问
- `meta.admin` — 需要管理员角色
- `meta.guest` — 已登录用户不能访问（如登录/注册页）

## 7. Pitfalls

- 文档可能没有明确的技术选型章节，需要从"系统设计"或"实现方案"中推断
- 某些文档的数据库设计可能只是概念性的，实际建表时需要补充索引和外键
- 文档中提到的功能可能超出合理实现范围（如"AI Agent自动编排"），需要和用户确认哪些是核心、哪些是展望

## 8. Output: Document Parsing Summary

```
项目名称: [名称]
项目定位: [一句话描述]
技术栈:
  前端: [框架] + [UI库] + [构建工具]
  后端: [框架] + [语言]
  数据库: [主DB] + [缓存] + [搜索引擎(如有)]
功能优先级:
  P0: [功能1], [功能2], ...
  P1: [功能1], [功能2], ...
  P2: [功能1], [功能2], ...
风险关注点: [安全], [性能], [扩展性], ...
```
