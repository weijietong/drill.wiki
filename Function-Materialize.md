## Process
Below will describe the build process of a function call occurs at the Project physical operator.

>
 * Every function materialization will occur at the `setUpSchema` phase of a physical operator execution. Every `LogicalExpression` has a corresponding Function ,vice versa.
  
 * `ExpressionTreeMaterializer` will be ingested by the `LogicalExpression`s. It will leverage the `MaterializeVisitor` to traverse every `LogicalExpression`. Once a `FunctionCall` (LogicalExpression) is visited ,it will be replaced by a new materialized one `DrillFuncHolderExpr`. Compared to the original source `FunctionCall` logical expression, the materialized one holds enough information to execute this function such as parameter references ,function class template definition and so on.Deeply, `ExpressionTreeMaterializer` will find the corresponding registered function from the `FunctionImplementationRegistry` which delegate to the local or dynamic registry implementation according to the function name and parameter types. To the local e.g. `LocalFunctionRegistry` ,it will scan all the jars to find the classes annotated by `FunctionTemplate` at `Drillbit` startup time. The founded class will be packed as `DrillFuncHolder`. The core process to abstract the founded class as a `DrillFuncHolder` is at the method `FunctionConverter.getHolder`

 * `DrillFuncHolder` holds the core codegen logic to generate the aggregation method like sum, count and so on.

  * `ClassGenerator` will generate the runtime codes by the materialized logical expressions.