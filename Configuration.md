# Configuration

## English

### Overview

This starter mainly uses two configuration files:

- `nuxt-gin.config.ts`
- `server.config.json`

They solve different problems and should not be mixed casually.

### `nuxt-gin.config.ts`

This file is used by `nuxt-gin-tools`.

Current starter example:

```ts
import createNuxtGinConfig from 'nuxt-gin-tools/src/nuxt-gin';

export default createNuxtGinConfig({
  dev: {
    killPortBeforeDevelop: true,
    cleanupBeforeDevelop: false,
  },
  goWatch: {
    include: {
      ext: ['go', 'tpl', 'html'],
    },
  },
  pack: {},
});
```

#### Main sections

##### `dev`

Common fields:

- `killPortBeforeDevelop`
- `cleanupBeforeDevelop`

##### `goWatch`

Used to tune the Go watcher behavior.

Common fields include:

- `include.ext`
- `include.dir`
- `exclude.dir`
- `exclude.file`
- `exclude.regex`

##### `pack`

Used for build and packaging behavior.

### `server.config.json`

This file is used for runtime ports and base URL.

Current starter example:

```json
{
  "baseUrl": "/web",
  "nuxtPort": 3000,
  "ginPort": 8099
}
```

#### Field meanings

- `baseUrl`
  - frontend mount path
  - current starter default is `/web`
- `nuxtPort`
  - Nuxt dev port
- `ginPort`
  - Gin server port

### Is `server.config.json` required?

For the latest `nuxtGin`, not strictly.

If you already provide:

```go
cfg.Server = runtime.ServerRuntimeConfig{
	GinPort:  8099,
	NuxtPort: 3000,
	BaseUrl:  "/web",
}
```

then runtime no longer strictly depends on `server.config.json`.

But this starter still recommends keeping it because:

- `nuxt.config.ts` reads it
- packaged runtime still uses it
- one shared runtime config is easier to maintain

### Config Precedence

#### Gin mode precedence

`nuxtGin` resolves mode in this order:

1. `cfg.GinMode`
2. `NUXT_GIN_MODE`
3. `GIN_MODE`
4. filesystem fallback

#### Runtime server config precedence

1. `cfg.Server`
2. `server.config.json`

### Recommended Strategy

- keep ports and `baseUrl` in `server.config.json`
- keep CLI behavior in `nuxt-gin.config.ts`
- only move runtime values into `cfg.Server` when you need dynamic injection

## 中文

### 配置总览

这个 starter 主要有两份配置：

- `nuxt-gin.config.ts`
- `server.config.json`

它们解决的问题不同，不建议随意混用。

### `nuxt-gin.config.ts`

这个文件由 `nuxt-gin-tools` 读取。

当前 starter 示例：

```ts
import createNuxtGinConfig from 'nuxt-gin-tools/src/nuxt-gin';

export default createNuxtGinConfig({
  dev: {
    killPortBeforeDevelop: true,
    cleanupBeforeDevelop: false,
  },
  goWatch: {
    include: {
      ext: ['go', 'tpl', 'html'],
    },
  },
  pack: {},
});
```

#### 主要部分

##### `dev`

常见字段：

- `killPortBeforeDevelop`
- `cleanupBeforeDevelop`

##### `goWatch`

用于控制 Go watcher 行为。

常见字段包括：

- `include.ext`
- `include.dir`
- `exclude.dir`
- `exclude.file`
- `exclude.regex`

##### `pack`

用于 build 和打包阶段的行为配置。

### `server.config.json`

这个文件用于运行时端口和 base URL。

当前 starter 示例：

```json
{
  "baseUrl": "/web",
  "nuxtPort": 3000,
  "ginPort": 8099
}
```

#### 字段含义

- `baseUrl`
  - 前端挂载路径
  - 当前 starter 默认值是 `/web`
- `nuxtPort`
  - Nuxt 开发端口
- `ginPort`
  - Gin 服务端口

### `server.config.json` 是否必须存在

对新版 `nuxtGin` 来说，不一定强制要求。

如果你已经在代码里显式提供：

```go
cfg.Server = runtime.ServerRuntimeConfig{
	GinPort:  8099,
	NuxtPort: 3000,
	BaseUrl:  "/web",
}
```

那么运行时就不再严格依赖 `server.config.json`。

但这个 starter 仍然建议保留它，因为：

- `nuxt.config.ts` 会读取它
- 打包后的运行时仍然会读取它
- 开发和部署共享一份配置更稳

### 配置优先级

#### Gin mode 优先级

`nuxtGin` 的 mode 解析顺序是：

1. `cfg.GinMode`
2. `NUXT_GIN_MODE`
3. `GIN_MODE`
4. 文件探测回退

#### 运行时端口配置优先级

1. `cfg.Server`
2. `server.config.json`

### 推荐策略

- 端口和 `baseUrl` 继续留在 `server.config.json`
- CLI 行为放在 `nuxt-gin.config.ts`
- 只有当你需要动态注入运行时配置时，再改成在代码里填 `cfg.Server`
