## transferOwnership




## PooledByteBufAllocatorL

VV的内存分配，最终都借助于AllocationManager的静态属性： ``` static final PooledByteBufAllocatorL INNER_ALLOCATOR = new PooledByteBufAllocatorL(DrillMetrics.getRegistry()); ``` ;  也就是说这个类在一个jvm内有这样一个唯一的对象，这个PooledByteBufAllocatorL 对象借助于内部类 `InnerAllocator` 一个来自于netty 的`PooledByteBufAllocator` 


