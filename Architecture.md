# Architecture

## English

### Project Layout

```text
.
├── main.go
├── nuxt-gin.config.ts
├── nuxt.config.ts
├── server.config.json
├── server/
│   ├── api/
│   ├── model/
│   └── service/
└── vue/
    ├── components/
    ├── composables/
    └── pages/
```

### Backend Layers

#### `server/api`

This layer is responsible for:

- defining HTTP endpoints
- defining WebSocket endpoints
- assembling `AllEndpoints`
- assembling `AllWebSocketEndpoints`

This should stay close to protocol and transport concerns. Avoid pushing large business rules into this folder.

#### `server/service`

This layer is responsible for:

- reusable business logic
- validation-driven CRUD behavior
- keeping HTTP and WebSocket consistent

In the current starter, Product CRUD logic has already been moved here.

#### `server/model`

This layer is responsible for:

- GORM models
- DB bootstrap
- persistence setup

### Frontend Structure

#### `vue/pages`

Nuxt page entries.

#### `vue/components`

UI components and demos.

#### `vue/composables`

This directory contains two categories of files:

- generated files exported by `nuxtGin`
- local composition helpers

Important generated files:

- `auto-generated-api.ts`
- `auto-generated-types.ts`
- `auto-generated-ws.ts`

### Runtime Flow

1. `main.go` calls `runtime.DefaultAPIServerConfig(...)`
2. endpoint and websocket lists are collected
3. `RunServerFromConfig(...)` resolves runtime config
4. TypeScript files are exported
5. Gin routes are registered
6. the Go server starts
7. Nuxt is coordinated by `nuxt-gin-tools`

### Configuration Boundaries

#### `nuxt-gin.config.ts`

Use this for:

- dev behavior
- Go watcher behavior
- build and pack behavior

#### `server.config.json`

Use this for:

- `ginPort`
- `nuxtPort`
- `baseUrl`

The starter intentionally keeps this file so:

- Go runtime
- Nuxt config
- packaged output

can all share the same basic runtime settings.

## 中文

### 项目结构

```text
.
├── main.go
├── nuxt-gin.config.ts
├── nuxt.config.ts
├── server.config.json
├── server/
│   ├── api/
│   ├── model/
│   └── service/
└── vue/
    ├── components/
    ├── composables/
    └── pages/
```

### 后端分层

#### `server/api`

这一层负责：

- 定义 HTTP endpoint
- 定义 WebSocket endpoint
- 组装 `AllEndpoints`
- 组装 `AllWebSocketEndpoints`

这里更接近协议层和传输层，不应该塞太多复杂业务逻辑。

#### `server/service`

这一层负责：

- 复用业务逻辑
- 基于统一校验后的 CRUD 行为
- 保持 HTTP 和 WebSocket 的语义一致

当前 starter 里的 Product CRUD 共享逻辑已经下沉到这里。

#### `server/model`

这一层负责：

- GORM 模型
- 数据库初始化
- 持久化基础设施

### 前端结构

#### `vue/pages`

Nuxt 页面入口。

#### `vue/components`

UI 组件和演示组件。

#### `vue/composables`

这里包含两类文件：

- `nuxtGin` 导出的生成文件
- 本地组合式工具

关键生成文件：

- `auto-generated-api.ts`
- `auto-generated-types.ts`
- `auto-generated-ws.ts`

### 运行流程

1. `main.go` 调用 `runtime.DefaultAPIServerConfig(...)`
2. 收集 HTTP 和 WebSocket endpoint 列表
3. `RunServerFromConfig(...)` 解析运行时配置
4. 导出 TypeScript 文件
5. 注册 Gin 路由
6. 启动 Go 服务
7. `nuxt-gin-tools` 协调 Nuxt 启动

### 配置职责边界

#### `nuxt-gin.config.ts`

用于：

- dev 行为
- Go watcher 行为
- build 和 pack 行为

#### `server.config.json`

用于：

- `ginPort`
- `nuxtPort`
- `baseUrl`

starter 保留这个文件的原因是为了让：

- Go 运行时
- Nuxt 配置
- 打包产物

共享同一份基础运行时配置。
