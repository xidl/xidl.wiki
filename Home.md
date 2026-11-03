# XIDL Wiki

使用语法、生成目标和命令选项见 [XIDL 文档](https://xidl.netlify.app/)。Wiki
记录设计边界与提案；提案状态不代表已经发布。

## 版本化

1. [[API版本化的本质与xidl的做法]]：契约、实现架构与运行时的分工。
2. [[xidl版本化演进路线]]：当前能力、开放议题与验证入口。
3. [[版本适配器设计]]：可选 Chain 转换与 Route 的组合。
4. [[版本适配器存储值设计]]、[[版本适配器更新适配器设计]]、[[版本适配器继承结构设计]]、[[版本适配器隐含默认值设计]]：具体生成契约。

## Webhook

- [[Webhook-薄标记与HTTP复用-FRD]]：待评审的薄标记方案；复用普通
  HTTP，应用负责签名与投递。

## 编译器与 HTTP

- [[语义分析路线]]：语义事实的当前归属与演进约束。
- [[HTTP多表现形式与异常设计讨论]]：当前 HTTP 行为、异常与多表现形式的语料入口。
- [[HTTP-Stream-Lifecycle]]：终态、首项提交边界与操作异常。
- [[Cross-Target-Wire-Conformance]]：三种 SDK、服务端与生成 OpenAPI 的组合验证。
- [[TypeScript-Formatter-Integration]]：生成 TypeScript 产物的格式化边界。

## API documentation

- [[Versioned-API-Documentation]]: versioned HTTP reference publication.
- [[Documentation-Symbol-Links]]: scoped Markdown references to published IDL symbols.
