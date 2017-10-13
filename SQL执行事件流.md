SQL 提交后，SQL 在Drill中的状态变化，及状态的传递，也是pipline形式的

## EventProcessor
Drill 节点状态变化及执行的profile信息变化，都由这个基类处理

## Foreman 节点
Foreman作为根节点记录所有子Fragment上报的状态，其实现EventProcessor子类: StateSwitch


## Fragment 节点
FragmentExecutor 实现EventProcessor子类：FragmentEventProcessor ,通过FragmentStatusReporter持有的到Foreman节点的ControlTunnel上报事件信息