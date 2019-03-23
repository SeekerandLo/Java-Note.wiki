Welcome to the redis-note wiki!

&emsp;&emsp;redis 是一个开源的，内存中的数据结构系统，是`nosql`的代表,可以用作数据库，缓存，消息中间件，在此将介绍`redis`的知识及自己学习的历程，希望能够有所收获。

## redis 的格式
&emsp;&emsp;在没有学习redis时，就一直听其他人说，redis简单，知道 **key-value** 就可以了，就像java中的map,使用 **get key** 的方式，就能获取到 **value**。当学习redis后发现，redis不仅仅是使用简单的key-value的格式存储，还可以存储其他的数据结构，支持不同类型的值，下面将介绍redis中数据类型

## 数据类型介绍

### Strings(字符串类型)
Strings 是 redis 中最基本的数据类型，和我们知道的字符串是一样的，
