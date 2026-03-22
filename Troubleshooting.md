# Troubleshooting

## English

### 1. Port startup errors

Check:

- `server.config.json`
- whether old processes still occupy `ginPort` or `nuxtPort`

If you enabled:

- `killPortBeforeDevelop: true`

then the CLI will try to clean those ports before startup.

### 2. Frontend page returns 404

Check:

- `baseUrl` inside `server.config.json`
- whether `nuxt.config.ts` is aligned with it

The current starter uses:

```json
"/web"
```

so the page entry is normally:

```text
http://localhost:3000/web
```

### 3. Generated API or WebSocket files do not refresh

Check:

- whether the Go process actually restarted
- whether `main.go` still uses `RunServerFromConfig(...)`
- whether `ExportTSOnRun` was changed to `false`

If you switched to the advanced flow, call:

- `ExportTypesFromConfig(...)`

explicitly.

### 4. HTTP and WebSocket behaviors diverge

The shared Product business logic already lives in:

- `server/service/product_service.go`

If you later add a rule only in HTTP or only in WebSocket, divergence will return.

Recommendation:

- keep shared business rules in the service layer
- keep `server/api/` focused on protocol and transport translation

### 5. Can `server.config.json` be deleted?

Technically, with the latest `nuxtGin`, yes.

Practically, for this starter, it is still better to keep it because:

- `nuxt.config.ts` reads it
- packaged runtime still reads it
- one shared baseline config is easier to maintain

### 6. Can `pnpm` and `bun` be mixed?

Best not to.

Recommendation:

- use one package manager per working tree
- if you switch, clean lockfiles and dependencies first

### 7. When should I use the advanced bootstrap flow?

If you are just developing the starter normally:

- use `RunServerFromConfig(...)`

If you need:

- separate TS export
- CI-only code generation
- programmatic runtime config injection

then switch to:

- `ExportTypesFromConfig(...)`
- `BuildServerFromConfig(...)`

## 中文

### 1. 启动时报端口错误

先检查：

- `server.config.json`
- 是否有旧进程占用了 `ginPort` 或 `nuxtPort`

如果你开启了：

- `killPortBeforeDevelop: true`

CLI 会在开发前尝试清理端口。

### 2. 前端页面打开 404

优先检查：

- `server.config.json` 里的 `baseUrl`
- `nuxt.config.ts` 是否与之对齐

当前 starter 默认使用：

```json
"/web"
```

所以页面入口通常是：

```text
http://localhost:3000/web
```

### 3. 生成的 API / WebSocket 文件没有刷新

检查：

- Go 进程是否真的重启
- `main.go` 是否仍然使用 `RunServerFromConfig(...)`
- `ExportTSOnRun` 是否被设成了 `false`

如果你已经切到了高级模式，就需要显式调用：

- `ExportTypesFromConfig(...)`

### 4. HTTP 和 WebSocket 行为出现分叉

当前 Product 的共享业务逻辑已经放在：

- `server/service/product_service.go`

如果你后续只改了 HTTP 或只改了 WebSocket，一致性问题就会重新出现。

建议：

- 共享业务规则继续放在 service 层
- `server/api/` 只负责协议和传输层转换

### 5. `server.config.json` 能不能删除

从最新版 `nuxtGin` 的能力来说，技术上可以。

但对这个 starter 来说，仍然更建议保留，因为：

- `nuxt.config.ts` 会读取它
- 打包产物运行时仍然会读取它
- 开发和部署共享一份基础配置更稳

### 6. `pnpm` 和 `bun` 能否混用

最好不要。

建议：

- 同一个工作目录固定使用一种包管理器
- 如果要切换，先清理锁文件和依赖目录

### 7. 什么时候应该用高级启动模式

如果你只是正常开发 starter：

- 用 `RunServerFromConfig(...)`

如果你需要：

- 拆分 TS 导出
- 在 CI 中单独跑生成
- 通过代码动态注入运行时配置

再切到：

- `ExportTypesFromConfig(...)`
- `BuildServerFromConfig(...)`
