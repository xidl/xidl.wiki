# HTTP Stream Lifecycle

实现：[PR #455](https://github.com/xidl/xidl/pull/455)，对应
[#322](https://github.com/xidl/xidl/issues/322)。

目标：让客户端区分正常完成、业务失败、主动取消和传输中断；同一操作声明的异常，在首个输出前后保持同一类型与
JSON 契约。

## 最小事实

1. HTTP headers
   一旦提交，就不能再改变状态码。因此必须先取得并序列化第一个业务项，再提交成功响应。
2. 收到部分数据不能证明生产者已完成。因此结构化流需要明确的终止帧，EOF
   本身不能代表成功。
3. 错误类型已经存在于操作的 raises 和逐版本 HTTP
   投影中。因此流错误复用这些数据，不再维护第二份错误注册表。

## 组合边界

| Primitive                          | 唯一职责                                             | 组合方式                                         |
| ---------------------------------- | ---------------------------------------------------- | ------------------------------------------------ |
| 既有 HTTP operation/exception 投影 | 决定当前版本的类型、状态码与 wire body               | 同时供 HTTP 错误响应和流错误帧使用               |
| Frame codec                        | 编解码 next、complete、error、heartbeat              | 与业务 item codec 组合，不决定业务规则           |
| Stream outcome                     | 只记录一次 Completed、Failed、Cancelled、Interrupted | reader、writer、取消和资源清理共享同一终态       |
| Host transport                     | 建立请求、读取 body、flush、关闭资源                 | Rust/Axum、Go/HTTP、TS Request/Response 各自实现 |

必须保留：既有 stream 注解、现有 HTTP HIR、逐操作 raises、明确终止和资源所有权。

不增加：新注解、全局错误匹配器、业务异常猜测、自动重试、存储事务、版本头选择策略。

```text
IDL + selected version
          |
   HTTP HIR + projected raises
          |
   operation exception codec
        |                         |
HTTP status + JSON      terminal error {status, body}
        |                         |
        +----- frame codec + lifecycle + host transport
```

## Wire 与首项边界

- 结构化 server stream 默认 GET + SSE；client stream 默认 POST +
  NDJSON，沿用现有 HIR 默认值。
- next 必须携带 data，零、false 和 null 是值，不是缺失。
- SSE complete 使用 data 行，确保符合标准的 SSE 消费者也能分派该事件。
- error 使用操作异常的 HTTP status 和投影后的 JSON body；无 body 异常在帧内使用
  null。
- 状态码沿用现有 HTTP 异常的 300–599 范围，包括无 body 的 304；首项前返回普通
  HTTP 响应，首项后由 error 帧携带该状态码。
- complete 或 error 只能结束一次；之后的字节不再产生业务项。
- 没有完整终止帧的 EOF、损坏帧或网络断开是 Interrupted，不能冒充正常 EOF。
- 序列化首项失败时返回 HTTP 错误；首项之后序列化失败时发送 runtime error
  帧，停止生产，不补 null，不再发送 complete。
- SSE comments 与 NDJSON heartbeat 不进入业务流。发送频率由应用或 runtime 配置。
- Go 每帧 flush；各宿主和代理是否缓冲仍需应用部署验证。

异常成员若绑定 header/cookie，则流操作在语义投影阶段拒绝；已提交的 headers
无法承载后续异常成员。WebSocket/bidi 与 raw response stream
不冒用结构化流的错误协议，仍拒绝 raises。Raw upload 的普通 HTTP
最终响应可以声明异常。

## 一个导出/导入旅程

```text
1. HTTP 请求进入生成路由，解码请求，应用鉴权
2. 调用领域服务；尚未产出数据时 Conflict -> HTTP 409
3. 取得并编码首个导出项，成功后提交 SSE 200
4. 后续项与心跳交错；心跳不触发业务处理
5. 后续 Conflict -> error {status:409, body:...}，停止生产并释放 source
6. SDK 使用该操作的异常 codec 恢复 Conflict，保留此前已读项
7. 正常路径收到 complete 才成功；断线是 Interrupted，消费者取消是 Cancelled
```

导入同样必须读到 complete
才能声明输入完整。重复记录、负数量等业务规则由领域服务拒绝；是否先暂存、完成后提交事务，由应用决定。取消不等于回滚。

## 验证与维护

- 同一份多文件 IDL 生成 Rust、Go、TS，三种 SDK 分别访问三种服务端。
- Hurl 比较首项前后异常、嵌套 wire rename、无 body
  异常、空流、重复导入、缺终止帧和缺 data。
- runtime 测试验证 flush、截断、心跳、取消、资源只释放一次、序列化失败及终态不被
  cleanup 覆盖。
- 生成快照验证多模块、多版本的异常集合；旧版本不获得新版才存在的异常。
- Frame、业务 item codec、HTTP
  异常投影保持独立，新目标只需要实现这些边界的渲染和传输。

## 范围与限制

更新边界：结构化 NDJSON 从旧 runtime 的裸 JSON
行切换到明确的控制帧；客户端和服务端须一起更新 runtime 并重新生成
SDK。旧裸行不会作为兼容分支继续接受。

本提案覆盖当前三个 REST 目标支持的结构化 SSE 响应与 NDJSON 请求。可指定 codec
不代表所有生成目标实现所有 codec 组合。Raw byte 的 EOF
仍表示字节流结束。WebSocket 有独立 close 协议。

[#320](https://github.com/xidl/xidl/issues/320) 的跨目标值校验与实际 OpenAPI
验收一并在 PR #455 完成，见
[[Cross-Target-Wire-Conformance]]；[#324](https://github.com/xidl/xidl/issues/324)
的帧版本转换不在此实现。OpenAPI 规范选择由已完成的
[#336](https://github.com/xidl/xidl/issues/336) /
[#352](https://github.com/xidl/xidl/pull/352) 负责。

恢复游标、重放、自动重试、业务幂等、持久化和心跳调度均由应用组合。遇到中断，调用方收到明确错误，并由产品决定是否发起新的操作；生成器不悄悄重试部分成功的业务。

## 依据

- [Issue #322](https://github.com/xidl/xidl/issues/322)
- [WHATWG SSE interpretation](https://html.spec.whatwg.org/multipage/server-sent-events.html#event-stream-interpretation)：空事件、comments、完整事件与
  EOF 边界。
- [Go ResponseController](https://pkg.go.dev/net/http#ResponseController)：宿主
  flush 与 wrapper 支持。
- [WHATWG Streams](https://streams.spec.whatwg.org/)：消费、背压与取消。
- [HTTP Stream RFC](https://xidl.netlify.app/rfc/http-stream/) 与
  [HTTP Streaming](https://xidl.netlify.app/rest/stream/) 随实现更新。
