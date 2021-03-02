`spring-boot-starter-websocket-plus-spring`模块默认提供了全局异常处理类 `DefaultWsGlobalExceptionAdvice`
```java
@Slf4j
@WebsocketAdvice("com.icoder0")
public class DefaultWsGlobalExceptionAdvice {
    @WebsocketExceptionHandler(value = Throwable.class)
    public void handleRootException(WebSocketSession session, Throwable e) {
        log.error("[Throwable]异常: ", e);
        final Long topic = (Long) session.getAttributes().getOrDefault(WsAttributeConstant.TOPIC, WsNativeTopic.NO_TOPIC.topic);
        WebsocketMessageEmitter.emit(WsOutboundBean.topic(topic)
                .status(WsBusiCode.INTERNAL_ERROR)
                .message(e.getMessage()).build(), session
        );
    }
    // ...
}
```

如果用户有自己的需求定义新的Websocket全局异常捕捉统一处理入口类, 仅需声明类注解@WebsocketAdvice("扫描指定websocket路由的package").

声明方法注解@WebsocketExceptionHandler(声明捕捉异常类型), 入参仅提供WebSocketSession和捕捉异常对象, 具体用法与SpringMvc提供的全局异常捕捉处理一致, 暂不赘述.