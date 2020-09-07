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
public class WsTokenMessageAspectHandler extends DefaultWebsocketMessageAspectHandler {

    @Autowired
    private WsTokenCycleHandler wsTokenCycleHandler;

    @Override
    public void afterConnectionClosed(WebSocketSession session, CloseStatus status) {
        super.afterConnectionClosed(session, status);
        wsTokenCycleHandler.afterDestroySet(session, status);
    }

    @Override
    public void afterConnectionEstablished(WebSocketSession session) {
        super.afterConnectionEstablished(session);
        Assert.checkCondition(session instanceof StandardWebSocketSession, () -> WebsocketMessageEmitter.emit(WsOutboundBean
                .status(WsBusiCode.ILLEGAL_REQUEST_ERROR)
                .message("未获取到NativeSession"), session)
        );
        final Session nativeSession = TypeUtils.cast(session, StandardWebSocketSession.class, ParserConfig.getGlobalInstance()).getNativeSession();
        final Map<String, List<String>> requestParameterMap = nativeSession.getRequestParameterMap();
        final List<String> tokens = requestParameterMap.getOrDefault("token", new ArrayList<>());
        Assert.checkXorCondition(tokens.isEmpty(), () -> WebsocketMessageEmitter.emit(WsOutboundBean
                .status(WsBusiCode.ILLEGAL_REQUEST_ERROR)
                .message("未找到token, 请检查ws#url"), session)
        );
        /* aes解密, 获取加密数据域和对称密钥 */
        final String encryptToken = tokens.get(0);
        final StringTokenizer stringTokenizer = new StringTokenizer(encryptToken, ".");
        Assert.checkCondition(stringTokenizer.countTokens() == 2, () -> WebsocketMessageEmitter.emit(WsOutboundBean
                .status(WsBusiCode.ILLEGAL_REQUEST_ERROR)
                .message("请检查token规范"), session)
        );
        final String encryptHex = stringTokenizer.nextToken();
        final String encryptKeyHex = stringTokenizer.nextToken();
        try {
            log.info("#TOKEN_ORIGINAL# {}", encryptHex);
            log.info("#TOKEN_KEY# {}", encryptKeyHex);
            byte[] decryptBytes = AESUtils.decrypt_cbc(ByteUtils.hex2Bytes(encryptHex), ByteUtils.hex2Bytes(encryptKeyHex), true);
            final Long userId = Long.valueOf(StringUtils.toEncodedString(decryptBytes, Charsets.UTF_8));
            log.info("#TOKEN_DECODE# {}", userId);
            wsTokenCycleHandler.afterSessionTokenSet(session, userId);
        } catch (RuntimeException e) {
            log.warn("token数据:{} key:{} 解析失败", encryptHex, encryptKeyHex);
            WebsocketMessageEmitter.emit(WsOutboundBean
                    .status(WsBusiCode.ILLEGAL_REQUEST_ERROR)
                    .message("请检查token数据, 解析失败"), session
            );
        }
    }
```