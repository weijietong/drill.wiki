## RecordBatch
物理算子大多继承自AbstractRecordBatch,其中一个重要成员属性是container, ```   protected final VectorContainer container;  ```,表明一个RecordBatch由ValueVector组成,而VectorContainer作为一个容器，用一个VectorWrapper封装一个ValueVector,组合的VectorWapper,构成这个vector的容器。

RecordBatch的一个重要方法``` public IterOutcome next(); ``` ,整个PipeLine 的链路是这样的： 
- FragmentExecutor.run() 方法中，对于该要执行的major fragment里的RootExec，循环调用其next()方法，一次next相当于是发起了对于这个major fragment的所有minor fragment的执行链路的触发，是一个batch 数据的pipeline的处理过程；重要代码片段： ```    queryUserUgi.doAs(new PrivilegedExceptionAction<Void>() {
        @Override
        public Void run() throws Exception {
          injector.injectChecked(fragmentContext.getExecutionControls(), "fragment-execution", IOException.class);
          /*
           * Run the query until root.next returns false OR we no longer need to continue.
           */
          while (shouldContinue() && root.next()) {
            // loop
          }

          return null;
        }
      });```

## WritableBatch


## 