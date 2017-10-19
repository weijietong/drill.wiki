
## 总线设计

类似于计算机体系的总线设计，Drill 的每个Drillbit都有一个总线WorkEventBus. 一个查询被分成很多个PlanFragment,分发到很多个Drillbit上去执行的时候，Drillbit从Controller通道接收到一个PlanFragment，都会注册到WorkEventBus ,注册后的PlanFragment不会立即执行，而是等到从Data通道上接收到数据后，才会到总线上找到对应的PlanFragment来处理数据，数据和PlanFragment之间必然要有对应关系，这之间的纽带就是FragmentHandle,其PB定义如下，一目了然：
```
message FragmentHandle {
	optional exec.shared.QueryId query_id = 1;
	optional int32 major_fragment_id = 2;
	optional int32 minor_fragment_id = 3;
	optional exec.shared.QueryId parent_query_id = 4;
}
```