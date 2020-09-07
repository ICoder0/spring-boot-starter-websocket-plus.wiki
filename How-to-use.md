`@WebsocketMapping`
* String[] value()
* String[] mapping()
* boolean prototype();

`value和mapping用于定义ws路由, 支持多路由匹配`
`prototype支持路由多例, 即声明其他WsxxxController可复用上述路由`

`@WebsocketMethodMapping`
* String[] value()
* String[] expr()

`spel表达式, 用于匹配方法入口`

`比如#inbound.code == 1001, message.getPayload()解析为指定上行数据规范实体类.`

`并将解析后的上行数据实体类声明为inbound变量名注入spel#context上下文执行相关的表达式, 根据响应的boolean值来匹配策略方法`


```java
@WebsocketMethodMapping({
      "#inbound.code == 1001 || #inbound.code == 1003",
      "#inbound.version > 3"
})
```

定义ws方法时, 除了声明@WebsocketMethodMapping匹配表达式. 还需要注意返参类型, 必须是WsOutboundBeanSpecification接口实现类或者Void类型.

如果返回void类型, 需要用户手动下发下行数据.

`spring-boot-starter-websocket-plus`默认提供`WebsocketMessageEmitter`工具类`#emit`,`#emitIgnore`方法用于下发数据.

`spring-boot-starter-websocket-plus`默认提供`WsOutboundBean`实现, 如有需求想自定义实现类, 参见后续章节说明.

```java
EXAMPLE:
// @WebsocketHeader用于解析header字段, 由于WsOutboundBeanSpecification必须满足消息序号, 函数枚举和业务参数这三个字段.
// isSequence=true, 用于获取消息序号字段值.
// isFunctionCode=true, 用于获取函数枚举字段值.
// @WebsocketHeader("version"), 用于获取header字段中version的字段值.

// @WebsocketPayload用于解析payload#params内部字段.
// @WebsocketPayload#value|name, 用于匹配字段名.
// 如果没有定义@WebsocketPayload和@WebsocketHeader, 会根据参数类型来进行解析.
// 1. 基本参数类型&CharSequence类型, 则从params字段中提取.
// 2. Map或者是POJO类型, 则将payload#params作为解析源, 转换为Map或者POJO类型.

// @Validated 都不陌生, 被该注解声明的POJO类型会遍历内部的contraints进行参数校验.
// @Size, @NotNull, @NotBlank, @Range, @Length, etc 声明的基本类型参数, 也会进行参数校验.

@WebsocketMethodMapping("#inbound.code == 1001")
public void xxx(WebSocketSession session, 
                   @WebsocketHeader(isSequence=true) Long sequence,
                   @WebsocketHeader(isFunctionCode=true) Integer code,
                   @WebsocketHeader("version") Integer version,
                   @NotBlank @Size(min = 4, max = 6) String arg0,
                   @NotBlank @Size(min = 4, max = 6) @WebsocketPayload("arg0") String arg0Dup,
                   @NotNull Long arg1,
                   @Validated xxxVO req,
) {
    log.info("{} {} {}", sequence, code, version);
    return WsOutboundBean.ok().body(ImmutableMap.of(
         "sequence", sequence,
         "code", code,
         "version", version,
         "arg0", arg0,
         "arg1", arg1
    ));
}

@Data
public class xxxVO {
    @Size(min = 4, max = 6, message = "长度不可小于4, 大于6")
    @NotBlank(message = "arg0不可为空")
    private String arg0;
    @NotNull(message = "arg1不可为空")
    private Long arg1;
}
```
