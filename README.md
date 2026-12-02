# boxia-agent 项目手册

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./LICENSE)

> 面向企业内部的 **AI 应用编排与运营平台**。管理员在管理端用可视化画布组合模型、提示词、工具与知识库，把编排好的应用发布到市场，按租户与角色授权给最终用户使用。
>
> 内置 RAG 检索增强（pgvector / Milvus + bge embedding + cross-encoder rerank）、统一工具调用网关（ToolGateway，熔断 / 限流 / 重试 / 连接池 / SSRF 防护）、HTTP 与 MCP 双工具协议、多租户行级数据隔离、RBAC 权限、审计日志与 OpenTelemetry 可观测性。技术栈为 FastAPI + React 18 + PostgreSQL 17 + Redis + Celery，可通过 Docker Compose 一键启动。

---

## 开源协议

本项目采用 [Apache License 2.0](./LICENSE) 开源，可自由使用、修改、分发，包括商业用途，只需保留版权与许可声明。

### 兼容性与出处

本项目的画布 DSL（节点类型编码、字段命名）与 Coze 画布格式保持兼容，格式定义参考 [coze-studio](https://github.com/coze-dev/coze-studio)（Apache-2.0）。本项目未包含其源代码，相关出处说明见 [NOTICE](./NOTICE)。

---

## 快速开始

### 项目简介

通过零代码可视化编排构建企业 AI 应用的平台：管理员在画布上编排应用 → 发布到市场 → 授权给租户 → 租户员工在用户端直接对话，或由租户管理员在管理端自助试运行与查看运行记录。

### 整体架构

```text
                        ┌─────────────────────┐
   浏览器     ──────────►│  Nginx (生产反代)   │
                        └────┬───────┬───────┘
                             │       │
              ┌──────────────┘       └──────────────┐
              ▼                                     ▼
   ┌─────────────────────┐              ┌─────────────────────┐
   │ 管理端  React 5173   │              │ 用户端  React 5174   │
   │ (平台/租户管理员)     │              │ (普通员工)           │
   └──────────┬──────────┘              └──────────┬──────────┘
              │ /api/v1/admin/**                     │ /api/v1/user/**
              ▼                                      ▼
   ┌───────────────────────────────────────────────────────────────┐
   │        FastAPI (Python 3.12, Uvicorn) 双站点 8000 / 8001       │
   │  ┌─────────────────────────────────────────────────────────┐  │
   │  │ web 接入层：路由 / 鉴权 / 多租户作用域解析 / SSE 组装    │  │
   │  ├─────────────────────────────────────────────────────────┤  │
   │  │ application 用例层：chat / run / memory / eval /        │  │
   │  │   entitlement / grant / resource / model / audit ...    │  │
   │  ├─────────────────────────────────────────────────────────┤  │
   │  │ domain 领域层（纯业务，可脱离框架单测）                  │  │
   │  │   GraphRuntime（LangGraph DAG：调试 / 试运行 / 断点恢复）│  │
   │  │   ReAct 统一对话循环 + Agent 转交（handoff）+ SSE        │  │
   │  │   记忆管理（摘要压缩 + 长期记忆抽取）+ 评测（裁判模型）   │  │
   │  │   ToolGateway（SSRF/熔断/限流/重试/连接池）+ MCP 会话池  │  │
   │  │   RetrievalService（RAG 召回 + 精排 + 注入提示词）       │  │
   │  ├─────────────────────────────────────────────────────────┤  │
   │  │ infrastructure：ORM 仓储 / UnitOfWork / Redis / 向量库 / │  │
   │  │   对象存储 / 代码沙箱 / Celery 任务 / OTel 可观测性      │  │
   │  └──┬──────────────┬──────────────┬───────────────┬────────┘  │
   └─────┼──────────────┼──────────────┼───────────────┼───────────┘
         ▼              ▼              ▼               ▼
   ┌──────────┐  ┌──────────┐  ┌──────────────┐  ┌──────────────┐
   │ Postgres │  │  Redis   │  │   Celery     │  │  大模型服务   │
   │ 17+pgv   │  │ 画布缓存/ │  │ worker+beat │  │ OpenAI兼容    │
   │  :5432   │  │ 记忆/队列 │  │ RAG/记忆抽取 │  │              │
   │ +MinIO   │  │  :6379   │  │ /权益/评测    │  └──────────────┘
   └──────────┘  └──────────┘  └──────┬───────┘
                                      ▼
                              ┌──────────────┐
                              │ 外部租户工具  │  ◄── SSRF 防护 + 调用网关
                              │ HTTP / MCP   │      （MCP 会话保持）
                              └──────────────┘
```

- **后端**：Python 3.12 + FastAPI，两个独立站点（admin / user），代码按 DDD 分层（web → application → domain ← infrastructure），共享同一套业务与引擎层
- **管理端前端**：React 18 + Ant Design 5 + Semi UI + @flowgram.ai 画布
- **用户端前端**：React 18 + Ant Design 5 + react-markdown 对话渲染
- **数据层**：PostgreSQL 17（pgvector）+ Redis 7 + Celery（RAG ingest / 长期记忆抽取 / 权益与评测周期任务）+ MinIO 对象存储（可切本地）

### 功能预览（界面截图）

以下截图来自本地运行环境（演示数据），按「平台管理员 → 租户管理员 → 最终用户」三种视角展示。

**平台管理员（管理端）**

| 应用管理 | 画布编排 |
| --- | --- |
| ![应用管理](docs/assets/screenshots/admin-apps.png) | ![画布编排](docs/assets/screenshots/admin-canvas.png) |

| 应用市场 | 资源（工具 / 提示词 / 技能 / 知识） |
| --- | --- |
| ![应用市场](docs/assets/screenshots/admin-marketplace.png) | ![资源管理](docs/assets/screenshots/admin-resources.png) |

| 租户管理 | 审计日志 |
| --- | --- |
| ![租户管理](docs/assets/screenshots/admin-tenants.png) | ![审计日志](docs/assets/screenshots/admin-audit.png) |

**租户管理员（管理端租户子域）**：管理本租户用户、角色、授权与已开通应用。

| 已开通应用 | 用户管理 |
| --- | --- |
| ![租户应用](docs/assets/screenshots/tenant-apps.png) | ![租户用户](docs/assets/screenshots/tenant-users.png) |

**最终用户（用户端门户）**：浏览授权应用，直接对话（流式输出）或运行工作流。

| 我的应用 | 对话运行 |
| --- | --- |
| ![我的应用](docs/assets/screenshots/user-apps.png) | ![对话运行](docs/assets/screenshots/user-chat.png) |

### 启动步骤

> 前提：已安装 **Git、Docker Desktop、Python 3.12、uv、Node.js 20+/22+、pnpm 11**。详见 [准备软件](docs/getting-started.md#2-准备软件)。

```bash
# 1. 拉代码
git clone https://github.com/miragesky2049/boxia-agent.git
cd boxia-agent

# 2. 启动数据库与 Redis（Docker 一键起；两个编排共用外部网络 public-infra，首次执行一次）
docker network create public-infra
docker compose -f backend/docker/postgresql/docker-compose.yml up -d
docker compose -f backend/docker/redis/docker-compose.yml up -d

# 3. 初始化后端配置 + 依赖 + 数据库表
cd backend
cp .env.example .env
uv sync --python 3.12.10
uv run alembic upgrade head

# 4. 创建第一个管理员（按提示输入自己的强密码，勿用文档或他人示例中的密码）
uv run python -m scripts.create_admin

# 5. 启动后端（四个终端，或用一键脚本）
uv run uvicorn web.app_admin:app --reload                       # 终端 A：管理端 :8000
uv run uvicorn web.app_user:app --reload --port 8001            # 终端 B：用户端 :8001
uv run celery -A internal.infrastructure.celery_app worker --loglevel=info -Q rag  # 终端 C：异步任务 worker（RAG ingest + 权益周期任务）
uv run celery -A internal.infrastructure.celery_app beat --loglevel=info           # 终端 D：定时任务调度器

# 6. 启动前端（新终端，回到仓库根目录）
cd frontend/admin && pnpm install && pnpm run dev              # 管理端 http://localhost:5173
cd ../user && pnpm install && pnpm run dev                      # 用户端 http://localhost:5174（可选）
```

浏览器打开 <http://localhost:5173>，用 `admin` + 第 4 步设置的密码登录，**首次登录强制改密**。

> **一键启动脚本**（需要 Git Bash）：在仓库根目录执行 `./ops/dev.sh`，会自动完成第 2~5 步，并额外启动 Redis、Celery worker（RAG + 权益周期任务）与 beat 定时调度器（权益生效/到期流转、宽限期回收、对账），同时清理上次运行残留的 Vite / Uvicorn 端口占用（仍需先创建管理员）。

### 端口一览

| 服务            | 本地地址                              | 使用方               |
|-----------------|---------------------------------------|----------------------|
| 管理端前端      | http://localhost:5173                 | 平台/租户管理员      |
| 用户端前端      | http://localhost:5174                 | 普通员工             |
| 管理端后端 API  | http://127.0.0.1:8000                 | 管理端前端调用       |
| 用户端后端 API  | http://127.0.0.1:8001                 | 用户端前端调用       |
| 后端接口文档    | http://127.0.0.1:8000/docs            | Swagger（开发环境）  |
| PostgreSQL      | 127.0.0.1:5432                        | 后端                 |
| Redis           | 127.0.0.1:6379                        | 记忆 / Celery        |

### 相关文档

- 搭建第一个应用 → [画布编排快速上手](docs/features.md#画布编排快速上手)
- 为应用接入外部接口（HTTP / MCP）→ [工具接入快速上手](docs/features.md#工具接入快速上手)
- 启动或运行遇到问题 → [常见问题](docs/getting-started.md#4-常见问题)
- 修改代码 → [目录结构与代码分层](docs/development.md#5-目录结构与代码分层)
- 查看完整依赖版本 → [技术栈清单](docs/development.md#技术栈清单)
- 部署上线 → [生产环境部署](docs/deployment.md#14-生产环境部署)
- 面试或对外讲解 → [面试讲解指南](docs/interview.md#13-面试讲解指南)

---

## 技术栈一览

| 层 | 关键选型 | 用在哪 |
| --- | --- | --- |
| **后端运行时** | Python 3.12、FastAPI 0.115、Uvicorn | `web.app_admin:app` / `web.app_user:app` 两个 ASGI 站点 |
| **ORM / 迁移** | SQLAlchemy 2.0、Alembic、psycopg 3 | 仓储、UnitOfWork、行级多租户过滤 |
| **图运行时** | LangGraph 1.2、langgraph-checkpoint-postgres | DAG 编译执行、断点恢复、调试 / 试运行 SSE |
| **Agent 与工具** | FastMCP 4、httpx（HTTP/2 + keep-alive） | ReAct 对话循环、MCP client、统一工具调用网关（ToolGateway） |
| **RAG** | pgvector、pymilvus（可选）、pypdf、python-docx | 文档切分（chunking）→ 向量化（embedding）→ 向量召回 → cross-encoder 精排 |
| **异步任务** | Celery 5（Redis broker）、celery beat | RAG ingest、长期记忆抽取、评测抽样、权益生效 / 到期 / 宽限期回收 / 对账 |
| **缓存 / 短期记忆** | Redis 7（hiredis） | 多 DB 用途：短期记忆、Celery broker、结果后端 |
| **认证** | PyJWT、bcrypt | Access Token（30 min）+ Refresh Token（DB 存 SHA-256） |
| **可观测性** | OpenTelemetry（OTLP HTTP）、Prometheus、python-json-logger | 链路追踪、`/metrics`、结构化日志、请求 ID |
| **管理端前端** | React 18、TypeScript 5.8、Vite 5、Ant Design 5、Semi UI、@flowgram.ai/free-layout-editor、Zustand、Inversify、react-router 7 | 画布编排、资源 / 工具 / 授权 / 租户 / 审计管理 |
| **用户端前端** | React 18、Ant Design 5、react-markdown + remark-gfm、highlight.js、react-router 7 | 应用市场卡片、对话流式渲染、Markdown + GFM |
| **对象存储** | MinIO（可切本地 fake） | 知识库原文、上传文件 |
| **生产反代** | Nginx 1.27-alpine（unprivileged） | SPA 静态资源、`/api` 反代、限流、安全响应头 |
| **容器与编排** | Docker（python:3.12-slim / node:24-alpine）、Docker Compose | `ops/docker-compose.yml` 一键启动 db / redis / migrate / backend / celery / frontend |
| **质量门禁** | ruff、mypy、pytest、pre-commit（后端）；oxlint、prettier、vitest、Playwright（前端） | 提交前与 CI 统一检查 |

> 详细的版本、依赖清单与目录映射见 [docs/development.md §技术栈清单](docs/development.md#技术栈清单)。

---

> 建议在 **Git Bash**（Windows）、macOS 或 Linux 终端中执行本文命令。仓库中的 `ops/*.sh` 脚本需要 Bash；Windows 安装 [Git for Windows](https://git-scm.com/download/win) 即可获得 Git Bash。
>
> PowerShell 中的 `bash` 指向 WSL（`C:\Windows\System32\bash.exe`），而 Docker Desktop 自带的默认发行版 `docker-desktop` 没有 `/bin/bash`，直接执行会报 `execvpe(/bin/bash) failed: No such file or directory`。请改用 Git Bash，或显式指定 Git Bash 路径：`& "C:\Program Files\Git\bin\bash.exe" ops/dev.sh`。

---

## 应用模型概述

平台统一为 **应用（Application）** 模型，旧应用模型（agent/workflow/skill/component/prompt）链路已移除。理解以下 4 个概念即可上手：

| 概念 | 归属 | 说明 |
| --- | --- | --- |
| **应用 Application** | 平台（产品级） | 一个可视化画布 = 一张 DAG / agent_loop 图，存 `application` + `application_graph`；发布后生成不可变图版本。租户不直接建应用，而是开通实例 |
| **资源 Resource** | 平台或租户 | 工具、提示词、技能、知识四类统一存 `resource` 表；通过 `resource_grant` 开放给租户 |
| **租户实例 TenantApplicationInstance** | 租户 | 租户从市场自助开通产品级应用后生成的运行实例（含授权方式、配额、有效期、锁定的图版本），存 `tenant_application_instance` |
| **角色授权 RoleGrant** | 角色 | 角色可被授权资源（工具 / 提示词 / 技能 / 知识）；应用通过市场实例与可见范围控制 |

**两类管理端入口**：

- **产品级平台**（`platform.<root>`）：维护全部租户、产品级应用、资源、模型供应商与模型目录、审计日志
- **租户级管理端**（`<tenant>.<root>`）：维护本租户用户、角色、授权、组织架构、已开通应用

**用户端**（`<tenant>.<root>` 的 `/`）：普通员工登录后看到"我的应用"卡片，直接对话或运行。

**关键菜单**：应用管理（`/apps`）、应用市场（`/marketplace`）、资源管理（`/resources`）、工具（`/tools`）、授权（`/grants`）、角色（`/roles`）、用户（`/users`）、组织架构（`/departments`、`/employments`、`/mgmt-units`）、租户（`/tenants`）、审计（`/audit`）。

---

## 文档导航

| 分册 | 内容 | 适合谁 |
| --- | --- | --- |
| [docs/getting-started.md](docs/getting-started.md) | 1-4 章：项目定位、准备软件、首次启动、常见问题 | 首次本地运行 |
| [docs/development.md](docs/development.md) | 5-9 章：目录结构、断点调试、配置、权限安全、接口手册、数据库迁移 | 修改代码、查询配置 |
| [docs/features.md](docs/features.md) | 10 章：管理端功能（画布编排、工具接入快速上手） | 搭建第一个应用 |
| [docs/testing.md](docs/testing.md) | 11 章：测试与质量门禁 | CI / 提交前检查 |
| [docs/architecture.md](docs/architecture.md) | 12 章：系统运行流程（启动、多租户、登录、应用运行、令牌轮换、迁移） | 理解与讲解架构 |
| [docs/interview.md](docs/interview.md) | 13 章：面试讲解指南 | 面试 / 对外介绍 |
| [docs/deployment.md](docs/deployment.md) | 14 章：生产部署（HTTPS、备份、监控、回滚、RAG 依赖） | 生产上线与运维 |

---

## 许可证

本项目采用 [Apache License 2.0](./LICENSE) 开源。第三方组件（coze-studio，Apache-2.0）的版权与归属声明见 [NOTICE](./NOTICE)。
