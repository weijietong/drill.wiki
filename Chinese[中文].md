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







 