# Nuxt Gin Starter Wiki

## English

Welcome to the `nuxt-gin-starter` wiki.

This starter is built for teams that want a typed, practical full-stack workflow around:

- Nuxt on the frontend
- Gin on the backend
- `nuxtGin` for endpoint-driven TypeScript export
- `nuxt-gin-tools` for local dev, build, and packaging

This project is not just a demo. It is intended to be a maintainable starting point with:

- one project shape for frontend and backend
- one runtime story
- one typed contract story for HTTP and WebSocket

### What This Starter Gives You

- Endpoint-first HTTP APIs in Go
- Typed WebSocket endpoints with generated client helpers
- Shared generated TypeScript schema output
- A `service` layer for transport-independent business logic
- A CLI workflow for dev, build, cleanup, and dependency updates
- A project layout that is small enough to understand but structured enough to scale

### Repository Responsibilities

These three repositories/packages have different responsibilities:

- `nuxtGin`
  - Go runtime
  - endpoint definitions
  - TypeScript export bridge
- `nuxt-gin-tools`
  - local development orchestration
  - build and pack commands
  - `nuxt-gin.config.ts` loading and CLI behavior
- `nuxt-gin-starter`
  - project layout
  - Product CRUD demo
  - Nuxt pages, Gin bootstrap, and example runtime config

### Recommended Reading Order

1. [Quick Start](./Quick-Start.md)
2. [Configuration](./Configuration.md)
3. [Development Workflow](./Development-Workflow.md)
4. [Architecture](./Architecture.md)
5. [HTTP and WebSocket](./HTTP-and-WebSocket.md)
6. [Build and Deploy](./Build-and-Deploy.md)
7. [Troubleshooting](./Troubleshooting.md)

### Main Entry Points

- Go entry: `main.go`
- Nuxt config: `nuxt.config.ts`
- CLI config: `nuxt-gin.config.ts`
- runtime fallback config: `server.config.json`
- endpoint definitions: `server/api/`
- business logic: `server/service/`
- models and DB setup: `server/model/`
- generated frontend clients: `vue/composables/`

## 中文

欢迎来到 `nuxt-gin-starter` 的 Wiki。

这个 starter 面向的是想把前后端放在同一套开发节奏中的团队，核心组合是：

- 前端使用 Nuxt
- 后端使用 Gin
- `nuxtGin` 负责 endpoint 驱动的 TS 导出
- `nuxt-gin-tools` 负责本地开发、构建和打包

它不是一个只适合演示的示例项目，而是一套可以继续扩展的骨架，重点是：

- 前后端共享一个项目形态
- HTTP 与 WebSocket 共用一套类型化故事
- 运行时、构建期、打包期职责清晰

### 这个 Starter 提供什么

- 基于 Go endpoint 定义的 HTTP API
- 带类型的 WebSocket 端点和生成客户端
- 统一的 TypeScript 共享类型产物
- 脱离传输层的 `service` 业务逻辑层
- 统一的 CLI 开发、构建、清理、更新流程
- 足够小、容易理解，但又足够规整、适合长期演进的目录结构

### 仓库职责边界

这三个仓库或包各自负责的内容不同：

- `nuxtGin`
  - Go runtime
  - endpoint 定义
  - TypeScript 导出桥接
- `nuxt-gin-tools`
  - 本地开发命令协调
  - 构建与打包命令
  - `nuxt-gin.config.ts` 的读取和 CLI 行为
- `nuxt-gin-starter`
  - 项目骨架
  - Product CRUD 示例
  - Nuxt 页面、Gin 启动入口以及示例运行时配置

### 推荐阅读顺序

1. [Quick Start](./Quick-Start.md)
2. [Configuration](./Configuration.md)
3. [Development Workflow](./Development-Workflow.md)
4. [Architecture](./Architecture.md)
5. [HTTP and WebSocket](./HTTP-and-WebSocket.md)
6. [Build and Deploy](./Build-and-Deploy.md)
7. [Troubleshooting](./Troubleshooting.md)

### 主要入口

- Go 入口：`main.go`
- Nuxt 配置：`nuxt.config.ts`
- CLI 配置：`nuxt-gin.config.ts`
- 运行时回退配置：`server.config.json`
- endpoint 定义：`server/api/`
- 业务逻辑：`server/service/`
- 模型与数据库初始化：`server/model/`
- 前端生成客户端：`vue/composables/`
