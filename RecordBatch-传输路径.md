## 接收端

 IncommingBuffers 承载了网络对端发来的buffers ,FragmentContext 有IncommingBuffers属性

 IncommingBuffers 的重要属性是` Map<Integer, DataCollector> collectorMap;` ,它维护了fragmentId与对应的DataCollector之间的关系，DataCollector 顾名思义是个数据收集器，相当于一个阻塞队列，新收到的buffers会被放在这里，DataCollector 通过` public boolean batchArrived(int minorFragmentId, RawFragmentBatch batch)` 方法将收到的buffers batch 收集起来。

  前面说到DataCollector 相当于一个阻塞队列，这个体现在`AbstractDataCollector`类的`  protected final RawBatchBuffer[] buffers;`属性上,一批buffer的获取操作由RawBatchBuffer实现，RawBatchBuffer的公共抽象基类`BaseRawBuffer`里的属性`  protected BufferQueue<T> bufferQueue;` 这个BufferQueue 实实在在的实现了阻塞队列的功能，看看其定义：
```  
  protected interface BufferQueue<T> {
    public void addOomBatch(RawFragmentBatch batch);
    public RawFragmentBatch poll() throws IOException;
    public RawFragmentBatch take() throws IOException, InterruptedException;
    public boolean checkForOutOfMemory();
    public int size();
    public boolean isEmpty();
    public void add(T obj);
  }
```
是不是和常见的队列定义很像。  
    BufferQueue有两个实现，`SpoolingRawBatchBuffer` : 超过内存容量的数据写到磁盘 和`UnlimitedRawBatchBuffer` 全放内存没限制。这个BufferQueue的实现非常重要，因为Drill 是pipeline 形式，在不同major fragment间传递数据的，如果下游的major fragment产生数据速率过快，而上游的major fragment 还有的算子又比较耗时，如果不控制下游数据的输出速率的话，上游的major fragment很有可能会积压很多数据，内存爆掉，所以这个速率控制，就是又这个BufferQueue 实现的。  
    每个网络读过来的data ,被包装成`RawFragmentBatch` ,里面还有个属性`AckSender sender` ,BufferQueue 通过控制何时调用sender.sendOk 和发送端的Sender协同配合，发送端在发送数据的时候，会控制发送速率，只有发送出3个,且3个都有ok确认后，才会继续发送。这块逻辑在`DataTunnel.sendRecordBatch`里实现。

## 发送端

  发送端的相关算子有：`PartitionSenderRootExec` , `SingleSenderCreator` 


## RecordBatchLoader 

RecordBatchLoader 负责将IncommingBuffers中的buffers反序列化转换为对应的ValueVectors.像UnorderedReceiverBatch 、MergingRecordBatch 这样的物理算子负责接收网络对端数据的，都有RecordBatchLoader的属性，用来得到对端发来的ValueVector的集合

