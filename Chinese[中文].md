## Drill 扩展Calcite 点

主要扩展点在`SqlConverter`中展开,下面列出Calcite的扩展点及对应的Drill扩展实现类

### SqlParser.Config

DrillParserConfig

### SqlToRelConverter.Config 

SqlToRelConverterConfig

### RelDataTypeSystemImpl

DrillTypeSystem ，通过Calcite 的 `JavaTypeFactoryImpl`来使用这个扩展的实现

### CalciteCatalogReader

DrillCalciteCatalogReader  扩展了临时表的查找

### ChainedSqlOperatorTable 
 
通过此类，使用扩展的CalciteCatalogReader


### RelOptCostFactory

DrillRelOptCostFactory 、DrillCostFactory ， 扩展考虑了cost模型，除了原有的rowcount、cpu、io，扩展了network和memory 两个关注点


### RelOptCost

DrillRelOptCost ，与`RelOptCostFactory` 相对应的cost模型对象的扩展。

### SqlValidatorImpl

DrillValidator 









 