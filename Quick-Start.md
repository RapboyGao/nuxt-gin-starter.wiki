# Quick Start

## English

### Requirements

- Go `1.24+`
- Node.js `20+` or a compatible runtime
- either `pnpm` or `bun`

### Install Dependencies

Pick one package manager and stick to it inside the same working tree.

#### pnpm

```bash
pnpm install
```

#### bun

```bash
bun install
```

### Start Development

#### pnpm

```bash
pnpm dev
```

#### bun

```bash
bun run dev
```

This starts:

- the Nuxt dev server
- the Go watcher and restart loop
- TypeScript export for generated API and WebSocket clients

### First URLs to Check

- frontend: `http://localhost:3000/web`
- backend base: `http://localhost:8099`

The current starter uses:

- `baseUrl: "/web"`
- `nuxtPort: 3000`
- `ginPort: 8099`

from `server.config.json`.

### Files to Understand First

- `main.go`
  - bootstraps the Go app
- `nuxt-gin.config.ts`
  - configures `nuxt-gin-tools`
- `server.config.json`
  - runtime fallback config for ports and base URL
- `nuxt.config.ts`
  - reads the frontend-facing runtime settings

### Generated Files You Should Expect

After startup, these files should exist or refresh under `vue/composables/`:

- `auto-generated-api.ts`
- `auto-generated-types.ts`
- `auto-generated-ws.ts`

### Common Commands

```bash
pnpm dev
pnpm build
pnpm cleanup
pnpm update:dep
```

or:

```bash
bun run dev
bun run build
bun run cleanup
bun run update:dep
```

## 中文

### 环境要求

- Go `1.24+`
- Node.js `20+` 或兼容运行时
- `pnpm` 或 `bun`

### 安装依赖

同一个工作目录建议只固定使用一种包管理器。

#### pnpm

```bash
pnpm install
```

#### bun

```bash
bun install
```

### 启动开发环境

#### pnpm

```bash
pnpm dev
```

#### bun

```bash
bun run dev
```

这会启动：

- Nuxt 开发服务
- Go watcher 和自动重启流程
- API / WebSocket 对应的 TS 生成

### 首先应检查的地址

- 前端：`http://localhost:3000/web`
- 后端基础地址：`http://localhost:8099`

当前 starter 默认从 `server.config.json` 使用：

- `baseUrl: "/web"`
- `nuxtPort: 3000`
- `ginPort: 8099`

### 最先需要理解的几个文件

- `main.go`
  - Go 服务启动入口
- `nuxt-gin.config.ts`
  - `nuxt-gin-tools` 配置
- `server.config.json`
  - 端口和 base URL 的运行时回退配置
- `nuxt.config.ts`
  - 前端运行时配置入口

### 启动后应该看到的生成文件

服务启动后，`vue/composables/` 下通常会生成或刷新：

- `auto-generated-api.ts`
- `auto-generated-types.ts`
- `auto-generated-ws.ts`

### 常用命令

```bash
pnpm dev
pnpm build
pnpm cleanup
pnpm update:dep
```

或：

```bash
bun run dev
bun run build
bun run cleanup
bun run update:dep
```
