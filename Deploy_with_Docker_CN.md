# 序
OceanBase 是一个分布式的C++应用, 相对拥有丰富工具的其他语言(如java, go)的应用来说, 开发, 调试和测试会变的复杂, 给开发者带来更多的门槛, 《OceanBase开发者手册》 帮助开发者如何更简单更快速的参与到OceanBase 的研发中, 帮助开发者快手上手OceanBase 内核研发.

1. [如何编译OceanBase源码](https://github.com/oceanbase/oceanbase/wiki/Compile_CN)
2. [如何设置IDE开发环境](https://github.com/oceanbase/oceanbase/wiki/Set_IDE_CN)
3. [如何部署编译binary](https://github.com/oceanbase/oceanbase/wiki/Deploy_CN)
4. [如何部署docker](https://github.com/oceanbase/oceanbase/wiki/Deploy_with_Docker_CN)
5. [如何调试OceanBase](https://github.com/oceanbase/oceanbase/wiki/Debug_CN)
6. [如何运行测试](https://github.com/oceanbase/oceanbase/wiki/Test_CN)
7. [如何成为OceanBase Contributor](https://github.com/oceanbase/oceanbase/wiki/Contribute-to-OceanBase-CN)


# 概述

可以通过很多种方式来安装部署 [OceanBase](https://github.com/oceanbase/oceanbase), 但通过 Docker 来安装部署是最便捷的方式之一. 本文将介绍如何使用 Docker 来部署 OceanBase 标准 镜像 [oceanbase-standalone](https://hub.docker.com/r/oceanbase/oceanbase-ce). oceanbase-standalone 是一个标准的 OceanBase 测试 docker 镜像. 它会根据当前 container 的最大资源数来部署一套集群, 当然用户也可以通过设置环境变量 MINI_MODE 来部署一套 mini 的标准实例.

## 准备工作

在安装部署 oceanbase-standalone 镜像之前, 检查:

- 保证当前机器提供至少 2 个 CPU core 和 8GB 的内存 资源. 
- 保证当前机器已经安装如下软件:

    Application | Recommended version | Documentation
    ---     | ------  | -----
    Docker | Latest | [Docker Documentation](https://docs.docker.com/get-docker/)
- 保证当前机器已经启动 Docker service.

## 启动 OceanBase 实例

通过如下命令, 启动 OceanBase 实例:

```bash
# deploy an instance of the largest size according to the current container
docker run -p 2881:2881 --name obstandalone -d oceanbase/oceanbase-ce

# deploy mini standalone instance
docker run -p 2881:2881 --name obstandalone -e MINI_MODE=1 -d oceanbase/oceanbase-ce
```

启动过程大概耗时 2 到 5 分钟. 为了确保启动成功, 执行下叙命令:

```bash
$ docker logs obstandalone | tail -1
boot success!
```

## 连接 OceanBase 实例

oceanbase-standalone image 包含 obclient (OceanBase Database client) 和默认的连接脚本 `ob-mysql`.

```bash
docker exec -it obstandalone ob-mysql sys # Connect to sys tenant
docker exec -it obstandalone ob-mysql root # Connect to the root account of a general tenant
docker exec -it obstandalone ob-mysql test # Connect to the test account of a general tenant
```

用户也可以通过本地的 obclient 或者 MySQL 客户端软件来连接 OceanBase 实例.

```bash
$mysql -uroot -h127.1 -P2881
```

当成功连接 OceanBase 实例后, 客户端终端会返回如下信息:

```mysql
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 3221528373
Server version: 5.7.25 OceanBase 2.2.77 (r20211015104618-3510dfdb38c6b8d9c7e27747f82ccae4c8d560ee) (Built Oct 15 2021 11:19:05)

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]>
```

## 环境变量

下表展示当前 oceanbase-standalone 镜像中支持的环境变量:

Variable name | Default value | Description
------- | ----- | ---
MINI_MODE | false | If ture, will use mini mode to deploy OceanBase Database instance, it should be used only for research/study/evaluation.  DO NOT use it for production or performance testing.
OB_HOME_PATH | /root/ob | Home path for an OceanBase Database instance.
OB_MYSQL_PORT | 2881 | The MySQL protocol port for an OceanBase Database instance.
OB_RPC_PORT | 2882 | The RPC communication port for an OceanBase Database instance.
OB_DATA_DIR | empty | The directory for data storage. The default value is $OB_HOME_PATH/store.
OB_REDO_DIR | empty | The directory for clog, ilog, and slog. The default value is the same as the OB_DATA_DIR value.
OB_ROOT_PASSWORD | empty |  The password for the system tenant in an OceanBase Database instance.
OB_CLUSTER_NAME |obcluster | Instance name for OceanBase Database instance. OBD uses this value as its cluster name.
OB_TENANT_NAME | test | The default initialized general tenant name for an OceanBase Database instance.

## 运行 Sysbench

oceanbase-standalone 镜像默认已经安装并配置完 Sysbench 工具. 用户可以直接通过以下命令来运行 Sysbench 脚本:

```bash
docker exec -it obstandalone obd test sysbench obcluster
```
