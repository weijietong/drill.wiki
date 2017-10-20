## Netty RPC 的扩展

* RemoteConnection

 RemoteConnection 的  ```<V> ChannelListenerWithCoordinationId createNewRpcListener(RpcOutcomeListener<V> handler, Class<V> clazz)  ``` 方法会将这个链接的响应与一个id关联起来，```  <V> RpcOutcome<V> getAndRemoveRpcOutcome(int rpcType, int coordinationId, Class<V> clazz); ``` 方法会在链接得到响应的时候，根据id得到之前关联的处理类， 这个id 与处理类关联的类是`RequestIdMap`