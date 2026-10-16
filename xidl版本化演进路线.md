# xidl 版本化演进路线

这篇文章按演进顺序列出 xidl 版本化接下来要做的 10 项工作。每一项都写清楚：现在是什么样、要做成什么样、会用到哪些 xidl 已有的能力、大概改哪些代码、做完后用户能看到什么效果、怎样验收。

为什么要做这些、整体思路是什么，见 [[API版本化的本质与xidl的做法]]。其中最核心的第 5 项单独写成了 [[版本适配器设计]]。每一项都有对应的 GitHub issue，issue 只写需求和验收标准，来龙去脉写在这里。

文中的文件路径和行号以 0.100.1 版本（Git 提交 `db1ff37`）的代码为准，之后的代码可能已经变动。

先认识几个词。版本管理本身的基础词（最新版、升级、降级、线上名、裁剪、契约、hook、机械转换）见 [[API版本化的本质与xidl的做法]] 开头的表，这里只补本文用到的：

| 词 | 意思 |
| --- | --- |
| union | 几种类型选其一，例如“要么是文本消息，要么是图片消息” |
| HIR | 编译器内部对 IDL 的中间表示（High-level Intermediate Representation，高层中间表示） |
| `rest_hir` | 在 HIR 基础上，把 HTTP 路由、参数位置、状态码整理好的那层数据 |
| pragma | IDL 里以 `#pragma` 开头、给编译器的指令 |
| serde | Rust 最常用的序列化库，负责把结构体转成 JSON 或从 JSON 读回 |
| behave | 用接近自然语言的场景描述写测试的 Python 框架 |
| hurl | 用纯文本文件描述 HTTP 请求和预期响应的测试工具 |
| 快照测试（insta） | 把生成结果存成文件，以后每次生成都和文件对比，有变化就失败 |
| OpenRPC | 和 OpenAPI 类似、描述 JSON-RPC 接口的文档格式 |
| CI | 持续集成，每次提交代码时自动运行的检查 |
| P0–P3 | 优先级，P0 最高，必须最先做 |

## 一、现在已经有什么

0.100.0 发布了版本化第一阶段。下面是已经能用、后续工作会反复用到的能力：

| 能力 | 用法 | 代码位置 |
| --- | --- | --- |
| 版本时间线 | `@version` 标在一个枚举上，成员顺序就是时间线，最后一个是最新版 | `xidl-parser/src/versioning/timeline.rs` |
| 对外版本号 | 枚举成员上的 `@rename("2026-07")` | 同上 |
| 存在区间 | `@added(V)`、`@removed(V)`，可用在模块、类型、字段、枚举值、bitmask 值、union 分支、异常、接口、操作、参数、属性上；与书写顺序无关 | `versioning/lifecycle/` |
| 按版本裁剪 | 编译器为每个版本裁剪出一份普通 IDL，生成器拿到的是不含版本信息的普通定义 | `versioning/project/` |
| 合并输出 | 代码类生成器默认在一个产物里为每个版本输出一个模块（如 `gen::v1`、`gen::v2`）；OpenAPI 每个版本输出一个文件 | `versioning/mod.rs` |
| 选版本生成 | 命令行参数 `--api-version`、`--api-versions` | `xidlc/src/cli/mod.rs` |
| 明确拒绝 | `@renamedFrom`、`@madeOptional` 等写法会报错；go、go-rest、rust-jsonrpc 暂不支持“一次输出多个版本”，会报错，用 `--api-version` 只生成单个版本时可用 | `versioning/lifecycle/availability.rs`、`xidlc/src/generate/versioning.rs` |
| 线上名 | `effective_wire_name` 统一计算字段在 JSON 里的名字（考虑 `@rename`、`@rename_all`） | `xidl-parser/src/hir/annotation/convert.rs:96` |
| HTTP 语义只解释一次 | `rest_hir` 把路由、参数位置、状态码、异常等解释成强类型数据，各生成器共用 | `xidl-parser/src/rest_hir/` |
| 类型化错误 | `exception` + `raises` + `@http(status)`；裁剪时会按版本过滤 `raises` | `rest_hir/exceptions.rs` |
| 测试设施 | behave + hurl 跨语言行为测试（同一份断言跑 rust、go、ts），按版本的断言，insta 生成物快照 | `bdd/`、`xidlc/tests/` |

