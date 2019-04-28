## MongoDB 基础操作
###
- objectId

### 基础命令 
- show dbs 查看数据库
- show collections 查看集合

### 插入
- db.collection.insert()
- db.collection.insertOne()
- db.collection.insertMany()

### 查询
- db.collection.find()
  - 指定等于条件  find({ field:value , ...})
  - 使用查询操作符指定条件 find( field:{ operator:value } , ...)。例：db.users.find( { status: { $in: [ "P", "D" ] } } )
  - **返回指定字段及默认的_id字段**，find({ status: "A" }, { name: 1, status: 1 })，将查询 status 为 A 的文档，返回 name 字段和 status 字段
  - **只返回指定字段**，find({ status: "A" }, { name: 1, status: 1, _id:0 })，将不会返回 _id 字段
  - **返回除排除字段之外的所有字段**，find({ status: "A" }, { name: 0 })，将会返回除了 name 之外的所有字段
  - [返回嵌入文档中的指定字段](http://www.mongoing.com/docs/tutorial/project-fields-from-query-results.html#return-specific-fields-in-embedded-documents)
  - [排除嵌入文档中的特定字段](http://www.mongoing.com/docs/tutorial/project-fields-from-query-results.html#suppress-specific-fields-in-embedded-documents)
  - [映射数组中的特定字段](http://www.mongoing.com/docs/tutorial/project-fields-from-query-results.html#projection-on-embedded-documents-in-an-array)
  - [映射返回数组中特定的数组元素](http://www.mongoing.com/docs/tutorial/project-fields-from-query-results.html#project-specific-array-elements-in-the-returned-array)
### 修改
- db.collection.update()
- db.collection.updateOne()
- db.collection.updateMany()
- db.collection.replace()

### 删除
- db.collection.remove({}) 
  - 默认删除多个，
  - 必须传参，不传参报错，如果传递了参数但是是{}的，会删除全部的
- db.collection.deleteOne()
- db.clooection.deleteMany()
- db.collection.drop()
  - 删除集合
  - 当时删除集合中的最后一个集合时数据库也会删除