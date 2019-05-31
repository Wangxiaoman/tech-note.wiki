* 结构：B+tree 

* 最常用引擎：Innodb、MyISAM、Memory

* 索引：

    Innodb：主键索引是聚簇索引（auto_increment的键必须为整形主键），二级索引叶子节点是主键ID

    MyISAM：主键索引非聚簇，主键索引和二级索引的叶子节点存储的都是实际数据的地址

    利用到索引需要满足最左前缀原则

* 常用SQL的注意点：
```sql
select * from table  limit 1000; -- (注意查询返回的数据量)
select * from table  where xxx> 100 and ...; -- (注意索引的使用)
select * from table where substring(title,'a',-1) > 'a'; --（where条件后面，不要在字段上加函数进行查询）
select * from table where a like ‘%xx%’; --（无法利用索引，like xx%可以）
```

explain sql来看一下大概的执行效率
