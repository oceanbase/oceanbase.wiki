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
工欲善其事，必先利其器, 为了更方便更轻松的阅读 OceanBase 源码, 建议使用一款更容易检索 symbol 的IDE, 在 Windows 环境中, 推荐使用Source Insight, 在 Mac 或 Linux 环境中, 推荐使用 VSCode + ccls 的方式. 使用Source Insight 查看源码, 非常简单易用, 本文不作详述.

本文档描述如何使用 VSCode + ccls 搭建一套用于方便阅读和编辑 OceanBase 代码的开发环境。其中 [ccls](https://github.com/MaskRay/ccls) 是基于 [cquery](https://github.com/jacobdufault/cquery) 的 C/C++/Objective-C 的 [LSP](https://en.wikipedia.org/wiki/Language_Server_Protocol)（简单来说，LSP 用于实现高效、准确的代码语法解析、高亮以及函数定义/引用跳转）。

因为OceanBase 代码量非常大, 并且不支持在 Windows 和 Mac 下编译, 因此,  建议将代码放置在远程服务器上, 而本地启动VSCode 进行远程访问和编辑. 

# 远程服务器 ccls 设置

**注意**
文中的 `/path/to` 目录仅为示例，需根据实际目录进行替换。

## 前言
在 C/C++ 的 LSP 中，当属 clangd 和 ccls 最为知名。在这里我们推荐使用 ccls，主要有两点原因：

1. ccls 初次建立索引极慢，但建立完成后，后续重新访问极快。创建索引速度ccls << clangd。
2. clangd 尚不支持unity编译，而ob是默认使用unity编译的，clangd对默认生成的build_debug里的compile_commands.json是无法正确建立索引的。

**NOTE**:

1. 以下我们介绍通过源码在 CentOS7 系统上构建ccls，更多内容可以参考[ccls build wiki](https://github.com/MaskRay/ccls/wiki/Build)
2. 在不考虑特定版本的情况下，可以尽可能按照以下的用例进行依次安装

## 依赖

### **CMake安装**

需要3.8或更高版本，如果已经安装则跳过该步骤。在[cmake官网](https://cmake.org/download/) 下载对应系统的CMake然后安装。 比如:
```shell
# 下载cmake
wget https://cmake.org/files/v3.20/cmake-3.20.0-linux-x86_64.tar.gz

# 解压缩
tar -xvf cmake-3.20.0-linux-x86_64.tar.gz

# 建立软链接 /path/to路径是解压目录
ln -s /path/to/cmake-3.20.0-linux-x86_64/bin/cmake /usr/bin/cmake

# 验证，输出显示版本为 3.20.0
cmake --version

```

### **GCC安装**

需要7.2或更高版本，如果已经安装则跳过该步骤。这里我们以安装gcc-7.4.0为例。
在安装 GCC 之前，需先安装如下：

- g++：yum install gcc-c++
- lbzip2：yum -y install lbzip2 bz2
- makeinfo：yum -y install texinfo
```shell
# 下载 gcc-7.4.0 源码
wget https://mirrors.tuna.tsinghua.edu.cn/gnu/gcc/gcc-7.4.0/gcc-7.4.0.tar.gz --no-check-certificate

# 解压缩
tar -xvf gcc-7.4.0.tar.gz

# 获取依赖
cd gcc-7.4.0
./contrib/download_prerequisites

# 可能因网络原因无法获取到对应的依赖，可手动下载并移动至 gcc 路径下，依赖版本号见 contrib/download_prerequisites 内容
# 下载链接在 https://gcc.gnu.org/pub/gcc/infrastructure/
# 下载所有依赖压缩包后可以通过注释 contrib/download_prerequisites 中的 wget 内容，然后执行该脚本一次性完成解压并生成软链接
# 或直接手动解压，并将解压后的目录修改为库名移动到 gcc-7.4.0 中。具体目录名可参考脚本内容，例如
# mv mpfr-3.1.4 gcc-7.4.0/mpfr

# 建立目标安装目录（自行指定本地路径）
mkdir build

# 生成配置，指定安装路径（需使用绝对路径）
./configure --prefix=/path/to/gcc-7.4.0/build -disable-multilib

# 编译安装
make -j 8
make install

# 设置环境变量
export PATH=/path/to/gcc-7.4.0/build/bin:$PATH
export CC=`which gcc`
export CXX=`which g++`
export LD_LIBRARY_PATH=/path/to/gcc-7.4.0/build/lib64:$LD_LIBRARY_PATH

# 更新 gcc 动态链接库
sudo cp /path/to/gcc-7.4.0/build/lib64/libstdc++.so.6.0.24 /lib64
sudo rm /lib64/libstdc++.so.6
sudo ln -s /lib64/libstdc++.so.6.0.24 /lib64/libstdc++.so.6

# 检查 gcc 动态链接库链接情况
ll /lib64/libstdc++.so.6

# 验证，显示版本为 7.4.0
gcc --version

```

### **llvm安装**

要求version >= 7，建议使用llvm11。这里我们以安装llvm-11.1.0为例。
```shell
# Download "Pre-Built Binaries" from https://releases.llvm.org/download.html
#（可能存在下载缓慢的问题，可在本地挂代理下载后 scp 到开发机）
wget https://github.com/llvm/llvm-project/releases/download/llvmorg-11.1.0/clang+llvm-11.1.0-x86_64-linux-gnu-ubuntu-16.04.tar.xz

# 解压缩
tar -xvf clang+llvm-11.1.0-x86_64-linux-gnu-ubuntu-16.04.tar.xz

# 设置path路径
export PATH=$PATH:/path/to/clang+llvm-11.1.0-x86_64-linux-gnu-ubuntu-16.04/bin

# 验证，显示版本为 11.1.0
clang --version
```

## ccls 安装
这里介绍的ccls安装的具体步骤承接自上述依赖项的用例。
```shell
# 下载源码
git clone --depth=1 --recursive https://github.com/MaskRay/ccls
cd ccls

# 下载 zlib-devel
yum install zlib-devel

# 指定g++、clang/llvm路径
cmake -H. -BRelease -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=/path/to/gcc-7.4.0/build/bin/g++ -DCMAKE_PREFIX_PATH=/path/to/clang+llvm-11.1.0-x86_64-linux-gnu-ubuntu-16.04
cmake --build Release

# 设置path路径 （可写入 ~/.bashrc 或 ~/.zsh 实现持久化）
# export PATH=$PATH:/path/to/ccls/Release
# 也可以直接将ccls 直接copy 到/usr/bin 下
sudo cp /path/to/ccls/Release/ccls /usr/bin


# 验证
ccls --version

```
结束后, 可以看到输出 ccls 的正确版本.


# VSCode 配置

## 远程插件
通常我们会将代码放置于远程服务器，远程服务器具备开发调试环境, 并且具备更强的算力, 让程序运行的更快, 远程插件可以让你如同在本地一样编辑服务器上的文件，不必编辑后再进行同步，即使网络中断，也可以在重连后自动 reload，极大提升幸福感。

### 安装
只需要在VSCode的扩展商店下载 Remote Development 插件即可。

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672226833170-8961a1e0-f3e0-46c4-9f06-43cb9c2f77ca.png)

### 使用
**NOTE**：需要保证本机能够通过ssh远程连接服务器
安装并启用插件后，VSCode 左下角会出现一个图标：

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672226909238-32d44036-7899-4657-a4b7-beedd8ae5ca4.png)

点击该图标，选择`Connect to Host`命令；或者按`ctrl+shift+p`弹出命令搜索框，搜索 remote，选择 `Remote-SSH:Connect to Host` 命令：

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672226980519-43e24803-1339-4f74-8535-17f74745aa66.png)

