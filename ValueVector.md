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


## 