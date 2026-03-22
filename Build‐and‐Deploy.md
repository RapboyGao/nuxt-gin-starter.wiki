# Build and Deploy

## English

### Default Build

```bash
pnpm build
```

or:

```bash
bun run build
```

This goes through `nuxt-gin-tools`.

### What the Build Command Does

In the default path, the CLI can:

- build the Go server
- build the Nuxt frontend
- assemble the bundle
- generate the compressed archive

Depending on config and whether the shell is interactive, it may also show build prompts.

### Advanced Bootstrap Pattern

If you want to separate TS export from server construction, you can use:

```go
cfg := runtime.DefaultAPIServerConfig(api.AllEndpoints, api.AllWebSocketEndpoints)
cfg.ExportTSOnRun = false
cfg.Server = runtime.ServerRuntimeConfig{
	GinPort:  8099,
	NuxtPort: 3000,
	BaseUrl:  "/web",
}

if err := runtime.ExportTypesFromConfig(cfg); err != nil {
	panic(err)
}

engine, err := runtime.BuildServerFromConfig(cfg)
if err != nil {
	panic(err)
}

if err := engine.Run(":8099"); err != nil {
	panic(err)
}
```

Use this when:

- CI should export TS before frontend checks
- startup should not have export side effects
- runtime config must be injected programmatically

### What the Packaged Output Still Depends On

The starter still keeps:

- `server.config.json`

because packaged runtime still uses it for:

- `ginPort`
- `nuxtPort`
- `baseUrl`

### Deployment Patterns

#### Small direct deployment

- deploy the packaged output
- keep `server.config.json`
- supervise the service with a process manager

#### Container deployment

- include the Go binary and Nuxt build output in the image
- mount `server.config.json` as environment-specific config
- persist the database directory separately

### Pre-deploy Checklist

1. verify `server.config.json`
2. verify `baseUrl` matches reverse proxy settings
3. verify database directory is writable
4. verify generated `vue/composables/` files are current
5. run `go test ./...`

## 中文

### 默认构建

```bash
pnpm build
```

或：

```bash
bun run build
```

这个流程由 `nuxt-gin-tools` 执行。

### build 命令会做什么

默认流程下，CLI 可能会：

- 构建 Go 服务
- 构建 Nuxt 前端
- 组装 bundle
- 生成压缩包

如果当前环境是交互式终端，并且配置没有写死，CLI 也可能弹出构建选项 prompt。

### 高级启动模式

如果你想把 TS 导出和服务构建拆开，可以这样写：

```go
cfg := runtime.DefaultAPIServerConfig(api.AllEndpoints, api.AllWebSocketEndpoints)
cfg.ExportTSOnRun = false
cfg.Server = runtime.ServerRuntimeConfig{
	GinPort:  8099,
	NuxtPort: 3000,
	BaseUrl:  "/web",
}

if err := runtime.ExportTypesFromConfig(cfg); err != nil {
	panic(err)
}

engine, err := runtime.BuildServerFromConfig(cfg)
if err != nil {
	panic(err)
}

if err := engine.Run(":8099"); err != nil {
	panic(err)
}
```

适用场景：

- CI 中先导出 TS 再做前端检查
- 启动服务时不希望带导出副作用
- 运行时配置必须通过代码动态注入

### 打包产物仍依赖什么

当前 starter 仍然保留：

- `server.config.json`

因为打包后的运行时仍然会用它提供：

- `ginPort`
- `nuxtPort`
- `baseUrl`

### 推荐部署模式

#### 小型直接部署

- 直接部署打包产物
- 保留 `server.config.json`
- 用进程管理器守护服务

#### 容器化部署

- 镜像里包含 Go 二进制和 Nuxt 构建产物
- 将 `server.config.json` 作为环境相关配置挂载
- 数据库目录单独做持久化

### 部署前检查清单

1. 检查 `server.config.json`
2. 检查 `baseUrl` 是否和反向代理一致
3. 检查数据库目录是否可写
4. 检查 `vue/composables/` 生成文件是否为最新
5. 运行 `go test ./...`
