`WebsocketMessageCustomizer`

用于扩展用户处理上行数据后续操作的接口.

```java
@Before(
    value = "execution(* com.icoder0.websocket.spring.WebsocketArchetypeHandler.handleInboundMessage(..))&& args(session, message)",
    argNames = "session, message"
)
public void handleInboundMessage(WebSocketSession session, WebSocketMessage<?> message) {
    this.websocketMessageAspectHandler.handleInboundMessage(session, message);
    // 在WebsocketMessageAspectHandler生命周期处理类处理inboundMessage之后执行.
    this.websocketMessageCustomizerRegistry.handleWebsocketMessageCustomizer(session, message);
}
```

```java
@Order
@Component
public class CustomWebsocketMessageCustomizer implements WebsocketMessageCustomizer {

    @Override
    public void customize(WebSocketSession session, WebSocketMessage<?> message) {
        if (org.springframework.util.TypeUtils.isAssignable(TextMessage.class, message.getClass())) {
            final TextMessage textMessage = TypeUtils.cast(message, TextMessage.class, ParserConfig.getGlobalInstance());
            final WsInboundBean wsInboundBean = JSON.parseObject(textMessage.getPayload(), WsInboundBean.class);
            final JSONObject jsonObject = JSON.parseObject(wsInboundBean.getParams());
            if (jsonObject.containsKey("somekey")) {
               final String data = jsonObject.getString("somekey");
               session.getAttributes().putIfAbsent("somekey", data);
            }
        }
    }
}
```