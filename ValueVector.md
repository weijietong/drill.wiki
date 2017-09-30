
## 重要属性

* allocationSizeInBytes int   与之关联的方法： reAlloc() ，allocateNew(), allocateNewSafe()，每次分配的时候，都是从上次分配的内存大小*2 得到新的内存大小，再将旧内存的数据搬迁到新内存中

* allocationMonitor int   与上个属性有关，帮助观察分配的次数

## 重要方法

* setValueCount  设置一个VV的行数，这意味着这个VV是个不可变更的VV了，这个动作最终设置的是底层DrillBuf的writeIndex