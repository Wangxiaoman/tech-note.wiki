## RDkit介绍
* RDKit 是开源的化学信息python软件包，功能非常强大
* RDKit官网：http://rdkit.org/
* RDKit中文教程：http://rdkit.chenzhaoqiang.com/overview.html

## 目的
在postgresql中构建大数量的分子表，对于这些分子表利用RDKit对smiles进行处理之后，能够实现一些特定功能的分子查询和计算。比如查询分子库中带有苯环的分子，对于某个小分子进行相似性搜索

## postgresql+rdkit的安装
1. 使用docker进行安装
* https://hub.docker.com/r/mcs07/postgres-rdkit/
* 拉取镜像:docker pull mcs07/postgres-rdkit
* 发布服务：docker run --name mypostgres -p 5432:5432 -e POSTGRES_PASSWORD=xxx -e POSTGRES_USER=xxx -e POSTGRES_DB=molecule -d mcs07/postgres-rdkit

2. 连接postgresql
* 连接命令
```
psql -U postgre -h localhost -p 5432 -d molecule
```
创建rdkit扩展：
```
create extension rdkit ;
```

3. 具体应用
* 建表
``` sql
create table mols(id serial primary key,SMILES text);
```
* 写入数据
``` sql
insert into mols(smiles) values('CS(=O)(=O)Nc1ccc(-c2cncc(C3=C(CCC(=O)O)CN=C3)n2)cc1');
insert into mols(smiles) values('Cc1ccc(-c2cncc(C3=C(CC(C)n4c(CO)noc4=O)CN=C3)n2)cc1');
insert into mols(smiles) values('CCC1=C(c2cncc(-c3ccc(S(=O)(=O)Nc4ccccc4Cl)cc3)n2)C=NC1');
insert into mols(smiles) values('CC(C)(CC1=C(c2cncc(-c3ccc(C#N)cc3)n2)C=NC1)C1=C(c2ccccc2)COC1=O');
insert into mols(smiles) values('Clc1ccc(-c2cncc(C3=C(CCCCBr)CN=C3)n2)cc1');
insert into mols(smiles) values('CCC1=C(c2cncc(-c3ccc(OCC=Cc4ccccc4)cc3)n2)C=NC1');
insert into mols(smiles) values('CC(=O)OCCC1=C(c2cncc(-c3ccc(F)cc3)n2)C=NC1');
insert into mols(smiles) values('FC(F)(F)CC1=C(c2cncc(-c3ccc(Br)cc3)n2)C=NC1');
insert into mols(smiles) values('CCCOC(=O)c1ccc(-c2cncc(C3=C(CC)CN=C3)n2)cc1');
insert into mols(smiles) values('CCC1=C(c2cncc(-c3ccc(NCc4cccc(Cl)c4F)cc3)n2)C=NC1');
insert into mols(smiles) values('CN1CCCCC1CCC1=C(c2cncc(-c3ccc(C#N)cc3)n2)C=NC1');
```
* 利用rdkit计算成mol对象写入新表
``` sql
select * into rdk_mols from (select id, mol_from_smiles(smiles::cstring) m from mols) tmp where m is not null;
```

* 分子相关搜索

``` sql
# 包含苯环的分子数量
select count(*) from rdk_mols where m@>'c1ccccc1';
 count
-------
   101
(1 row)
 
# smarts子结构搜索
select * from rdk_mols where m@>'c1[o,s]ncn1'::qmol;
# 搜索结果如下
 id |                           m                          
----+-------------------------------------------------------
  3 | Cc1ccc(-c2cncc(C3=C(CC(C)n4c(CO)noc4=O)CN=C3)n2)cc1
 50 | Cc1ccc(-c2cncc(C3=C(CC(C)(C)COc4nc(C)no4)CN=C3)n2)cc1
(2 rows)
 
 
# 取代基搜索
select id, m from rdk_mols where m@>mol_adjust_query_properties('CCCOC(=O)c1ccc(*)cc1') limit 10;
# 搜索结果如下：
 id |                      m                     
----+---------------------------------------------
 10 | CCCOC(=O)c1ccc(-c2cncc(C3=C(CC)CN=C3)n2)cc1
(1 row)

```

## 相似性搜索
* rdkit分子指纹提取、应用、比较(https://www.jianshu.com/p/b0148c74e85d)
* 利用分子指纹进行相似性搜索(https://www.jianshu.com/p/a38eb0fa5afd)

## 参考
* http://www.rdkit.org/docs/Cartridge.html
* https://www.jianshu.com/p/1f09f17d9234
