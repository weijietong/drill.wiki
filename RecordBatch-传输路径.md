## RecordBatch
物理算子大多继承自AbstractRecordBatch,其中一个重要成员属性是container, ```   protected final VectorContainer container;  ```,表明一个RecordBatch由ValueVector组成,而VectorContainer作为一个容器，用一个VectorWrapper封装一个ValueVector,组合的VectorWapper,构成这个vector的容器。

RecordBatch的一个重要方法``` public IterOutcome next(); ``` ,整个PipeLine 的链路是这样的： 
- FragmentExecutor.run() 方法中，对于该要执行的major fragment里的RootExec，循环调用其next()方法，一次next相当于是发起了对于这个major fragment的所有minor fragment的执行链路的触发，是一个batch 数据的pipeline的处理过程；重要代码片段： 
``` 
          /*
           * Run the query until root.next returns false OR we no longer need to continue.
           */
          while (shouldContinue() && root.next()) {
            // loop
          }
```
每个RootExec 都有一个incomming RecordBatch 也就是其孩子的RecordBatch，见```RootExec getRoot(FragmentContext context, SingleSender config, List<RecordBatch> children)``` 方法构造RootExec时，会设置每个RootExec的incomming RecordBatch;

- RootExec 会将next调用转换为抽象的innextNext()方法的调用，这个抽象方法不同的子类有不同的实现，但大同小异，以SingleSenderRootExec为例，整体是调用```public final IterOutcome next(final RecordBatch b)``` （ 这儿会进一步的转换为``` public IterOutcome next()```方法的调用；）  传入子batch : incomming ,得到处理结果IterOutcome，根据结果的暗示，如果是ok 的话，调用incomming的getWritableBatch方法，将处理好的bytebuf 封装为FragmentWritableBatch通过DataTunnel传输出去，这里提炼出了两个骨架方法： ``` public IterOutcome next()``` 和 ``` WritableBatch getWritableBatch() ```

- 

## WritableBatch

待补充...

## RecordBatchLoader 

RecordBatchLoader 负责将IncommingBuffers中的buffers反序列化转换为对应的ValueVectors.像UnorderedReceiverBatch 、MergingRecordBatch 这样的物理算子负责接收网络对端数据的，都有RecordBatchLoader的属性，用来得到对端发来的ValueVector的集合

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


## ImplCreator

## RootExec

RootExec 触发RootCreator创建RootExec


## RootCreator
RootCreator 触发所有子operator对应的BatchCreator创建对应的RecordBatch ,并将子operator的List<RecordBatch> 作为参数传给RootCreator的getRoot() 方法，创建RootExec

关键接口getRoot()

## BatchCreator
关键接口getBatch



Create RecordBatch tree (PhysicalOperator implementations) for a given PhysicalOperator tree.


