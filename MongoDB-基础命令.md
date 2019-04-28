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