在弹出的搜索框里输入 用户名@主机ip，VSCode 将打开一个新窗口，该窗口会提示你输入密码：

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370147275-84803eae-af92-4fbd-98c6-109874d9c976.png)

输入后 VSCode 将连接到远程服务器，只需要打开指定的文件或文件夹即可远程编辑/查看文件了。

如果需要指定端口，可以选择`Add New SSH Host`选项，然后直接输入 ssh 命令，并选择更新到某个配置文件：

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370296656-9e259c94-e273-4c0b-ab8d-b4e5ab81e4fd.png)

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370232586-90efcd62-03d8-4465-b18c-cc8c009f98cf.png)

此后，在`Connect to Host`命令窗口中就能看到在配置文件里进行过配置的服务器列表。

如果不想每次连接都重新输入密码，可以配置ssh远程免密登录。

## C/C++插件
在轻量使用的场景下你可以选择直接安装 VSCode 扩展商店中的 C/C++ 系列插件：

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370378234-b1d264f7-f34a-47e0-b7aa-5b352af9e3dd.png)

安装后能够实现部分的代码补全和函数跳转工作，但对于OBServer这样体量的代码来说，使用该插件无法很好的构建索引，实现完整准确的代码补全/解释/跳转等任务。
如果C/C++系列插件所提供的能力已经满足你的需求，你可以不用进行下面的 ccls 配置。


