
## 重要属性

* allocationSizeInBytes int   与之关联的方法： reAlloc() ，allocateNew(), allocateNewSafe()，每次分配的时候，都是从上次分配的内存大小*2 得到新的内存大小，再将旧内存的数据搬迁到新内存中

* allocationMonitor int   与上个属性有关，帮助观察分配的次数