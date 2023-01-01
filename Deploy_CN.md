# 序
OceanBase 是一个分布式的C++应用, 相对拥有丰富工具的其他语言(如java, go)的应用来说, 开发, 调试和测试会变的复杂, 给开发者带来更多的门槛, 《OceanBase开发者手册》 帮助开发者如何更简单更快速的参与到OceanBase 的研发中, 帮助开发者快手上手OceanBase 内核研发.

1. [如何编译OceanBase源码](https://github.com/oceanbase/oceanbase/wiki/Compile_CN)
2. [如何设置IDE开发环境](https://github.com/oceanbase/oceanbase/wiki/Set_IDE_CN)
3. [如何部署编译binary](https://github.com/oceanbase/oceanbase/wiki/Deploy_CN)
4. [如何部署docker](https://github.com/oceanbase/oceanbase/wiki/Deploy_with_Docker_CN)
5. [如何调试OceanBase](https://github.com/oceanbase/oceanbase/wiki/Debug_CN)
6. [如何运行测试](https://github.com/oceanbase/oceanbase/wiki/Test_CN)
7. [如何成为OceanBase Contributor](https://github.com/oceanbase/oceanbase/wiki/Contribute-to-OceanBase-CN)

# 部署
本文描述如何部署[编译生成的ObServer](https://github.com/oceanbase/oceanbase/wiki/Compile_CN), 如果已经安装部署了一套集群, 也可以直接使用编译好的 binary 替换安装目录下(配置文件中 `${home_path}`) 的binary. 

## 快速开始
```bash
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://mirrors.aliyun.com/oceanbase/OceanBase.repo
sudo yum install -y libtool libaio obclient
cd {your_oceanbase_project}/tools/deploy # 进入项目目录下的tools/deploy目录
./obd.sh prepare # 准备配置文件
./obd.sh deploy -c single.yaml # 根据配置文件，在本地部署一个ObServer
```
说明：
* `obd.sh` 是OceanBase部署工具[OBD](https://github.com/oceanbase/obdeploy)的一个封装脚本，它位于`tools/deploy/`
* `obd.sh prepare` 会从你的编译目录（例如`build_debug`，如果多个编译目录同时存在，会选第一个），复制二进制文件并制作成镜像，然后跟进当前环境信息，生成默认配置文件
* 如果需要修改端口、根目录等，可以通过编辑`single.yaml`文件
* 在本例中, 部署的是单机环境, 如果用户想要部署分布式环境, 可以使用当前目录下分布式配置文件 `distributed.yaml`, 另外也可以参考[配置文件example](https://github.com/oceanbase/obdeploy/tree/master/example)

## 更多命令
`obd.sh` 还有很多其他的功能，可以通过`obd.sh --help` 来发现，下面列出一些常用的功能：

| 功能                                | 描述                                                  |
| -------------------------------------- | ------------------------------------------------------------ |
| prepare  [-p DATA_PATH -h HOST]        | 环境准备，在部署前执行 |
| deploy -c YAML_CONF [-n DEPLOY_NAME]   | 部署一个集群，在`prepare`之后运行 |
| redeploy [-c YAML_CONF -n DEPLOY_NAME] | 重新部署一个集群 |
| start [-n DEPLOY_NAME]                 | 启动一个已经停止的集群 |
| stop [-n DEPLOY_NAME]                  | 停止一个集群  |
| restart [-n DEPLOY_NAME]               | 重新启动一个集群 |
| destroy [-n DEPLOY_NAME]               | 销毁一个集群 |
| list [-n DEPLOY_NAME]                  | 列出当前环境中的所有集群  |
| create_tenant [-n DEPLOY_NAME]         | 创建一个租户，默认会使用当前ObServer所有可用的资源|
| drop_tenant [-n DEPLOY_NAME]           | 删除一个租户 |
| mysqltest [-n DEPLOY_NAME]             | 运行MysqlTest  |

