`WebsocketMessageAspectHandler`

`spring-boot-starter-websocket-plus`提供`DefaultWebsocketMessageAspectHandler`实现.

`DefaultWebsocketMessageAspectHandler`默认提供上下行数据, 建立连接，断开连接，传输异常数据日志打印以及上行数据规范的断言校验.

用户如有需求对建立连接&断开连接时提取token数据进行缓存注入/清理等操作.

只需要继承`DefaultWebsocketMessageAspectHandler`类, 复写`afterConnectionEstablished`&`afterConnectionClosed`方法并注入到spring容器即可.

```java
@Bean
@Role(BeanDefinition.ROLE_INFRASTRUCTURE)
/* 如果容器中存在WebsocketMessageAspectHandler的实现类, 默认提供的实现类不会注入到容器中 */
@ConditionalOnMissingBean(WebsocketMessageAspectHandler.class)
public WebsocketMessageAspectHandler websocketMessageAspectHandler() {
    return new DefaultWebsocketMessageAspectHandler();
}

@Slf4j
@Component
public class WsTristaMessageAspectHandler extends DefaultWebsocketMessageAspectHandler {

    @Override
    public void afterConnectionClosed(WebSocketSession session, CloseStatus status) {
        super.afterConnectionClosed(session, status);
        final String token = (String) session.getAttributes().get("TOKEN");
        if (StringUtils.isBlank(token)){
            return;
        }
        final User user = TypeUtils.castToJavaBean(session.getAttributes().get("USER_HOLDER"), User.class);
        log.warn("session:[{}] 清除:[{}] 相关会话缓存", session.getRemoteAddress(), user.getName());
        if (CollectionUtils.isEmpty(user.getTokens())){
            user.getTokens().remove(token);
        }
        // 清除当前session的attributes缓存.
        session.getAttributes().clear();
    }

    @Override
    public void afterConnectionEstablished(WebSocketSession session) {
        super.afterConnectionEstablished(session);
        final Session nativeSession = TypeUtils.castToJavaBean(session, StandardWebSocketSession.class).getNativeSession();
        final Map<String, List<String>> requestParameterMap = nativeSession.getRequestParameterMap();
        final List<String> tokens = requestParameterMap.getOrDefault("token", new ArrayList<>());
        Assert.checkXorCondition(tokens.isEmpty(), () -> WebsocketMessageEmitter.emit(WsOutboundBean.topic(WsNativeTopic.NO_TOPIC.topic)
                .status(WsBusiCode.ILLEGAL_REQUEST_ERROR)
                .message("未找到token, 请检查ws#url").build(), session)
        );
        final String encryptToken = tokens.get(0);
        try {
            final Object userId = TokenUtils.decryptToken(encryptToken);
            
            final User userHolder = findByUserId(userId);
            if (CollectionUtils.isEmpty(userHolder.getTokens()) || !userHolder.getTokens().contains(encryptToken)){
                throw new IllegalArgumentException("token已失效, 请重新登陆平台");
            }
            // 当前session绑定用户和token信息.
            session.getAttributes().put("USER_HOLDER", userHolder);
            session.getAttributes().put("TOKEN", encryptToken);
        } catch (NoSuchElementException e) {
            log.warn("token: {} 解析失败", encryptToken, e);
            WebsocketMessageEmitter.emit(WsOutboundBean
                    .topic(WsNativeTopic.NO_TOPIC.topic)
                    .status(WsBusiCode.ILLEGAL_REQUEST_ERROR)
                    .message("请检查token数据, 解析失败").build(), session
            );
        } catch (IllegalArgumentException | IllegalStateException e) {
            log.warn("token: {} 解析失败", encryptToken, e);
            WebsocketMessageEmitter.emit(WsOutboundBean
                    .topic(WsNativeTopic.NO_TOPIC.topic)
                    .status(WsBusiCode.ILLEGAL_REQUEST_ERROR)
                    .message(String.format("请检查token数据, 解析失败: %s", e.getMessage())).build(), session
            );
            // 强制关闭ws连接.
            session.close(CloseStatus.BAD_DATA);
        }
    }

    @Override
    public void handleOutboundMessage(WebSocketSession session, WsOutboundBeanSpecification outboundBean) {
        if (Objects.nonNull(outboundBean)) {
            WebsocketMessageEmitter.emit(outboundBean, session);
        }
    }
}
```