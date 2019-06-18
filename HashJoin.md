假设build table T1 ([k0, v0], [k1,v1], [k2,v2],[k3,v3] .....)

按照hashjoin 的算法，build 阶段需要将build key 及value 存储到HashTable中，

## 问题1 如何存放build key 使得内存空间充分使用？

假设T1 表的所有key 没有重复，也就是冲突， 按从0 开始编号，0，1，2，.... 有这样的索引号，称之为keyIndex

build 阶段,构建HashTable, 需要将所有所有行的所有key ，插入到HashTable中，为了顺序存放key值，及空间利用， 最简单有效的方法是，分配一块空间,让后按插入顺序，顺序的按行号，插入到这个空间，而Drill 正是这么实现的，这块空间就是`HashTableTemplate.BatchHolder`所管理的一块空间； 

为了不产生内存碎片，内存的分配都是整块申请的，那前面的BatchHolder 只是一个有限容量的HashTable.BATCH_SIZE 也就是(Character.MAX_VALUE+1)个 build key,value 的空间，大于这个值的行号数据怎么放呢？

答案很简单，再申请这样一个BatchHolder， 这些BatchHolder 组成一个数组，也就是HashTableTemplate.batchHolders ， 这样，当我们知道一个build 表的行号时，如果要定位这个行号在哪个BatchHolder的哪一行，就很容易得到答案了，假设 batchHolders 数组大小为 a ， bathcHolder 容量个数为b, 那么这个行号对应的batchHolder 为 keyIndex/b +1 , 在这个batchHolder 中的位置则为： keyIndex % b；


## keyIndex 如何产生？

HashTableTemplate中的int freeIndex  初始为0， 单调递增，其值就对应着keyIndex

HashTableTemplate中有个IntVector startIndices ，可以理解为int 数组，初始值为-1, 这个数组的容量是hashtable的大小 也是hashtable bucket个数， hash(buildKey) 得到build key 的hashCode,   hashCode%bucketSize得到数组下标，下标的值分3种情况讨论：

如果值为-1 表示这个bucket 还未被占用，未产生冲突，则keyIndex + 1，在 build key 插入BatchHolder后，将这个下标的值改为keyIndex;

若非-1 ,则表示这个bucket已经被占用了，这个值就是keyIndex ，根据前面的描述，这个keyIndex 充当了全局行号的作用，根据前面的描述，由keyIndex和batchHolders 即可找到对应的batchHolder 所存放的build Key 原始者； 将原始值与新插入的build key值做equal 比较，如果相等，则表示完全相同的build key ，将此keyIndex直接返回，待HashJoinHelper处理；若不等，则表示虽然hash code 一样，但值不一样，这时候将keyIndex + 1 , 这个新的keyIndex 就代表了这个要插入batchHolder的build key, 然后将build key 插入到 batchHolder中；

## keyIndex 作用

从上面可以看出keyIndex 是distinct 的build key 的递增标识符，keyIndex 及其重要；

### batchHolder 冲突列表
batchHolder中的冲突列表是IntVector links, 当不存在冲突时，存放的是-1， 存在冲突的时候，存放的是keyIndex; keyIndex 在这里相当于一个逻辑指针，所谓逻辑指针的逻辑是指：根据keyIndex 可以算出对应的build key 在batchHolders 中的哪个batchHolder中的哪一行；

### HashJoinHelper

build 时，每次插入build keys 到HashTable,都会返回keyIndex;

而插入的这一行实际由两个数值确定，一个是batchIndex 即第几个RecordBatch ，一个是recordIndex 即这个RecordBatch中的第几行;这两个int类型可以合并成一个long类型值 称为compositeIndex，这样 keyIndex 和compositeIndex 之间的对应关系就可以保存下来;

在HashJoinHelper中，就记录了keyIndex 与compositeIndex 直接的关系， 如果有相同的keyIndex 不同的composite index 被插入了，这时候，HashJoinHelper 就要记录下这个冲突链接，表示build 端 某几行相同的build key 的存在；这个以备probe 阶段使用，这个关系保存在HashJoinHelper.startIndices中

## build batch 及build key 存储

build 阶段所有的batch 会存成在HashJoinBatch类里的ExpandableHyperContainer 类型的特殊VectorContainer里,这个batch的container 会在probe 阶段，读取build 表的列数据的时候用到;

构造hashtable的时候，build 表的join key 会额外存放在HashTable 的BatchHolder的VectorContainer里(也就是`htContainer` 变量),这样在probe 阶段比较join key 是否相等的时候，build 表的key 值就是从这个htContainer里取的

probe batch 与probe key 没有额外存储














