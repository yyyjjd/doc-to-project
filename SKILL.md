---
name: doc-to-project
description: >-
  Transforms a software project design document (Word/PDF) into a fully runnable web application
  using the Vue.js 3 + Element Plus + Node.js/Express + MySQL tech stack.
  Parses course design docs, requirements specs, or project plans to extract features,
  database entities, and API endpoints, then implements the complete project: database schema,
  backend API, frontend pages, routing, tests, and deployment configuration.
  Use when the user provides a project design document and wants it implemented as working code,
  or says "implement this doc" / "from document to code" / "把这个文档落地" / "从文档到项目".
  Only applies to projects using Vue 3 + Element Plus + Express + MySQL (or closely compatible stacks).
---
# Document-to-Project: Vue3 + Express 全栈落地

将一份软件项目设计文档（Word/PDF/Markdown）转化为一个基于 Vue.js 3 + Element Plus + Node.js/Express + MySQL 的完整可运行 Web 应用。

## When to Use

- 用户提供一份项目设计文档（课设报告、需求规格说明书、项目计划书）
- 用户说"把这个文档实现出来"、"从文档到代码"、"帮我落地这个项目"
- 用户给出一份功能清单或需求描述，要求从零搭建完整项目
- **前提：** 项目技术栈为 Vue.js 3 + Element Plus + Node.js/Express + MySQL（或高度兼容的组合）

## Tech Stack（固定）

| 层        | 技术                       | 说明                          |
| --------- | -------------------------- | ----------------------------- |
| 前端框架  | Vue.js 3 (Composition API) | SFC +`<script setup>`       |
| UI 组件库 | Element Plus               | 表单、表格、分页、消息等      |
| 构建工具  | Vite                       | 开发代理 + 生产构建           |
| 状态管理  | Pinia                      | 用户认证 Store                |
| 后端框架  | Node.js + Express          | RESTful API                   |
| 数据库    | MySQL 8.0                  | 主存储                        |
| 缓存      | Redis 7（可选）            | Session / 热数据缓存          |
| 搜索引擎  | Elasticsearch（可选）      | 全文检索，MySQL FULLTEXT 降级 |
| 部署      | Docker + Nginx             | 容器化 + 反向代理             |

## Core Methodology

```
文档 ──解析──► 结构化需求 ──映射──► 技术蓝图 ──实现──► 可运行项目
```

关键原则：

1. **文档即蓝图** — 一切实现决策从文档中提取，不凭空发明需求
2. **优先级驱动** — 文档中的 P0/P1/P2 优先级直接决定实现顺序
3. **实体先行** — 先从文档提取数据实体，再推导 API 和页面
4. **风险感知** — 文档中的风险分析章节指导防御性编码重点

## File Structure

```
references/                      ← 按需查阅的代码模式和关注点文档
├── document-parsing.md          ← 文档解析规则、实体提取、API/页面推导
├── database-patterns.md         ← DDL 模式、字段类型、外键规则、自动建表脚本
├── backend-patterns.md          ← server.js 骨架、JWT 中间件、CRUD 路由模板
├── frontend-patterns.md         ← main.js、Axios、路由、Store、页面组件
├── security.md                  ← 安全加固：认证、XSS、RBAC、加密
├── performance.md               ← 性能优化：缓存、索引、查询、连接池
├── testing.md                   ← 测试策略：前后端测试模板、常见陷阱
└── deployment.md                ← 部署运维：Docker、Nginx、日志、健康检查

assets/                          ← 复制即用的静态资源
├── docker-compose.yml           ← Docker 编排模板
├── nginx.conf                   ← Nginx 反向代理配置
└── env.example                  ← 环境变量模板
```

---

## Phase 0: Document Ingestion（文档摄入）

**目标：** 将文档内容转化为可操作的结构化数据。

**操作：**

1. 用 pandoc 或 docx skill 读取 Word 文档
2. 按 `references/document-parsing.md` #2 的章节映射表提取信息
3. 确认文档中的技术栈与本技能固定栈兼容；若不兼容，提前告知用户
4. 输出文档解析摘要（项目名称、P0/P1/P2 功能列表、风险关注点）

**注意：** 文档中"未来展望"类的功能描述通常是愿景而非当前需求，需要和用户确认实现范围。

---

## Phase 1: Requirements Structuring（需求结构化）

**目标：** 将自然语言功能描述转化为可实现的技术规格。

**操作：** 按 `references/document-parsing.md` #4-#6 提取数据实体、推导 API 端点、推导前端路由。

**输出：** 技术蓝图 = 实体清单 + API 端点列表 + 页面路由列表

---

## Phase 2: Project Scaffolding（项目脚手架）

**目标：** 搭建完整的项目骨架。

**操作：**

1. 创建标准目录结构（database/ + backend/ + frontend/）
2. 从 `assets/env.example` 复制并填充环境变量
3. 安装后端依赖：express, cors, helmet, compression, jsonwebtoken, bcryptjs, mysql2, redis, express-validator, xss, dotenv
4. 安装前端依赖：vue, vue-router, pinia, axios, element-plus（dev: @vitejs/plugin-vue, vite）
5. 配置 vite.config.js 开发代理（`/api` → `http://localhost:3000`）

