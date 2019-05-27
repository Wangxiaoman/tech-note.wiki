## Redis设置过期的方式
```
expire ${key} ${seconds}
expireat ${key} ${timestamp}
pexpire ${key} ${milliSeconds}
pexpireat ${key} ${milliseconds-timestamp}

setex ${key} ${seconds} ${value} — 字符串独有方式

persist ${key} — 去掉过期
ttl ${key} — 查看剩余时间
```
## 常用过期策略
**定时删除**
方式：写入key值的时候，为key设置定时器，在key的过期时间到达，主动来删除key值
优点：删除时间精准
缺点：性能开销较大

**惰性删除**
方式：写入key值得时候，同时记录过期时间，当有该key的访问到达，检测该值的过期时间，如果该值过期，那么将该key删除
优点：性能开销较小
缺点：key的过期完全取决于key值的访问，内存碎片可能会很严重

**定期删除**
方式：启动一个定时任务，来扫描所有带有expire设置的key值，将过期的key淘汰。
优点：主动删除，占用性能较低
缺点：也会造成一些内存碎片和CPU性能的问题，但是消耗相对适中

Memcached采用的是惰性删除，而Redis采用的是惰性删除+定期删除
