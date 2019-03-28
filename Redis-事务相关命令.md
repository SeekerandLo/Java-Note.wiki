## 事务介绍
&emsp;&emsp;事务可以一次执行多个命令，并且有两个重要的保证
- 事务是一个单独隔离的操作，事务中的所有命令都会序列化的执行，按顺序的执行，事务在执行过程中，不会被客户端的其他命令所发来的请求命令所打断
- 事务是一个原子操作，事务中的命令要不全部执行，要不全部不执行

## 相关命令

### MULTI(multi)
```
> mutli
> OK
```
- multi 声明一个事务，以后的命令会全部加到命令队列中，之后添加命令如下，直到使用`exec`命令，启动事务，这些命令才会执行。
```
> set k1 v1
> QUEUED
> set k2 v2
> QUEUED
```

### EXEC(exec)
执行事务队列，会执行队列中正确的命令，错误的返回错误信息
```
> set a 3
> QUEUED
> lpop a
> QUEUED
> exec
1) OK
2) (error) WRONGTYPE Operation against a key holding the wrong kind of value
```

### DISCARD(discard)
放弃事务，清除事务队列

### WATCH(watch)
可以监控一个或多个key，如果事务执行之前key的value被改变，则事务中断

### UNWATCH(unwatch)
取消对所有key的监控
