在此将介绍`redis`的基础知识。

## Redis 的格式
&emsp;&emsp;在没有学习redis时，就一直听其他人说，redis简单，知道 **key-value** 就可以了，就像java中的map,使用 **get key** 的方式，就能获取到 **value**。当学习redis后发现，redis不仅仅是使用简单的key-value的格式存储，还可以存储其他的数据结构，支持不同类型的值，下面将介绍redis中数据类型

## 数据类型介绍

- Strings(字符串类型)是 redis 中最基本的数据类型，即字符串。
- Lists(列表类型)是一个列表，一个列表有一个key，但是可以有多个value。是一个链表类型，通过`push` `pop`来获取元素。可做栈，队列。
- Sets(集合)是 Strings 类型的无序集合。每个集合中的各个元素不能重复。
- Sorted Sets(有序集合)也是 Strings 类型元素的集合，每个元素都有一个权，通过权来排序。通过权值有序获取元素。
- Hashe(哈希)类似于map，key是string，value是一个键值对

## 基本命令
### string
`set key value` :set方法  
`append key value` :在该key的value后拼接value  
`strlen key` :获取该key的value的长度  
`incr key` :将该key的value转成Integer格式，加1，如果不能转成数字的会报错  
`incyby key #` :增加 #(一个数字)  
`decrby key #` :减少 #  
`getrange key start end` :提供范围获取value，{0，-1}是获取全部，{0，index}获取一部分   
`setrange key offset value` :从offset开始set value，如果offset是0，会替换前面。如果offset是value的长度，就相当于拼接  
`setex key expire value` :set一个有寿命的key value，expire 过后会删除key value  
`setnx key value` :如果不存在key，就set value，如果存在不操作  
`mset key value [key value ...]` :批量set key value  
`mget key [key ...]` :批量的get key  

***
### list
`lpush key value [value ...]` :插入  
`lrange key start end` :获取  
`rpush key value [value ...]` :插入  
`lpop key` :出栈顶  
`rpop key` :出栈底  
`lindex key index` :按照索引获取元素，从上到下  
`llen key` :获取list的元素的个数  
`lrm key count value` :删除多个值    
`ltrim key start end` :截取一个范围的值再赋给key  
`rpoplpush source destination` :出栈一个栈底再入栈到另一个的栈顶  
`lset key index value` :把指定index上的元素换成value  
`linsert key before|after pivot value` :在pivot 之前|之后 插入value

***

### set
`sadd key member [member ...]` :添加  
`smembers key` :查看  
`sismember key member` :查看该set中是否含有某个成员，含有返回1，没有返回0  
`scard key` :获取该set中的元素个数   
`srandmember key [count]` :随机在该set中返回count个元素  
`spop key [count]` :随机出栈，不写count默认1个  
`smove source destination member` :把source中的member移动到destination中
- 数学集合类  
`sdiff key [key ...]` :多个set之间的差集  
`sinter key [key ...]` :多个set的交集  
`sunion key [key ...]` :多个set的并集  

***
### hash
`hset key field value` :set一个hash的值，“value” 以键值对的形式    
`hget key field` :get一个hash中某个field的value  
`hmset key field value [field value ...]` :set多个键值对到hash中    
`hgetall key` :获取整个hash的内容  
`hdel key field [field ...]` :删除hash中的 field 和 value  
`hlen key` :获取hash的元素(键值对)的个数   
`hexists key field` :判断hash中是否含有field，如果有返回1，没有返回0  
`hkeys key` :获取hash中的所有field  
`hvals key` :获取hash中的所有value  
`hincrby key field increment` :给hash的对象的field的value增加increment(value需能转化为Integer)  
`hincrbyfloat key field increment` :增加increment，但是是float型的小数，与Integer相加需认真  
`hsetnx key field value` :如果不存在field才set值，返回1，如果存在不会set，返回0 

*** 
### zset(sorted set)
`zadd key [NX|XX] [CH] [INCR] score member [scord member ...]` :不加参数的话，只是添加key和带有scord的value。  
- zadd参数介绍  
`XX` :仅更新存在的成员，不添加新成员  
`NX` :如果不存在才更新，只添加新成员  
`CH` :修改返回值为发生变化的成员总数，原始是返回新添加成员的总数 (CH 是 changed 的意思)。更改的元素是新添加的成员，已经存在的成员更新分数。 所以在命令中指定的成员有相同的分数将不被计算在内。注：在通常情况下，ZADD返回值只计算新添加成员的数量。 
`INCR` :当ZADD指定这个选项时，成员的操作就等同ZINCRBY命令，对成员的分数进行递增操作。   

`zrange key start end [withscords]` :获取zset的值，如果不填`withscores`获取的只是value，填上获取的还有score  
`zrem key member [member ...]` :删除zset下的一个或多个value

`zrangebyscore key min max [withsocres] [limit offset count]` :获取指定score范围的value  
- zrangebyscore参数介绍  
`(` :不包含，(90 表示不包含90的value  
`limit offset count` :从结果中再截取，offset开始下标，count个数  

`zcard key` :获取set的元素的个数，只算value的个数  
`zcount key min max` :统计score在min~max之间的value的个数  
`zrank key member` :获取member在zset中的index  
`zscore key member` :获取zset中member的score  
`zrevrank key member` :逆序zset获取member的index  
`zrevrange key start stop [withscores]` :逆序zset，输出  
`zrevrangebyscore key max min [withscores] [limit offset count]` :score从大到小，输出  
  