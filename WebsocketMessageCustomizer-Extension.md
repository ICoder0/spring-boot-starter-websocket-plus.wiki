`WebsocketMessageCustomizer`

`DefaultWebsocketMessageCustomizer`默认提供上行数据(消息序号, 函数枚举)缓存处理, 用于下行数据自动下发时消息序号的自动装配.

```java
public class DefaultWebsocketMessageCustomizer implements WebsocketMessageCustomizer {

    @Override
    public void customize(WebSocketSession session, WebSocketMessage<?> message) {
        final String payloadFunctionCodeDecodeName  = WebsocketPlusProperties.payloadFunctionCodeDecodeName;
        final String payloadSequenceDecodeName      = WebsocketPlusProperties.payloadSequenceDecodeName;

        if (org.springframework.util.TypeUtils.isAssignable(TextMessage.class, message.getClass())) {
            final TextMessage textMessage = TypeUtils.cast(message, TextMessage.class, ParserConfig.getGlobalInstance());
            final WsInboundBeanSpecification wsInboundBeanSpecification = JSON.parseObject(textMessage.getPayload(), WebsocketPlusProperties.inboundBeanClazz);
            session.getAttributes().put(payloadSequenceDecodeName, wsInboundBeanSpecification.sequence());
            session.getAttributes().put(payloadFunctionCodeDecodeName, wsInboundBeanSpecification.functionCode());
        }
    }
}
```

该默认实现不可覆盖, 用户如有其他需求, 只需实现WebsocketMessageCustomizer接口即可.