**还缺什么**：

- 一份实现服务所有版本：现在每个版本是一个独立的服务端接口，要分别实现。
- 已发布版本不许被改动的检查。
- 版本号放在哪个请求头的声明。
- 各生成器的 JSON 格式还不完全一致。

## 二、总览

| 序号 | 工作 | issue | 依赖 | 优先级 |
| --- | --- | --- | --- | --- |
| 1 | 所有生成器使用同一个线上名和同一条“字段缺省”规则 | [#321](https://github.com/xidl/xidl/issues/321) | 无 | P0 |
| 2 | 注解拼错或放错位置时报错 | [#332](https://github.com/xidl/xidl/issues/332) | 无 | P0 |
| 3 | 在 IDL 里声明版本号放在哪个请求头 | [#333](https://github.com/xidl/xidl/issues/333) | 无 | P1 |
| 4 | 冻结已发布版本，比较两个版本的差异 | [#334](https://github.com/xidl/xidl/issues/334) | 1 | P1 |
| 5 | 生成版本适配器：一份最新版实现服务所有版本 | [#324](https://github.com/xidl/xidl/issues/324) | 1 | P0 |
| 6 | 跨语言的线上格式一致性测试 | [#320](https://github.com/xidl/xidl/issues/320) | 无 | P1 |
| 7 | 序列化默认规则文档（union、二进制、64 位整数） | [#335](https://github.com/xidl/xidl/issues/335) | 6 | P2 |
| 8 | 流式接口的结束与错误 | [#322](https://github.com/xidl/xidl/issues/322) | 6 | P2 |
| 9 | Webhook：声明推送事件、生成文档与签名工具 | [#323](https://github.com/xidl/xidl/issues/323) | 1 | P1 |
| 10 | OpenAPI 输出版本可选 | [#336](https://github.com/xidl/xidl/issues/336) | 与 4 同期 | P3 |

推进顺序：

1. **第一批**：1、2、6，互不依赖，可以并行。
2. **第二批**：3、4。
3. **第三批**：5、9。这一批做完后，才能真正只写一份最新版实现。
4. **第四批**：7、8、10。

下面逐项展开。

## 三、逐项说明

### 1. 所有生成器使用同一个线上名和同一条“字段缺省”规则（[#321](https://github.com/xidl/xidl/issues/321)）

**现在的问题**：同一份 IDL，不同生成器输出的 JSON 键名可能不一样。

- `effective_wire_name` 已经被 OpenAPI、TypeScript、Go 和 `rest_hir` 使用，但 Rust 的两个生成器没有用它。
- Rust 模型输出的是 `#[serde(rename_all = "camelCase")]`，让 serde 在运行时再算一遍名字。结构体、枚举、异常三处都是这样（`rust/struct_dcl.rs:72`、`enum_dcl.rs:53`、`exception_dcl.rs:50`）。
- 例如枚举成员 `RED_ONE` 在 camelCase 规则下，Rust 算出 `rED_ONE`，其他语言算出 `redOne`。
- rust-axum 的传输层只认字段上的 `@rename`（`rust_axum/transport/mod.rs:189,251`），而且会把标了 `@skip` 的字段也输出出去。
- 同一个类型里两个字段被映射成同一个线上名时，没有任何报错。
- 字段缺省时，Go 会写出 `"field": null`，其他语言直接不写这个键。

**为什么排第一**：版本就是“一组线上名和格式的约定”。第 5 项按线上名配对新旧字段，第 4 项冻结线上格式，都要求所有生成器对“线上名是什么”给出同一个答案。

**用到的已有能力**：`effective_wire_name`、`@rename`、`@rename_all`、`@skip`、按版本裁剪。

**怎么做**：

1. Rust 模型和 rust-axum 传输层改为接收已经算好的线上名。线上名和 Rust 标识符不同时，输出一个明确的 `#[serde(rename = "...")]`；删掉 `serde_rename_all_from_annotations` 这条路径。PR #330 的提交 `650f8bc0` 已经改好了 rust-axum 传输层（结构体字段和枚举成员），Rust 模型的结构体、枚举、异常三处还要改。
2. 传输层不输出 `@skip` 字段。
3. 在 `xidl-parser` 里加一条检查：同一类型在同一个版本里出现两个相同的线上名就报错。没有版本的契约当作只有一个版本来检查。PR #330 的 `versioning/claims.rs` 已有这条检查，但它只在有版本枚举时运行，还依赖时间线，要在 HIR 或 `rest_hir` 的校验阶段另加一个调用点。
4. 字段缺省时一律不写这个键；读取时把 `null` 当作缺省接受。Go 停止写出 `null`。
5. 在 `http.mdx` 里写明“只有一个非 `@flatten` 的 `@body` 参数时，请求体要不要多包一层”的规则。

**做完的效果**：

```idl
struct Item {
    @rename("item_id") string id;
    @skip string internal_note;
    @optional string memo;
};
```

所有语言生成的服务端和客户端，收发的都是 `{"item_id": "..."}`。`internal_note` 不会出现，`memo` 没值时这个键也不会出现。

**验收**：

- 一份共享的 hurl 测试覆盖 `@rename`、`@rename_all`、`@skip`、缺省字段、枚举命名和单个 `@body` 的包裹规则，在 rust、go、ts 上都通过。
- “两个字段同名”的测试用例报出新的错误。
- 生成物快照的变化只有两类：`rename_all` 被替换成逐字段的 `rename`；Go 不再为缺省字段写 `null`。

这一项的前几步（Rust 改用 `effective_wire_name`、传输层对齐、补两条测试、写明 `@body` 规则）是维护者在 [#321](https://github.com/xidl/xidl/issues/321) 里已经同意的第一步。

### 2. 注解拼错或放错位置时报错（[#332](https://github.com/xidl/xidl/issues/332)）

**现在的问题**：注解在很多地方按字符串匹配，匹配不上的就当作普通注解原样传下去（`hir/annotation/convert.rs:189-196`）。

- 把 `@removed` 拼成 `@remvoed`，这个字段就会悄悄出现在所有版本里，已发布的契约被改掉了，却没有任何提示。
- `@gett(path = "/x")` 会悄悄变成一个默认操作。
- 大小写规则也不统一：`generate/utils/mod.rs:11` 区分大小写，`rest_hir` 不区分。

**为什么重要**：版本化完全依靠 `@added`、`@removed` 这几个注解。一个拼写错误就能改掉一个已发布版本，而且所有测试都可能照样通过。

**用到的已有能力**：`typed_ast::annotation_builtin` 对 IDL 标准注解的解析，HIR 里已有的强类型注解，现有的透传前缀规则（`rust-` / `rust_`、`ts-` / `ts_`，不区分大小写）。

**怎么做**：

- 在 `xidl-parser` 里放一张内置注解表，记录名字、允许挂在哪种声明上、参数形状，位置在 `annotation_builtin` 和 `convert.rs:146` 之间。
- 判断规则：
  - 和某个内置注解名只差一两个字母的，报错，并提示“你是不是想写 xxx”；
  - 内置注解挂错了位置的，报错；
  - 其他未知名字只给警告，因为外部插件会通过进程间通信读取它们。
- 其余地方的字符串匹配改为读取这张表的强类型结果。

**做完的效果**：

```text
error: unknown annotation `@remvoed`
  --> messages.idl:12:5
   |
12 |     @remvoed(ApiVersions::v2026_10)
   |     ^^^^^^^^ did you mean `@removed`?
```

**验收**：

- `@remvoed`、`@gett` 和挂在接口上的 `@optional` 都报错并给出提示。
- `@photon_audit` 这类无关的未知名字只给警告。
- 现有生成物快照逐字节不变。
- 删掉重复的 HTTP 方法和生命周期注解字符串匹配。

### 3. 在 IDL 里声明版本号放在哪个请求头（[#333](https://github.com/xidl/xidl/issues/333)）

**现在的问题**：一份版本化契约会为每个版本生成一份 OpenAPI，但没有任何地方说明客户端该怎样告诉服务端自己要哪个版本。所以每份 OpenAPI 都缺了版本请求头，生成的客户端也不会自动带上版本号。为 `2026-07` 生成的客户端可能在不知情的情况下按别的版本和服务端通信。

**用到的已有能力**：`@version` 枚举和它成员上的 `@rename` 值、`rest_hir` 的参数模型。

**怎么做**：

- 给现有的 `@version` 注解加一个可选参数，不新增注解名：

  ```idl
  @version(header = "Photon-Version")
  enum ApiVersions { @rename("2026-07") v2026_07, @rename("2026-10") v2026_10 };
  ```

  现在给 `@version` 加任何参数都会报 `MalformedVersionMarker` 错误（`versioning/lifecycle/availability.rs:185`）。这一项让 `header` 成为它唯一合法的参数，其余参数仍然报错。
- 为什么不能用已有写法表达：`@header` 只能用在单个参数上，`@api_key(in = "header")` 表示的是认证，而这里要的是“所有操作共享的版本请求头”。
- 生成规则：
  1. 这个信息存进 `rest_hir` 的强类型元数据，不合成新的 pragma，外部插件收到的数据结构不变。
  2. 版本 V 的 OpenAPI 加上这个请求头：取值只有 `V`，非必填。每个响应也声明这个头，表示服务端回显实际使用的版本。
  3. 生成的客户端（先做 TypeScript 和 Rust）每个请求都自动带上自己的版本号，并把它导出成常量。
  4. 请求头名必须是合法的 HTTP 名字（RFC 7230 token）。
  5. 某个操作的请求头参数和版本请求头同名时报错，比较时不区分大小写，因为 HTTP 请求头名本身不区分大小写（RFC 9110）。同一个操作里两个只差大小写的请求头参数也报错。
  6. 双向流走 WebSocket，浏览器的 WebSocket 不能设置自定义请求头。所以 Node 和 Rust 客户端在握手请求里带上版本头；浏览器客户端不带，由服务端用默认版本处理，生成的 TypeScript 客户端在文档里写明这一点。这样不必为了一种传输方式再加一种写法。

**明确不做**：服务端怎样决定一个请求按哪个版本处理，比如请求头、SDK 默认值、账户默认值之间的优先级、`current` 这类别名、旧的请求头名、拒绝未知版本。这些是应用运行时的事，第 5 项生成的入口直接接收“已经确定的版本”。

**做完的效果**：2026-07 的 OpenAPI 里每个操作都多出：

```json
{ "name": "Photon-Version", "in": "header", "required": false,
  "schema": { "type": "string", "enum": ["2026-07"] } }
```

**验收**：

- 每份版本文档都有这个请求头和响应头。
- 生成的 TS、Rust 客户端每个请求都带版本号，用 hurl 断言。
- 重名的测试用例报错，包括大小写不同的情况；不合法的请求头名报错。
- Node 和 Rust 的 WebSocket 客户端在握手时带版本头。
- 没有版本化的契约输出逐字节不变。

### 4. 冻结已发布版本，比较两个版本的差异（[#334](https://github.com/xidl/xidl/issues/334)）

**现在的问题**：版本一旦发布，它的线上格式就不能再变。但改一个共享类型、一条路由或一个注解，都可能悄悄改变旧版本的裁剪结果，没有任何信号。维护者在 [#314](https://github.com/xidl/xidl/issues/314) 里也要求提供一个比较两个版本的工具。

**思路**：按版本生成的 OpenAPI 本来就是这个版本线上格式的完整描述。冻结检查不另建一套模型，直接比较“规范化后的 OpenAPI 文档”。这样生成器以后支持了什么，检查的范围就自动覆盖什么。

**用到的已有能力**：按版本裁剪、OpenAPI 和 OpenRPC 生成器。

**怎么做**：

1. **规范化**：生成每个版本的文档，然后做这几件事：
   - 去掉 `description`、`summary`、`example`、`examples`、`deprecated`。只在 OpenAPI 关键字的位置去掉，也就是结构、操作、参数、响应这些对象自己的字段；不进入 `properties` 这种以名字为键的表，否则业务里叫 `description` 的字段也会被删；
   - 去掉 `servers`，它是部署信息；
   - 去掉 `openapi` 字段，即 OpenAPI 规范自己的版本号；
   - 删掉没有被引用的组件；
   - 把集合性质的数组（`required`、`enum`、`tags`）排序，`parameters` 按“位置 + 名字”排序。

   对象里的键不用额外排序：xidl 用的 JSON 库（`serde_json`）默认按字母顺序输出键。
2. **`xidlc version verify <idl>`**：把每个版本规范化后的文档和仓库里提交的副本（`<契约名>.versions/<版本号>.json`）比较。不一致就失败，并打印结构差异（哪个路径、改前、改后）；没有副本的版本标为新版本。另外两条规则：
   - 已提交的副本找不到对应的版本，就失败。这能发现已发布版本被删掉，或者版本号被改，例如把 `@rename("2025-06")` 改成 `"2025-07"`。不这样做的话，旧副本会变成没人对应的孤儿，新版本号被当成新版本，检查照样通过。
   - 新版本只能排在所有已提交版本之后，插到已发布版本前面或调换顺序都会失败。版本顺序记录在 `<契约名>.versions/index.json`。
3. **`xidlc version verify --update`**：写入新的副本。这是接受改动的唯一方式，改动会作为普通 diff 出现在代码评审里。
4. **`xidlc version diff <idl> <from> <to>`**：用同样的方法比较两个版本的规范化文档，就是维护者要的比较工具。只列结构差异，不猜测“这是不是改名”。

**做完的效果**：有人不小心把一个共享类型的字段改成必填：

```text
$ xidlc version verify api.idl
error: released version 2026-07 changed
  components.schemas.Message.required: + "thread_id"
hint: if this change is intended, run `xidlc version verify --update` and review the diff
```

**验收**：

- 已发布版本发生以下任一改动，检查都失败：类型、可选性、路由、状态码、参数位置、认证方式。
- 只改注释或 `@deprecated`，检查不失败。
- 新增一个版本，或新增一个只被新版本用到的类型，旧版本的副本保持不变。
- 规范化结果在 Linux、macOS、Windows 上逐字节相同。
- 删除已发布版本或改它的版本号，检查失败；新版本插到已发布版本之前或调换顺序，检查失败。
- 名叫 `description` 或 `summary` 的业务字段不会被规范化删掉。
- 没写显式路径的操作改名后，派生出的路径变了，检查能发现。

**说明**：转换行为的冻结由第 5 项的“每个版本的标准请求和响应样例”负责，本项只冻结格式。

### 5. 生成版本适配器：一份最新版实现服务所有版本（[#324](https://github.com/xidl/xidl/issues/324)）

这是整条路线的核心，详细设计见 [[版本适配器设计]]，这里只列要点。

**现在的问题**：每个版本是一个独立的服务端接口。`bdd/boilerplate/versioned_rest/rust/src/main.rs` 为 v1、v2 各写一份实现，分别挂在两个端口上。支持三个版本就要维护三份业务代码。

**目标**：业务只实现最新版。编译器为每个旧版本生成升级、降级转换：

- 能机械完成的部分直接生成；
- 需要判断的部分生成必须由人实现的 hook；
- 契约一变，需要新判断的地方编译失败。

**怎么做**：不新增任何注解。编译器比较相邻两个版本，按“类型名 + 字段线上名”配对，判断每个字段是没变、新增还是删除，能机械完成的直接生成，需要判断的生成 hook。两条已经定下的规则：

- 新版删掉的请求字段，旧客户端还在传时，必须由人在 hook 里明确写 `IGNORED`，生成的代码在写明之前编译不通过；
- 新增的枚举值或 union 分支，降级给旧版客户时一律走 hook，编译器不替人选替代值。

开启前后一个请求经过哪些代码，见 [[版本适配器设计]] 第一节的两张流程图。配对规则、hook 规则、生成的入口函数、分阶段计划和验收标准，见 [[版本适配器设计]] 第三至十一节。第一阶段同时支持 TypeScript（typescript-rest）和 rust-axum，两者分别验收，TypeScript 可以先合入。

### 6. 跨语言的线上格式一致性测试（[#320](https://github.com/xidl/xidl/issues/320)）

**现在的问题**：同一份 IDL 生成的 Rust、Go、TypeScript 服务端和客户端，在线上格式上并不完全一致。现有测试发现不了，原因有三个：

- **只测同语言组合**：每种语言的服务端只和自己语言的客户端对测。
- **测试代码绕过了生成类型**：一些样板代码手工拼 JSON。例如 `bdd/boilerplate/e2e_test/ts/server.ts:263` 用了 `as unknown as UnionSimple`，`bdd/boilerplate/e2e_test/go/main.go:480` 用原始 `map[string]any` 构造 union。
- **没有对照文档检查**：没有任何步骤拿生成的 OpenAPI 去校验实际响应。

**用到的已有能力**：

- behave 的场景大纲（`rest.feature` 里的 `Examples` 让同一份断言跑 rust、go、ts，以及 nextjs）；
- 共享的 `.hurl` 断言文件；
- 按版本跑断言的 `versioning.feature`。

**不新建任何测试格式或测试执行器**，而是在现有测试上补四样东西：

1. **探针用例**：新增 `wire_probe.idl` 和 `wire_probe.hurl`，覆盖请求体形状、union、`@rename_all`、`@skip`、`@optional`、二进制、64 位整数、`raises`、请求头和 cookie，在三种语言上跑。
2. **对照 OpenAPI 校验**：新增一个测试步骤，用生成的 OpenAPI 校验每个响应体。
3. **跨语言对测**：新增一个测试步骤“A 语言的生成客户端调用 B 语言的生成服务端”，至少覆盖一个普通调用、一个错误、一个服务端流。
4. **去掉绕过**：样板代码只通过生成的类型构造数据。

已知的不一致用 `@known_divergence` 标签标出，并链接到修复它的 issue；修好一项，删一个标签。这样 CI 不会因为已知问题一直失败。

**验收**：

- 探针用例在三种语言上都跑；
- 样板代码里搜不到手工拼的数据；
- 每个 `@known_divergence` 都链接到一个开着的 issue。

第 1、7、8 项的验收测试都写在这一项建好的测试里。

### 7. 序列化默认规则文档（[#335](https://github.com/xidl/xidl/issues/335)）

**现在的问题**：

- `website/src/content/docs/rfc/` 下面有 HTTP、流式、认证、协议升级、JSON-RPC 的规范，唯独没有序列化规范，所以各生成器自己决定 JSON 长什么样。
- 结果，现在 union 有三种编码方式，二进制数据在 Go 里是 base64 字符串、在其他语言里是数字数组。

**怎么做**：新增 `rfc/serialization.mdx`，每种构造定一个默认规则，并对应第 6 项里的一个测试场景。

| 构造 | 默认规则 |
| --- | --- |
| union | 所有语言统一一种编码；其他编码要么写明保留，要么删除 |
| 缺省的可选字段 | 已由第 1 项确定：不写这个键；读取时接受 `null`。这里补记录 |
| `sequence<octet>`（二进制） | base64 字符串 |
| `long long`（64 位整数） | JSON 数字 |

实现方式采用维护者在 [#321](https://github.com/xidl/xidl/issues/321) 的建议：

- 在 `xidl-parser` 里建一个统一的线上格式模型，先让它复现现在的输出，快照不变；
- 再一行一行切换到新的默认规则；
- 所有改动在一个破坏性版本里集中发布。

**验收**：`serialization.mdx` 中每条规则在第 6 项的探针用例里都有对应场景，并在三种语言上通过；更新日志把每条改变的默认规则列为破坏性变更。

**明确不做**：新增注解或类型，例如 `@json_string`、时间类型、允许未知枚举值。[#321](https://github.com/xidl/xidl/issues/321) 的讨论里提过这些，它们各自需要一个有真实使用者的单独提案。

### 8. 流式接口的结束与错误（[#322](https://github.com/xidl/xidl/issues/322)）

**现在的问题**：客户端分不清“流正常结束了”还是“断线了”，流式接口也无法携带类型化的错误。

- `crates/xidl-rust-axum/src/stream/sse.rs` 遇到错误后仍继续发后面的数据，最后总是追加一个“完成”事件；序列化失败时发出 `"null"`。
- 客户端把连接断开当作正常结束，`http-stream.mdx` 也把“传输断开”列为正常结束。
- `rest_hir/project.rs:370` 不允许流式接口声明 `raises`。
- 默认值前后不一致：规范写的是服务端流默认 `POST` + NDJSON（一行一个 JSON 的格式），代码里默认是 SSE（服务器推送事件格式）。
- Go 运行时从不 flush（把缓冲区的数据立即发出去）。

**用到的已有能力**：

- 规范里已有的 NDJSON 帧格式 `{t, seq, data, error}`；
- 规范里已有的 SSE 事件名 `next`、`error`、`complete`；
- `exception` + `@http(status)`；
- 按版本过滤的 `raises`。

**不新增语法**，只修运行时和规范：

1. 每个流有且只有一个结束帧，即 `complete` 或 `error`。没有结束帧就断开，算作“中断”，并报错。
2. 序列化失败算作“失败”，不能发 `null`。
3. 第一条数据发出之前出错，返回普通的 HTTP 错误响应；之后出错，发一个携带已声明异常的 `error` 结束帧。带请求头或 cookie 字段的异常不能用于流，因为流开始后响应头已经发出，没法再设置。
4. 第一条数据发出后不再自动重试，因为客户端已经收到部分数据，重试会让它收到重复数据。
5. 规范里的默认值以 `rest_hir` 的那张表为准。
6. 读取端忽略心跳；要不要发心跳由运行时配置。
7. Go 每发一帧就 flush。
8. TypeScript 生成的客户端改用遵守结束帧规则的读取器，再删掉旧的 `*Legacy` 读取器（`typescript/templates/client_class.ts.j2:66,70`）。

**明确不做**：断线续传、按事件编号回放、游标，这些属于应用运行时。

**验收**：

- 第 6 项里加四种场景：截断、错误结束、穿插心跳、取消，在三种语言上通过。
- 声明了 `raises(Conflict)` 的流，在第一条数据之前和之后都能正确送达 `Conflict`。

### 9. Webhook：声明推送事件、生成文档与签名工具（[#323](https://github.com/xidl/xidl/issues/323)）

**现在的问题**：服务端推送给客户的事件没法在 IDL 里声明，只能写成普通的入站 POST 路由。于是推送事件的数据结构、签名方式、事件目录都要两边手写，OpenAPI 里也看不到。`xidlc/src/openapi/document.rs:15` 的文档结构里没有 `webhooks` 字段，`xidlc/src/openapi/path/operation.rs:34` 有一个未使用的 `callbacks` 占位。

**用到的已有能力**：

- 接口和操作；
- `@rename` 作为事件名；
- `@added`、`@removed` 自动得到每个版本的事件目录；
- 第 5 项导出的降级函数。

**怎么做**：只新增一个接口级注解。

```idl
struct EventMeta { string id; string apiVersion; string source; };

@webhooks(signature = "standard", envelope = EventMeta)
interface MessageEvents {
    @rename("message.received") void message_received(@body MessageReceived event);
};
```

1. **出站接口**：`@webhooks` 把接口标为出站（服务端发给客户）。操作没有路径，事件名就是线上名。
2. **推送正文**：采用 Standard Webhooks（业界公开的推送格式与签名规范）的结构 `{ "type": 事件名, "timestamp": ISO 8601 时间, "data": 事件内容 }`。`envelope` 指定的普通结构体，其字段放在同一层。上例对应 Photon 现有的推送正文 `{id, apiVersion, type, source, timestamp, data}`。`envelope` 结构体的字段不能叫 `type`、`timestamp` 或 `data`，否则报错。ISO 8601 是形如 `2026-10-15T08:00:00Z` 的时间格式。
3. **签名方式**：`signature = "standard"` 表示按 Standard Webhooks 签名。算法是 HMAC-SHA256：发送方和接收方共享一把密钥，发送方用它对内容算出签名，接收方用同一把密钥验证内容没被篡改。签名内容为 `webhook-id.webhook-timestamp.正文`，这两个值取自请求头，时间戳是 Unix 秒数，和正文里 ISO 8601 格式的 `timestamp` 不是同一个值。它是出站接口的属性，不放进现有的认证类型（`HttpSecurityRequirement`）。原因是那些都是入站认证，而推送签名是发送方签、接收方验，方向相反。
4. **接收方工具**：
   - `verify(headers, bytes)` 验签；
   - `decode(bytes)` 解出事件，遇到未登记的事件类型时返回 `Unknown { type, raw }` 而不是失败；
   - `dispatch` 分发到对应的处理函数。
5. **发送方工具**：拆成两个独立函数。
   - `encode(event) -> bytes`；
   - `sign(id, timestamp, bytes, secrets) -> headers`，接受多把密钥，方便轮换（定期换新密钥，过渡期新旧密钥同时有效）。

   拆开的原因：发送方可以把正文字节存下来，重试时只重新签名，不重新编码，保证每次发出的内容逐字节相同。
6. **事件目录**：每个版本导出自己包含的事件名集合，应用可以据此判断“锁定在某版本的接收地址是否该收到这个事件”。
7. **版本请求头**：第 3 项声明了版本请求头时，推送请求也带上它。
8. **不支持的生成器**：遇到 `@webhooks` 明确报错。

**明确不做**：投递、重试、死信队列（多次投递失败的消息存放处）、接收地址管理、按接收地址锁定版本、正文存储、防重复处理的存储、AsyncAPI（描述异步消息接口的文档格式）。

**验收**：

- OpenAPI 快照包含 `webhooks`；`@added(v2)` 的事件只出现在 v2 的文档里。
- 先实现 TypeScript 接收方，再做 Rust 和 Go。
- 签名与 Standard Webhooks 官方库互通。
- `decode` 遇到未登记的事件类型时返回 `Unknown`。

### 10. OpenAPI 输出版本可选（[#336](https://github.com/xidl/xidl/issues/336)）

**现在的问题**：只要契约里有一个流式操作，`select_openapi_version`（`xidlc/src/generate/openapi/mod.rs:85-91`）就把整份文档切到 OpenAPI 3.2.0。只能读 3.1 的文档工具会因此出错，而用户从没选过 3.2。

**用到的已有能力**：

- 3.2 下已有的 `itemSchema` 处理（`generate/openapi/stream.rs:65`）；
- OpenRPC 已在用的 `x-xidl-stream` 扩展（`openrpc/methods.rs:28`）。

**怎么做**：

1. 新增命令行参数 `--oas-version 3.1|3.2`，默认 3.1。名字特意和另外两个设置区分开：`#pragma xidlc openapi version` 设置的是文档里 `info.version` 的值（接口自己的版本号），`--api-version` 选择要生成哪个 API 版本，`--oas-version` 选择 OpenAPI 规范本身的版本。
2. 3.2 下保留现有的 `itemSchema`；3.1 下流式内容改用 `x-xidl-stream`。

**做完的效果**：不传参数时输出 OpenAPI 3.1，只能读 3.1 的工具可以正常读取；传 `--oas-version 3.2` 时输出与现在相同。

**验收**：流式用例在两个版本下各有一份快照；不传参数时，即使契约里有流，输出也是 3.1。

这会改变已有流式契约的输出，属于破坏性变更，所以和第 4 项同期发布，冻结副本只需更新一次。

## 四、考虑过但不做的事

| 提议 | 来源 | 不做的原因 |
| --- | --- | --- |
| `@renamedFrom`、`@typeChangedFrom`、`@madeRequired`、`@madeOptional` | [#314](https://github.com/xidl/xidl/issues/314) 正文、[#324](https://github.com/xidl/xidl/issues/324) | 都能用 `@added`、`@removed` 加 `@rename` 表达，维护者已决定不支持。线上名彻底改名的情况，我们提议了一个不改变存在区间的 `@replaces`，等维护者判断；详见 [[版本适配器设计]] 第九节 |
| `@fallback`：新增枚举值降级时自动换成某个旧值 | [#324](https://github.com/xidl/xidl/issues/324) | 替旧版客户编造数据，违反“不编造数据”的原则；详见 [[版本适配器设计]] 第九节 |
| 生成的服务端自己读版本请求头、处理默认版本 | [#324](https://github.com/xidl/xidl/issues/324)、PR [#330](https://github.com/xidl/xidl/issues/330) | 属于应用运行时 |
| 新建一套“线上表面模型”和改名猜测 | PR [#330](https://github.com/xidl/xidl/issues/330) | 按版本生成的 OpenAPI 已是完整描述；猜测结果没有使用者 |
| `@preview` 标记预览版本 | [#314](https://github.com/xidl/xidl/issues/314) 讨论 | “已发布”等于冻结目录里有它的副本，不需要新注解 |
| 由版本区间推出弃用响应头和 `deprecated: true` | [#314](https://github.com/xidl/xidl/issues/314) 讨论 | 与版本化核心无关，有需求再单独提 |
| 在 import 处写库的版本号、同一库多版本共存、按 API 版本选库版本、`version.nix` | [#331](https://github.com/xidl/xidl/issues/331) | 版本只该在一个地方声明；第 4 项的冻结检查会发现影响已发布版本的库升级 |
| 包管理、能力声明、WASM、标准类型库 | [#315](https://github.com/xidl/xidl/issues/315) | 与版本化目标无关，另行讨论 |
| 新建一套跨语言测试向量格式和执行器 | [#320](https://github.com/xidl/xidl/issues/320) 原稿 | 现有 behave + hurl 已能一份断言跑多种语言、多个版本 |