**验证：** `npm install` 前后端均无报错

---

## Phase 3: Database Design（数据库实现）

**目标：** 生成完整的 DDL，按需插入种子数据。

**操作：**

1. 按 `references/database-patterns.md` #1-3 的 DDL 模式、字段类型表、外键规则，为每个实体建表
2. 如果文档或用户要求预置测试数据，编写 seed.sql（使用 `INSERT IGNORE` 保证幂等）
3. 编写 config/initDb.js 实现自动建表（模板见 #4）

**验证：** `mysql -u root -p < database/init.sql` 成功

---

## Phase 4: Feature Implementation（功能实现）

**目标：** 逐个功能完成全栈实现，每个功能同时落地后端 API 和前端页面。

### Step 1: 基础设施（先于功能实现）

后端基础（参考 `references/backend-patterns.md`）：

- server.js 最小骨架（#1）
- JWT 认证 + 角色授权中间件（#2）
- 统一响应格式 + 分页工具（#3, #4）

前端基础（参考 `references/frontend-patterns.md`）：

- main.js 入口 + vite.config.js（#1, #2）
- Axios 实例 + 拦截器（#3）
- 路由配置 + 导航守卫（#5）
- Pinia User Store（#6）

### Step 2: 按功能逐个实现

从 Phase 1 输出的功能列表中，按文档优先级（P0 → P1 → P2）逐个实现。每个功能的实现闭环：

```
后端路由（API 端点） → 前端 API 文件 + 页面组件 → 联调验证
```

- 后端代码模式参考 `references/backend-patterns.md` #5（CRUD 模板）
- 前端页面模式参考 `references/frontend-patterns.md` #4（API 文件）、#7（页面组件）
- 每个功能使用哪些模式，由文档中描述的实际交互类型决定，不预设

**实现顺序完全由 Phase 1 的功能优先级列表驱动**，不预先指定"CRUD 属于 Wave 2"或"搜索属于 Wave 4"之类的固定归类。

**关注点增强（按需引入）：**

- 涉及创建/更新的功能 → 引入 `security.md` 的 XSS 清洗
- 涉及用户间交互 → 参考 `security.md` 的 RBAC 权限模型
- 涉及搜索/高频查询 → 参考 `performance.md` 的缓存和索引策略
- 其他关注点按需查阅对应 reference 文件

**验证：** 每个功能完成后立即验证 — 后端 `npm test` 通过 + 前端页面正常渲染和交互

---

## Phase 5: Testing（测试）

**目标：** 为后端和前端编写测试。具体测试模板和常见陷阱见 `references/testing.md`。

基础测试覆盖：

- 后端：认证流程测试（supertest）、XSS 清洗测试
- 前端：Pinia Store 测试（vi.mock 模拟 API）、路由守卫测试（DummyComponent + createMemoryHistory）
- 测试框架：vitest

**验证：** `npm test` 前后端全部通过

---

## Phase 6: Deployment Configuration（部署配置）

**目标：** 配置容器化部署。详细配置见 `references/deployment.md`。

**操作：**

1. 从 `assets/docker-compose.yml` 复制并按需调整
2. 从 `assets/nginx.conf` 复制到 frontend/nginx.conf
3. 编写前后端 Dockerfile
4. 编写 README.md（安装步骤、环境变量说明、启动命令）

---

## Execution Strategy（执行策略）

```
Phase 0-1: 文档解析 + 需求结构化（串行）
Phase 2-3: 脚手架 + 数据库（串行）
Phase 4 Step 1: 前后端基础设施（可并行）
Phase 4 Step 2: 按功能优先级逐个实现（同功能的后端+前端可并行）
Phase 5: 测试
Phase 6: 部署 + README
```

### Parallelization Rules

- 同一文件只能被一个 agent 修改
- 同一功能的后端和前端可以并行（通过 API 契约解耦）
- 不同功能之间如果文件不冲突，也可以并行
- 数据库必须在功能实现之前完成
- 基础设施（Step 1）必须在功能实现（Step 2）之前完成
- 测试在被测代码完成后立即编写

---

## Anti-Patterns

1. **不要跳过文档解析直接写代码** — 文档中的每个功能描述都应该映射到代码
2. **不要忽略风险分析章节** — 它告诉你哪些地方需要防御性编码
3. **不要跳过 P0 直接做 P2** — 优先级存在的意义就是确保核心功能先交付
4. **不要硬编码配置** — 所有密钥、端口、连接串都走 .env
5. **不要忽略种子数据** — 如果文档或用户要求预置测试数据，确保有足够数据验证功能
6. **不要一次性生成所有代码** — 按功能逐个实现，每个功能完成后验证再进入下一个
7. **不要跳过测试** — 每个功能完成后立即运行测试确认无回归
8. **不要混入本技能不支持的技术栈** — 如果文档要求 React/Spring Boot/Django 等，应告知用户本技能仅覆盖 Vue3+Express+MySQL
