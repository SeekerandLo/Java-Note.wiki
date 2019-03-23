在此将介绍`redis`的基础知识。

## redis 的格式
&emsp;&emsp;在没有学习redis时，就一直听其他人说，redis简单，知道 **key-value** 就可以了，就像java中的map,使用 **get key** 的方式，就能获取到 **value**。当学习redis后发现，redis不仅仅是使用简单的key-value的格式存储，还可以存储其他的数据结构，支持不同类型的值，下面将介绍redis中数据类型

## 数据类型介绍

- Strings(字符串类型)是 redis 中最基本的数据类型，即字符串。
- Lists(列表类型)是一个列表，一个列表有一个key，但是可以有多个value。是一个链表类型，通过`push` `pop`来获取元素。可做栈，队列。
- Sets(集合)是 Strings 类型的无序集合。每个集合中的各个元素不能重复。
- Sorted Sets(有序集合)也是 Strings 类型元素的集合，每个元素都有一个权，通过权来排序。通过权值有序获取元素。
- Hashe(哈希)类似于map，key是string，value是一个键值对