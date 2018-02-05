## transferOwnership




## PooledByteBufAllocatorL

VV的内存分配，最终都借助于AllocationManager的静态属性：
 ``` static final PooledByteBufAllocatorL INNER_ALLOCATOR = new PooledByteBufAllocatorL(DrillMetrics.getRegistry()); ``` 
 也就是说这个类在一个jvm内有这样一个唯一的对象，这个PooledByteBufAllocatorL 对象借助于内部类 `InnerAllocator` 一个来自于netty 的`PooledByteBufAllocator` . 


InnerAllocator 负责真正的全局的buffer分配，内存分配涉及到netty的直接方法是`InnerAllocator.newDirectBufferL`   方法；DrillBuf底层对应的buffer可能是请求内存小于chunk大小的`PooledUnsafeDirectByteBuf` 或者请求内存大于chunk大小时的`UnpooledByteBufAllocator`

## Drill在Netty buffer上做的事情

Drill 中增加的BaseAllocator及Accountant、BufferLedger,目的是：
* Drill定义好一个Allocator，定义好了内存配额
* 内存分配使用的时候，先校验内存使用是否超过配额，不超过的情况下，记录内存使用量，再真正的向netty的allocator申请真正的内存
* 提前校验内存是否超额的好处是，超额时抛出自定义的`OutOfMemoryException` 而不是等系统抛出`OutOfMemoryError`,给系统自恢复的契机


