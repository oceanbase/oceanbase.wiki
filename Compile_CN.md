# 序
OceanBase 是一个分布式的C++应用, 相对拥有丰富工具的其他语言(如java, go)的应用来说, 开发, 调试和测试会变的复杂, 给开发者带来更多的门槛, 《OceanBase开发者手册》 帮助开发者如何更简单更快速的参与到OceanBase 的研发中, 帮助开发者快手上手OceanBase 内核研发.

1. [如何编译OceanBase源码](https://github.com/oceanbase/oceanbase/wiki/Compile_CN)
2. [如何设置IDE开发环境](https://github.com/oceanbase/oceanbase/wiki/Set_IDE_CN)
3. [如何部署编译binary](https://github.com/oceanbase/oceanbase/wiki/Deploy_CN)
4. [如何部署docker](https://github.com/oceanbase/oceanbase/wiki/Deploy_with_Docker_CN)
5. [如何调试OceanBase](https://github.com/oceanbase/oceanbase/wiki/Debug_CN)
6. [如何运行测试](https://github.com/oceanbase/oceanbase/wiki/Test_CN)
7. [如何成为OceanBase Contributor](https://github.com/oceanbase/oceanbase/wiki/Contribute-to-OceanBase-CN)

​
# 如何源码编译OceanBase
本文描述如何从源码编译OceanBase数据库

# 阅读建议
建议源码编译前，先确认当前的操作系统是否支持OceanBase源码编译，目前仅有Linux系列的操作系统支持，Windows和MacOS暂时都**不支持**源码编译，具体的操作系统兼容列表参见：

## 操作系统兼容列表
| 操作系统 | 版本号 | 架构 | 编译支持 | 二进制打包支持 | 部署二进制产物 | Mysqltes测试通过 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| Alibaba Cloud Linux | 2.1903 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| CentOS | 7.2, 8.3 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| Debian | 9.8, 10.9 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| Fedora | 33 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| MacOS | any | x86_64 | ❌ | ❌ | ❌ | ❌ |
| openSUSE | 15.2 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| OpenAnolis | 8.2 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| SteamOS | 3.4.8 | x86_64 | ❓ | ✅ | ✅ | ❓ |
| SUSE | 15.2 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| Ubuntu | 16.04, 18.04, 20.04 | x86_64 | ✅ | ✅ | ✅ | ✅ |
| UOS | 20 | x86_64 | ✅ | ✅ | ✅ | ✅ |

## 编译流程
本章节描述如何进行OceanBase源码编译

### 1. 编译依赖库安装
根据操作系统准备依赖包
#### Redhat based (, including CentOS, Fedora, OpenAnolis, RedHat, UOS, etc.)

```
sudo yum install git wget rpm* cpio make glibc-devel glibc-headers binutils m4
```

#### Debian based (, including Debian, Ubuntu, etc.)

```
sudo apt-get install git wget rpm rpm2cpio cpio make build-essential binutils m4
```

#### SUSE based (, including SUSE, openSUSE, etc.)

```
zypper install git wget rpm cpio make glibc-devel binutils m4
```

### 2. 编译
如何选择编译模式：
* 如果想进行程序调试，可以编译debug模式
```
bash build.sh debug --init --make
```
* 如果想进行性能测试，可以编译release模式
```
bash build.sh release --init --make
```
* 如果想打RPM进行发行部署，可以编译rpm模式
```
sudo yum install rpm-build
bash build.sh rpm --init && cd build_rpm && make -j16 rpm
```
说明：
* `build.sh`后面的第一个参数是用来标志是编译类型(debug/release/rpm还有其他)，`build.sh`会根据编译类型的不同，生成对应的编译目录和编译选项；
* `build.sh`中`--init`选项，表示自动下载编译依赖库，依赖库列表可以参见：[deps/init/oceanbase.el7.x86_64.deps](https://github.com/oceanbase/oceanbase/blob/master/deps/init/oceanbase.el7.x86_64.deps)，本步骤根据网络情况的不同，可能耗时20分钟到1个小时不等（持续优化中）
* `build.sh`中`--make`选项，表示编译OceanBase项目，默认采用等同于当前机器CPU核数的线程数，可以通过自行指定`-j N`来修改，例如`bash build.sh debug --init --make -j 20`，预计4个物理核耗时15分钟，具体耗时根据编译线程数不同而不同；
