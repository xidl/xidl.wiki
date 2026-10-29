# HTTP 多表现形式与异常

本文按 2026-10-29 的 master
重写早期讨论。当前实现已经支持声明异常、响应头、cookie
和多表现形式；具体支持范围以目标生成物和下列语料为准。

## 声明成功与失败

操作的返回值和 out 参数描述成功响应；raises 列出声明异常。异常通过现有 HTTP
注解绑定状态码，通过 header、cookie 和普通成员描述响应内容。

```idl
@http(409)
exception Rejected {
    @header(name="Retry-After") string retry_after;
    @body string reason;
};

interface Receiver {
    @post(path="/events")
    string receive(@body string event) raises(Rejected);
};
```

作用域引用沿用普通名称解析。异常可以放在独立 module
或导入单元中，操作通过限定名引用。状态码、重复响应头、optional 成员、cookie
和空异常的实际行为见
[http_exceptions 语料](https://github.com/xidl/xidl/blob/51e50cc0e7feade9cb132da8a7123bc59b58f643/bdd/features/data/http_exceptions.idl)。

## 多表现形式与传输元数据

响应的多种媒体表现形式使用现有 HTTP union 契约，生成器从同一个 REST HIR
投影各表现形式。完整语法和目标行为见
[http_envelope 语料](https://github.com/xidl/xidl/blob/51e50cc0e7feade9cb132da8a7123bc59b58f643/bdd/features/data/http_envelope.idl)。

返回体、out 参数、响应头和 cookie
分别保留自己的位置。增加响应元数据不会把成功返回值强制装进新的业务信封。对象、标量、空返回值和字节请求体见
[http_body_shape 语料](https://github.com/xidl/xidl/blob/51e50cc0e7feade9cb132da8a7123bc59b58f643/bdd/features/data/http_body_shape.idl)。

类型校验、媒体类型协商与业务异常属于不同边界：请求先按声明解码，业务再处理有效输入，响应按声明编码。应用负责授权、幂等、存储与业务事务。

## Webhook 的复用边界

Webhook 的请求、响应、异常、认证和版本继续使用这些 HTTP
契约。待评审方案只增加文档发布归属，见
[[Webhook-薄标记与HTTP复用-FRD]]；不引入另一套响应或异常模型。

## 验证入口

- [http_exceptions.hurl](https://github.com/xidl/xidl/blob/51e50cc0e7feade9cb132da8a7123bc59b58f643/bdd/features/data/http_exceptions.hurl)：声明异常、状态、头与
  cookie。
- [http_envelope.hurl](https://github.com/xidl/xidl/blob/51e50cc0e7feade9cb132da8a7123bc59b58f643/bdd/features/data/http_envelope.hurl)：表现形式与内容协商。
- [http_body_shape.hurl](https://github.com/xidl/xidl/blob/51e50cc0e7feade9cb132da8a7123bc59b58f643/bdd/features/data/http_body_shape.hurl)：返回体与传输元数据组合。

早期讨论中的候选语法已从当前页面移除，历史内容可通过 Wiki 的页面历史查看。
