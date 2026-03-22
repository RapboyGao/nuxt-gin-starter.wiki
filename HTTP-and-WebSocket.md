# HTTP and WebSocket

## English

### HTTP Style

This starter follows an endpoint-first style.

The usual flow is:

1. define request and response types in Go
2. declare endpoints with `endpoint.NewEndpoint...`
3. collect them into `AllEndpoints`
4. hand them to `runtime.DefaultAPIServerConfig(...)`

### HTTP Design Guidance

Typical endpoint responsibilities:

- define route metadata
- parse transport input
- call the service layer
- return normalized output

Try not to bury large business workflows directly inside `server/api/`.

### WebSocket Style

The starter uses:

- `endpoint.WebSocketMessage`

as the shared envelope shape.

The endpoint declares message types such as:

- `create`
- `update`
- `delete`
- `list`
- `sync`
- `system`
- `error`

### Why Keep Both HTTP and WebSocket

They solve different problems:

- HTTP
  - better for standard CRUD
  - easier to inspect and debug
  - good for initial page data
- WebSocket
  - better for realtime sync
  - better for broadcast-driven updates
  - useful for interactive demos and dashboards

The Product demo intentionally keeps both so you can choose:

- HTTP only
- WebSocket only
- a mixed model

### Service Layer Role

The shared Product logic is already moved into:

- `server/service/product_service.go`

This keeps:

- validation consistent
- HTTP and WebSocket semantics aligned
- persistence behavior in one place

### Generated Frontend Clients

The generated frontend files are:

- `vue/composables/auto-generated-api.ts`
- `vue/composables/auto-generated-types.ts`
- `vue/composables/auto-generated-ws.ts`

Recommended practice:

- do not edit generated files manually
- change Go definitions first
- regenerate by restarting or rebuilding
- wrap generated helpers locally instead of modifying generated output

## 中文

### HTTP 风格

这个 starter 采用 endpoint-first 风格。

常见流程是：

1. 先在 Go 中定义请求和响应结构
2. 再用 `endpoint.NewEndpoint...` 声明接口
3. 收集到 `AllEndpoints`
4. 交给 `runtime.DefaultAPIServerConfig(...)`

### HTTP 设计建议

一个典型 endpoint 更适合承担这些职责：

- 定义路由元信息
- 解析传输层输入
- 调用 service 层
- 返回规范化输出

尽量不要把大块业务流程直接塞进 `server/api/`。

### WebSocket 风格

当前 starter 使用：

- `endpoint.WebSocketMessage`

作为统一的消息信封。

端点会声明这些消息类型，例如：

- `create`
- `update`
- `delete`
- `list`
- `sync`
- `system`
- `error`

### 为什么同时保留 HTTP 和 WebSocket

两者解决的问题不同：

- HTTP
  - 更适合标准 CRUD
  - 更容易调试和查看
  - 更适合首屏取数
- WebSocket
  - 更适合实时同步
  - 更适合广播驱动的更新
  - 适合交互式演示和面板

Product 示例故意同时保留两者，方便你根据项目需要选择：

- 只保留 HTTP
- 只保留 WebSocket
- 混合模式

### Service 层的作用

当前 Product 的共享逻辑已经下沉到：

- `server/service/product_service.go`

这样可以保证：

- 校验逻辑一致
- HTTP 和 WebSocket 语义一致
- 持久化逻辑集中在一处

### 生成的前端客户端

生成文件位于：

- `vue/composables/auto-generated-api.ts`
- `vue/composables/auto-generated-types.ts`
- `vue/composables/auto-generated-ws.ts`

推荐做法：

- 不手改生成文件
- 先修改 Go 定义
- 通过重启或重建来重新生成
- 在本地封装这些生成 helper，而不是直接改生成产物
