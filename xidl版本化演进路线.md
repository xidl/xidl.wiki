# xidl 版本化演进路线

本文记录当前能力和开放方向，按 2026-10-29 的
[master](https://github.com/xidl/xidl/tree/51e50cc0e7feade9cb132da8a7123bc59b58f643)
与 GitHub issue 状态校正。关闭的 issue
表示该议题已处理，不表示所有目标、组合和业务场景均已实测。

背景见 [[API版本化的本质与xidl的做法]]。详细语法与选项见
[XIDL 文档](https://xidl.netlify.app/)。

## 当前能力

| 能力                 | 当前边界                                                                       | 议题                                                                                                    |
| -------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| 版本时间线与存在区间 | `@version` 枚举、`@added`、`@removed`，按版本投影                              | 已合入                                                                                                  |
| 线上名与字段存在性   | 共用 wire name 与 presence 规则；跨目标一致性仍持续验证                        | [#321](https://github.com/xidl/xidl/issues/321)、[#335](https://github.com/xidl/xidl/issues/335) 已关闭 |
| 注解诊断             | `xidlc lint` 与编辑器共用注解词汇及位置、参数规则                              | [#332](https://github.com/xidl/xidl/issues/332) 已关闭                                                  |
| 版本参数             | `@version(in = "header", name = "X-API-Version")`；也支持 query、cookie        | [#333](https://github.com/xidl/xidl/issues/333) 已关闭                                                  |
| 版本差异             | `xidlc version diff`；已发布契约冻结由生成物和项目 CI 保护                     | [#334](https://github.com/xidl/xidl/issues/334) 已关闭                                                  |
| 可选转换目标         | 独立 `typescript-rest-adapters`、`rust-axum-adapters`，普通目标不强制转换架构  | [#324](https://github.com/xidl/xidl/issues/324) 已关闭                                                  |
| 退休字段与更新流     | reader、Decision、保留字段表、current 与更新存储袋                             | [#366](https://github.com/xidl/xidl/issues/366)、[#367](https://github.com/xidl/xidl/issues/367) 已关闭 |
| 继承结构成员转换     | 共用成员计划，目标语言分别处理扁平或组合访问                                   | [#389](https://github.com/xidl/xidl/issues/389) 已关闭                                                  |
| 多文件与版本依赖     | module、include、import 与版本化依赖；由单元图解析依赖，不要求单个 IDL         | [#376](https://github.com/xidl/xidl/issues/376) 已关闭                                                  |
| 集合上界             | bounded sequence/map 的尺寸进入类型与契约；Rust runtime 容器统一检查增长和解码 | [#399](https://github.com/xidl/xidl/issues/399) 已关闭                                                  |
| OpenAPI 规范版本     | `--version auto` 或 `--version 3.1`；auto 在需要流描述时选择 3.2               | [#336](https://github.com/xidl/xidl/issues/336) 已关闭                                                  |

版本头声明属于契约；缺省、优先级、账户选择和非法版本处理属于应用。适配器入口接收应用已解析的版本。

## 仍开放的工作

| 方向               | 目标与边界                                                                  | 入口                                                                              |
| ------------------ | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 跨目标 wire 一致性 | 用相同 IDL 与 HTTP 断言验证各目标的已有能力；不以某一语言的偶然行为代替契约 | [#320](https://github.com/xidl/xidl/issues/320)                                   |
| 流生命周期         | 终止帧、中断、首个输出前后的错误语义，复用现有流能力                        | [#322](https://github.com/xidl/xidl/issues/322)                                   |
| Webhook 文档归属   | 无参数薄标记复用普通 HTTP；签名、信封与投递由应用组合                       | [#323](https://github.com/xidl/xidl/issues/323)、[[Webhook-薄标记与HTTP复用-FRD]] |

退休操作仍是适配器的限制：不能把 E13
的“用新操作重实现旧接口”写成已经由生成适配器自动支持。应用可保留旧版 Route
入口并调用领域服务；是否退休该入口由产品决定。

## 生成与验证

```bash
# 普通版本化 HTTP 代码
xidlc gen --out-dir generated rust-axum --client --server api.idl

# 可选转换代码，单独生成
xidlc gen --out-dir generated rust-axum-adapters api.idl

# OpenAPI 规范版本，不是业务 API 版本
xidlc gen --out-dir generated openapi --version 3.1 api.idl
```

`--api-version` 选择业务版本；OpenAPI 的 `--version` 选择规范版本；文档
`info.version` 是文档中的业务元数据，三者不能混用。当前没有
`--oas-version`，也没有显式 `--version 3.2` 选项。

测试以实际生成物为准：parser 的语义测试、xidlc 的 insta 快照，以及
`bdd/features` 的业务旅程与 Hurl
断言。新增场景应覆盖多文件、固定旧版本、合法空集合、不可表示结果和失败前业务状态不变。

## 已撤回的方向

[#368](https://github.com/xidl/xidl/issues/368) 的 successor link 已撤回，不引入
`@supersedes`、`@replaces`。普通生命周期注解说明形状；字段配对、合并和业务转换留给应用
hooks。

旧的参数化 Webhook 信封与签名方案也已由新 FRD 取代。历史讨论保留在 Git、issue 与
PR 中，不能作为当前用法复制。
