# Development Workflow

## English

### Default Dev Mode

```bash
pnpm dev
```

or:

```bash
bun run dev
```

`nuxt-gin-tools` coordinates:

- optional cleanup
- optional port cleanup
- Nuxt startup
- Go watcher startup

### Common Variants

#### Frontend only

```bash
pnpm exec nuxt-gin dev --skip-go
```

#### Go only

```bash
pnpm exec nuxt-gin dev --skip-nuxt
```

#### Skip cleanup

```bash
pnpm exec nuxt-gin dev --no-cleanup
```

### How Generated Files Refresh

The current starter uses:

- `RunServerFromConfig(...)`

That means TypeScript export happens during server startup.

If you change:

- HTTP request or response types
- WebSocket message shapes
- endpoint definitions

then restarting the Go side should refresh generated files under `vue/composables/`.

### When to Switch to Advanced Mode

Switch to:

- `ExportTypesFromConfig(...)`
- `BuildServerFromConfig(...)`

when you want to:

- separate TS export into CI
- avoid export side effects during local startup
- construct a Gin engine without running the full runtime startup path

### Dependency Updates

```bash
pnpm update:dep
```

or:

```bash
bun run update:dep
```

The CLI can use config, explicit options, or interactive prompts depending on the current setup.

### Cleanup

```bash
pnpm cleanup
```

or:

```bash
bun run cleanup
```

If no explicit cleanup scope is configured, the CLI may prompt for the intended cleanup mode.

## 中文

### 默认开发模式

```bash
pnpm dev
```

或：

```bash
bun run dev
```

`nuxt-gin-tools` 会统一协调：

- 可选清理
- 可选端口清理
- Nuxt 启动
- Go watcher 启动

### 常见变体

#### 只跑前端

```bash
pnpm exec nuxt-gin dev --skip-go
```

#### 只跑 Go

```bash
pnpm exec nuxt-gin dev --skip-nuxt
```

#### 跳过清理

```bash
pnpm exec nuxt-gin dev --no-cleanup
```

### 生成文件如何刷新

当前 starter 使用的是：

- `RunServerFromConfig(...)`

这意味着 TS 导出会在服务启动时执行。

如果你修改了：

- HTTP 请求或响应结构
- WebSocket 消息结构
- endpoint 定义

那么重启 Go 侧后，`vue/composables/` 下的生成文件应当同步刷新。

### 什么时候切到高级模式

当你需要这些能力时：

- 把 TS 导出拆到 CI
- 本地启动时不想再执行导出副作用
- 只想构建 Gin engine，而不走完整运行路径

就应改用：

- `ExportTypesFromConfig(...)`
- `BuildServerFromConfig(...)`

### 更新依赖

```bash
pnpm update:dep
```

或：

```bash
bun run update:dep
```

CLI 会根据配置、显式选项或交互式 prompt 决定更新策略。

### 清理

```bash
pnpm cleanup
```

或：

```bash
bun run cleanup
```

如果配置里没有明确清理范围，CLI 可能会弹出交互式选择。
