## RDkit介绍
* RDKit 是开源的化学信息python软件包，功能非常强大
* RDKit官网：http://rdkit.org/
* RDKit中文教程：http://rdkit.chenzhaoqiang.com/overview.html

## Postgresql支持RDKit的整合，以实现分子结构的一些计算和搜索
## postgresql+rdkit的安装
使用docker进行安装
* https://hub.docker.com/r/mcs07/postgres-rdkit/
* 拉取镜像:docker pull mcs07/postgres-rdkit
* 发布服务：docker run --name mypostgres -p 5432:5432 -e POSTGRES_PASSWORD=postgre_rdkit -e POSTGRES_USER=postgre -e POSTGRES_DB=molecule -d mcs07/postgres-rdkit

连接postgresql
连接命令：psql -U postgre -h localhost -p 5432 -d molecule

创建rdkit扩展：create extension rdkit ;

