## RecordBatch
物理算子大多继承自AbstractRecordBatch,其中一个重要成员属性是container, ```   protected final VectorContainer container;  ```,表明一个RecordBatch由ValueVector组成,而VectorContainer作为一个容器，用一个VectorWrapper封装一个ValueVector,组合的VectorWapper,构成这个vector的容器。

## WritableBatch


## 