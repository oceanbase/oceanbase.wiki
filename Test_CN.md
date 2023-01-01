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
本文介绍如何运行 OceanBase 单元测试和 MySQL 测试. 当对 OceanBase 做完修改后, 至少要运行这2项测试来保证修改质量. 

# 运行单元测试

## 前提条件

在运行单元测试前, 必须完全编译源码, 可以参考 [如何编译OceanBase源码](https://github.com/oceanbase/oceanbase/wiki/Compile_CN). 

## 运行

### 运行所有的单元测试

执行以下命令来运行所有的单元测试:
```cpp
cd {your_oceanbase_project}
cd build_debug/unittest/
make -j 4
./run_tests.sh
```

测试比较耗时, 至少需要1个小时才能测试完毕.

### 运行单个单元测试

可以找到 unittest 下某个特定的目录来运行某个特定的单元测试, 以 test_base64_encode 为例, test_base64_encode 位于 unittest/sql/common 目录下面, 参考以下示例:
```cpp
cd build_debug/unittest/sql/common
make -j 4
./test_base64_encode
```


# 运行 MySQL 测试

## 前提条件

在运行 mysqltest前, 必须搭建一套集群, 建议用户使用 [OBD](https://github.com/oceanbase/obdeploy) 来搭建一套集群, 详情可以参考 [安装部署](https://open.oceanbase.com/quickStart). 

执行 mysqltest 需要 OBClient，请先确认您已安装 OBClient。

另外, 需要了解2个专有名词:

- case:  mysqltest 的最小执行单元. 一个 case 包含至少一个测试文件和一个结果文件. 
- suite:  一套 case 的集合.

## 运行
当前提供 3 种测试模式, 分别是 Full 测试,  单个 suite 测试和 单个 case 测试, 以下对这3种测试模式分别进行介绍.

### Full 测试
如果想运行 mysql_test/test_suite 下所有的测试用例, 可以使用如下命令:
```cpp
cd tools/deploy/
obd test mysqltest <deploy name> --all
```

### 单个 suite 测试

如果想要运行 mysql_test/test_suite 目录下某个特定的 suite 测试, 以 ./mysql_test/test_suite/alter 为例, 参考以下命令:

```cpp
cd tools/deploy/
obd test mysqltest <deploy name> --suite=alter
```

### 单个 case 测试
如果只想运行某个特定的测试 case, 以 mysql_test/test_suite/alter/t/alter_log_archive_option.test 为例, 参考以下命令:

```cpp
cd tools/deploy/
obd test mysqltest <deploy name> --test-dir ./mysql_test/test_suite/alter/t --result-dir ./mysql_test/test_suite/alter/r --test-set alter_log_archive_option
```

### 参数详解
更多的参数详解, 请直接参考 [OBD tools parameters description](https://www.oceanbase.com/docs/community-obd-cn-10000000001031935)

#### deploy name
参数 <deploy name>  是 OBD 部署的集群名字
#### --suite-dir
存放 suite 目录的目录。suite 目录找不到时会尝试在 OBD 内置中查找,  默认值是 ./mysql_test/test_suite.
#### --all
执行 --suite-dir 下全部的 case。存放 suite 目录的目录。
#### --suite
suite 数组。一个 suite 下包含多个 test，可以使用英文逗号（,）间隔。
#### --test-dir
mysqltest 所需的 test-file 存放的目录。test 文件找不到时会尝试在 OBD 内置中查找。默认值是 ./mysql_test/t
#### --result-dir
mysqltest 所需的 result-file 存放的目录。result 文件找不到时会尝试在 OBD 内置中查找。默认值是 ./mysql_test/r
#### --test-set
test case 数组。多个 case 使用英文逗号（,）间隔。

## 注意

- 如果当前目录不是处于 ${your_oceanbase_project}/tools/deploy/ 目录下, 则需要通过参数 --test-dir 和 --result-dir 来调整对应的测试目录和结果目录. 
- 因为一些测试使用了相对路径, 强烈建议在 ${your_oceanbase_project}/tools/deploy/ 目录下运行测试, 否则可能引起一些意外失败. 
- 当测试 case 失败时, 可以调整参数 --auto-retry 增加重试次数.
