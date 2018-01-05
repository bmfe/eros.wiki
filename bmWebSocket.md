## bmWebSocket
bmbmWebSocket用于创建一个webSocket会话，api和使用方式与[weex官方WebSocket](http://weex.apache.org/cn/references/modules/websocket.html)。
## 引用方式 
`var bmWebSocket = weex.requireModule('bmWebSocket')`
## API
### webSocket(url, protocol)
创建 WebSockets，并连接服务器

### send(data)
通过WebSocket连接向服务器发送数据

### close(code,reason)
关闭 WebSockets 的链接
### onopen
链接打开的监听
### onmessage(options)
消息事件的监听器
### onclose(options)
关闭事件的监听器
### onerror(options)
错误事件的监听器
