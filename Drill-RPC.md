## Netty RPC 的扩展

* RemoteConnection
 
 由于Netty rpc 的异步处理，所以需要一个请求与处理的关联关系，方便异步处理时找到对应的处理类，这里的重点是`RequestIdMap`，它维护了一个单机自增的id 和RpcOutcome之间的关系；而这个id 作为coordinator id 在一个连接中，会发送到对方，对方响应后，也会发回来。  
 RemoteConnection 的  ```<V> ChannelListenerWithCoordinationId createNewRpcListener(RpcOutcomeListener<V> handler, Class<V> clazz)  ``` 方法会将这个链接的响应与一个id关联起来，```  <V> RpcOutcome<V> getAndRemoveRpcOutcome(int rpcType, int coordinationId, Class<V> clazz); ``` 方法会在链接得到响应的时候，根据id得到之前关联的处理类。 响应部分使用RpcOutcome 见RpcBus.InboundHandler，一个Netty的MessageToMessageDecoder实现。