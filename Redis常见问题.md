## 需要关注的命令
* 持久化命令：save （bgsave）

    其中save是不会fork出子进程进行落盘的，因此不会占用额外的内存，但是缺点是会中断save过程中的请求； bgsave会fork子进程，占用额外的内存，但是不会中断当前服务。

* 查询命令：keys *

    此命令在key值多的时候会占用大量内存，线上环境不要使用。

* 扫描命令：scan n

    n不要大于1W，有特殊需求联系运维，如果需要查找匹配类型的key，可以使用类似下面的命令，这种命令是通过连续scan的方式来遍历数据库，如果key过多可能会耗时较长，但是不会对线上服务造成过大压力。

    找出所有"recom:"开头的key: redis-cli --scan --pattern 'recom:*'

    找出所有"recom:"开头的key并删除:  redis-cli --scan --pattern 'recom:*'| xargs redis-cli DEL

## 工具使用
* 如果使用客户端连接，比如medis，注意上面的查询框，是通过keys来实现的，尽量使用完整的key来查询
* rdb分析工具(https://github.com/sripathikrishnan/redis-rdb-tools):可以分析key的类型，占用内存等等
* eg. rdb -c memory -t string dump.rdb > result.csv  (找出所有string类型的key 导入到result.csv文件中)

## 其他
1. rdb的过程是fork出一个子进程，对现有内存中kv做快照，然后保存，这个过程是非常耗费资源的，可能导致连接不能获取。现在已经把rdb的时间调到了晚上
2. redis 版本如果在3.2一下，主从同步方式下，key设置expire，主库key过期删除，从库的key的过期策略是有可能不生效的（ttl查看）
3. redis中的HyperLogLog，GEO结构可以使用到特定场景下
