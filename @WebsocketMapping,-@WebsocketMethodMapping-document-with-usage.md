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