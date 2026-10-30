# Cross-target Wire Conformance

实现：[PR #455](https://github.com/xidl/xidl/pull/455)，对应
[#320](https://github.com/xidl/xidl/issues/320)；流生命周期见
[[HTTP-Stream-Lifecycle]]。

目标：同一份 IDL 的 Rust、Go、TypeScript SDK
可以访问任意一个目标的服务端，实际响应符合该 IDL 生成的 OpenAPI。

## 事实与职责

1. wire 名、字段存在性、类型和 HTTP bindings 来自 IDL 与既有 HIR。
2. 同语言 client/server 同时出错，也可能互相接受；必须跨语言调用。
3. 快照只能证明生成物变化；实际网络字节必须独立与生成的契约核对。

| Primitive             | 职责                                                   | 组合方式                                   |
| --------------------- | ------------------------------------------------------ | ------------------------------------------ |
| HIR / HTTP projection | 类型、wire 名、尺寸、raises 和 body/header/cookie 归属 | 供各目标和 OpenAPI 渲染                    |
| 目标语言 codec        | 依据生成类型编解码值                                   | 与 HTTP binding 或 stream frame codec 组合 |
| Hurl report           | 记录真实请求与响应字节                                 | 由 OpenAPIResponses 读取                   |
| Generated OpenAPI     | 当前版本的响应 schema                                  | 作为唯一 schema 校验来源                   |
| GeneratedSDKs         | 构建并复用每种语言的 SDK 旅程                          | 同一旅程访问三种服务端                     |

保留已有 Behave、Hurl、boilerplate 和
insta。无需新增测试向量格式、协议注册表、版本协商策略或另一份 wire 模型。

```text
split IDL -> HIR / HTTP projection
                   |
          +--------+---------+
          |                  |
    Rust / Go / TS        OpenAPI
          |                  |
  generated SDK x server     |
          |                  |
    shared Hurl -> report -> schema validation
```

## 验收入口

`bdd/features/data/wire_probe.idl`
包含独立的类型文件。一次生成提供三种语言的服务端、SDK 和
OpenAPI；应用通过生成类型处理输入和构造结果。

- 同一份 Hurl 验证 body、嵌套
  union、rename/skip、可选字段、二维固定数组、octet、整数与 Unicode 字符。
- 反例覆盖缺必填、null、错误字段名、分数、越界、数组短缺/过长、非法字符、未知
  union 标签及错误 payload。
- union 保留多个
  case、default，以及引号、反斜线和换行字符标签；同一分支可以同时声明显式 case
  和 default。
- 三种 SDK 分别访问三种服务端，覆盖普通调用、声明异常、header/cookie 和 SSE。
- Hurl 记录中的实际 JSON、文本、响应 header 和 SSE item/error body，使用生成的
  OpenAPI 校验。结构化流还必须含完整 terminal frame。

`http_exceptions` 继续验证 304、空 body、多个声明异常、重复
header/cookie、可选成员和框架错误回退。Go 的异常 body DTO 只含 HTTP projection
的 body 成员，绑定成员独立编码；字段名复用普通 Go 模型的命名规则。

版本化 catalog 与继承业务旅程复用 OpenAPIResponses，继续分别运行 chain 和
route。版本选择和业务规则仍归应用，不进入 codec 或验证器。

## Wire 约定

普通 union 使用 tag/data；octet sequence 使用数字数组；字符使用单个 Unicode
scalar；固定数组保持精确尺寸；缺失 optional 不输出字段。Rust union
用安全的活动成员 enum 保存 payload，显式 discriminator 与 default
分开保存，避免成员重叠或构造一个不存在的标签。

Go HTTPFailure 组合 status、JSON body 与 HTTP headers。普通 HTTP
使用三者；stream error frame 只编码 status/body。绑定 header/cookie
的异常在流操作语义投影时即被拒绝，不能在流提交以后补出这些数据。

64 位整数保持 JSON number，遵循
[#335 的决定](https://github.com/xidl/xidl/issues/335)。JavaScript
的精度限制不改变 wire 类型；需要精确大数的契约声明
string，由应用解析。校验器仍检查整数性和 IDL 范围，64
位上界使用可精确表示的排他边界。

## 范围

这组旅程验证列出的公共能力。它不表示所有 IDL 构造和所有目标组合都已覆盖。HTTP
representation union、raw byte、WebSocket 与独立版本适配器保留各自的支持边界。

生成器改动先审查 insta diff，再核对 SDK 编译与真实旅程。以后新增 wire
差异应补入已有业务语料；需要暂时保留的差异，用 known_divergence 标记并关联开放
issue。
