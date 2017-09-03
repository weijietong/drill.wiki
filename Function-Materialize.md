## Process
Below will describe the build process of a function call occurs at the Project physical operator.

>
 * Every function materialization will occur at the setUpSchema phase of a physical operator execution. Every LogicalExpression has a corresponding Function ,vice versa.
  
 * ExpressionTreeMaterializer will be ingested by the LogicalExpressions. It will leverage the MaterializeVisitor to traverse every LogicalExpression. Once a FunctionCall (LogicalExpression) is visited ,it will be replaced by a new materialized one DrillFuncHolderExpr. Compared to the original source FunctionCall logical expression, the materialized one holds enough information to execute this function such as parameter references ,function class template definition and so on.

  * ClassGenerator will generate the runtime codes by the materialized logical expressions.