## ccls插件

### 安装ccls 插件
![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370482529-0007fae8-8e24-42ed-b14b-e163f89d40a0.png)

如需使用ccls插件，建议卸载C/C++系列插件

### 配置ccls 插件
1. 单机设置图标，选择 **Extension Settings**

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370602812-710cb0aa-dc18-44f2-8b65-7291412758b8.png)

2. 下滑找到 Ccls>Clang.Resource Dir ，设置ccls的clang补全路径`ccls.clang.resourceDir`为`/path/to/clang+llvm-11.1.0-x86_64-linux-gnu-ubuntu-16.04/lib/clang/11.1.0`

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370732194-241c0a40-c7e8-4a24-9ffc-f1c70fbd853b.png)

3. 设置 index.threads 配置
默认情况下，ccls插件的index.threads配置为0，表示ccls将会选取系统CPU核数的80%作为并发数，这里建议修改为一个特定的数字。比如在vscode的配置页面中搜索 `threads`，然后修改为2。

> 对于oceanbase来说，默认使用unity编译，单个并发使用的内存会比较高，在很多环境中，比如8C 16G 的机器，极有可能会卡死，因此建议降低并发数。

![image](https://github.com/oceanbase/oceanbase/assets/5187215/6686a15f-84ba-4336-b227-a7067d538ff1)

## 使用

1. 从 GitHub 中拉取 OceanBase，GitHub 链接：[https://github.com/oceanbase/oceanbase](https://github.com/oceanbase/oceanbase)
2. （可选）复制如下内容到终端生成一个可执行脚本 gen_compile_commands.sh：
```shell
touch ~/gen_compile_commands.sh

echo -e "CURRENT_DIR=`pwd`
TARGET_FILE=compile_commands.json
./build.sh debug --init -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
mv build_debug/\$TARGET_FILE \$CURRENT_DIR
"> ~/gen_compile_commands.sh

chmod +x ~/gen_compile_commands.sh
```

3. 构建OceanBase
```shell
# 如果执行了步骤2，那么执行下列命令
cd code_path_of_oceanbase/
~/gen_compile_commands.sh

# 如果没有执行步骤2，那么直接执行下列命令
cd code_path_of_oceanbase/
sh build.sh ccls --init

```
结束后能够在code_path_of_oceanbase看到compile_commands.json文件


以上步骤全部完成后需要重启 VSCode，重启后可以看到VSCode底部出现ccls的索引构建进度：

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370872215-a995a681-7720-43bb-b690-dab8a11d7fc7.png)

索引构建完成后，点开任意文件，可以看到函数的引用、类的使用/重载等信息。

建议设置ccls 快捷键:

![image](https://cdn.nlark.com/yuque/0/2022/png/106206/1672371098121-0ab7249c-a492-4031-a665-15c0e4e53539.png?x-oss-process=image%2Fresize%2Cw_674%2Climit_0)

![image](https://cdn.nlark.com/yuque/0/2022/png/106206/1672371282152-9295a833-b8b4-4a40-ac60-9a88490007b8.png)

以函数被引用次数为例，可以点开弹出小窗显示具体引用位置 也可以使用快捷键跳转到symbol 定义处：

![image.png](https://cdn.nlark.com/yuque/0/2022/png/106206/1672370997746-11beb619-56c5-46ad-88a3-12ead1780109.png?x-oss-process=image%2Fresize%2Cw_674%2Climit_0)
