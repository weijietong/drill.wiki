## SchemaPlus tree

* 在SchemaTreeProvider中的`createRootSchema(SchemaConfig schemaConfig)`方法中，通过`SchemaFactory`接口的 `registerSchmas`方法，注册各个插件的`Schema`到Calcite的默认提供的`SchemaPlus`上，形成Schema的父子关系的树，所以每个插件都要实现Drill的`SchemaFactory`组件接口，实现自己的Calcite `Schema`接口(通过继承Drill的`AbstractSchema`)