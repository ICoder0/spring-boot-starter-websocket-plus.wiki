```yml
websocket-plus:
  asyncSendTimeout: 6000
  maxSessionIdleTimeout: 60000
  spelVariableName: inbound
  inboundBeanClazz: com.icoder0.websocket.core.model.WsInboundBean
  outboundBeanClazz: com.icoder0.websocket.core.model.WsOutboundBean
  inboundSpecification: {sequence:0, topic:xxx, version:0, params:{}}
  outboundSpecification: {sequence:0, topic:xxx, code:xxx, message:{"action success"}, content:{}}
  payloadTopicDecodeName: code
  payloadParamsDecodeName: sequence
  payloadSequenceDecodeName: params
  maxBinaryMessageBufferSize: 10240
  maxTextMessageBufferSize: 10240
  withSockJS: false
  origins: *
```

用户如有需求重新定义实现上行数据格式或者下行数据格式.

只需要在配置参数中修改inboundBeanClazz/outboundBeanClazz属性值即可.

如果对消息序号, 业务参数, 函数枚举字段名有改动.

需要在配置参数中修改payloadParamsDecodeName, payloadFunctionCodeDecodeName, payloadSequenceDecodeName字段值.

inboundSpecification和outboundSpecification, 用于定义上/下行数据规范校验时异常输出的提示文案.

spelVariableName 用于修改@WebsocketMethodMapping表达式中的变量名 `#inbound.code == 1001` => `#req.code == 1001`
