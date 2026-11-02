# TypeScript 生成代码格式化集成

状态：提案

## 目标

在 `xidlc` 生成 TypeScript REST 产物后，使用 `tsv_ts` 统一重排布局，让
`minijinja` 模板只负责代码结构，格式化器负责空白、引号与换行。

## 范围

- 新增可选 feature `gen-typescript-fmt`，依赖 crates.io 上的
  `tsv_ts 0.8`。
- 仅处理 `typescript-rest` 的 TypeScript 产物：类型、Zod schema、客户端、
  服务端与错误定义。
- 未开启 feature 时，生成结果保持现有输出不变。
- 格式化失败时保留模板渲染结果，避免模板回归导致生成失败。
- 不引入运行时格式配置，沿用 `tsv_ts` 的固定风格。

## 失败与边界

- 无法解析的单个产物原样返回。
- 空产物跳过格式化。
- 其他生成目标不受影响。

## 验证

- formatter 单元测试覆盖规范输出与幂等性。
- `format_output` 测试覆盖逐产物格式化与解析失败回退。
- 所有 `ts-http` 夹具的生成结果都必须能被 `tsv_ts` 解析。
- feature 开启时使用独立快照名，与未格式化输出并存。
- `just test-rust` 同时运行默认与格式化 feature 测试。

## 备选方案

- 在模板中手工维护全部空白：现有模板已多次出现缩进与空行泄漏。
- vendor `tsv` 或在 `xidlc` 内重写 parser：上游发布 crates.io 包后不再需要。
